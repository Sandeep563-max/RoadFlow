# StrataFlow: project instructions

RFI (Request for Inspection) workflow and layer-wise road progress monitoring.
Hiring hackathon for Rodic Consultants, Assignment 4. The assignment PDF (pages 7-8, plus the
common rules on page 2) is the source of truth. If this file disagrees with it, tell me.

## Working rules
- I am a final-year student. I know JavaScript, not TypeScript. Explain in simple English.
- Do ONLY the phase I ask for, then stop.
- Write real files, run them, run the tests and fix failures. Never say something passed unless you ran it.
- No TODOs or fake implementations for required features.
- Keep it simple. No Redis, queues, microservices or AI features.
- If something is unclear, choose, record it in docs/ASSUMPTIONS.md and continue.
- Keep docs/PROGRESS.md updated. Read both docs files before starting a phase.
- Commit to Git after each phase that passes.

## Stack
- JavaScript only (ES modules). No .ts or .tsx files. Use JSDoc on the domain functions.
- Backend: Node.js LTS, Express 5, PostgreSQL, Zod, JWT, bcrypt, Helmet, CORS.
- ORM: Prisma 6 (pin `prisma@6` and `@prisma/client@6`) with the `prisma-client-js` generator.
  Do not upgrade to Prisma 7: its new default client is generated as TypeScript.
- Tests: Vitest and Supertest against a real, separate PostgreSQL test database.
- API docs: Swagger UI. Run: Docker Compose.
- Frontend (later): Next.js App Router in JavaScript, Tailwind, shadcn/ui (`tsx: false`),
  TanStack Query, Recharts, custom SVG for the road strip.

## Structure
    backend/src/{config,middleware,modules,domain,utils}
    backend/prisma/{schema.prisma,migrations,seed.js}
    backend/tests/{unit,integration}
    frontend/            (do not create until a frontend phase)
    docs/                (PROGRESS.md, ASSUMPTIONS.md)
    docker-compose.yml, README.md

- Each module: routes, controller (thin), service (business rules), validation.
- `domain/` holds pure functions (chainage, state machine, variant) with no Express or Prisma.

## Domain
Layers, bottom to top: Embankment, Subgrade, GSB, WMM, DBM, BC. Order is stored in the database.
Packages are 20 km: 0+000 to 20+000.
Roles: ADMIN, CONTRACTOR, ENGINEER, PROJECT_MANAGER.

Chainage: store integer metres (10+500 = 10500). Ranges are half-open [start, end), so touching
ranges do not overlap.

Statuses: DRAFT -> SUBMITTED -> SCHEDULED -> INSPECTED -> APPROVED | REJECTED | PARTLY_APPROVED.
No other transition is allowed. Contractor creates, edits drafts and submits. Engineer schedules,
inspects and decides. Check role, package membership and status on the server every time.
A contractor sees only their own organisation's RFIs.

## Data model (adjust if needed, and explain why)
- Organisation, User, Package, PackageMember, Layer
- Rfi: stable number such as PKG-1/GSB/0042, package, layer, organisation.
  Generate numbers from a counter row updated atomically, never MAX+1.
- RfiRevision: rfiId, revisionNo (0, 1, 2...; shown as /R1, /R2), status, version,
  requestedRanges, description, submittedAt, scheduledAt, inspectedAt, decidedAt, decision reason.
  Status and version belong to the revision.
- Segment: revisionId, packageId, layerId, startM, endM, state (DRAFT, PENDING, APPROVED, REJECTED),
  approvedAt. This is the only source for overlap checks, the strip view and progress.
- MonthlyPlan: unique on package + layer + month.
- AuditLog: actor, entity, action, oldValue, newValue, createdAt. Append-only, enforced by a
  database trigger that blocks UPDATE and DELETE. Written in the same transaction as the change.

## Hard rules (these matter most)

### 1. Layer rule
On submit, the layer below must have APPROVED segments covering the whole requested range
(Embankment is exempt). Otherwise return 422 listing every missing stretch, for example
"GSB not approved on 10+500 to 10+700".

### 2. No overlap
PENDING and APPROVED segments of the same package and layer must never overlap. DRAFT and
REJECTED do not block. Enforce twice:
- in the service, returning the conflicting RFI number and range;
- in PostgreSQL, with a partial exclusion constraint on int4range(startM, endM) (needs btree_gist;
  add it as raw SQL in a migration).
Two submissions at the same moment must not both succeed.

### 3. Inspection decision and partial approval
The engineer sends only `approvedRanges`, `expectedVersion` and a reason. The server derives the
rejected ranges (requested minus approved). All approved = APPROVED, none = REJECTED,
some = PARTLY_APPROVED. Approved ranges must be inside the requested ranges and not overlap.
A reason is required if anything is rejected.
In ONE transaction:
- replace the revision's PENDING segments with APPROVED and REJECTED segments;
- if anything was rejected, create the next revision of the same RFI number as DRAFT, holding all
  rejected ranges (there may be more than one);
- update status and version, and write the audit log.
The contractor corrects and submits the new revision. Old revisions are never overwritten.
All checks run again on submit.

### 4. Two engineers at once
Update with a condition on id, status = INSPECTED and version = expectedVersion. If no row is
updated, return 409 with a clear message and the current state. No in-memory locks.

### 5. Progress
Never typed in by hand. Km done = length of the UNION of APPROVED segments per package and layer.

### 6. Strip view
Per layer, return sorted, non-overlapping pieces covering the whole package, with status and RFI ids.
Precedence: APPROVED, then UNDER_INSPECTION (submitted, scheduled or inspected), then REJECTED,
then NOT_STARTED.

### 7. Planned against actual
Project manager uploads a CSV of km per layer per month (re-upload replaces that month).
Return cumulative planned and actual km per layer over time, using approval dates.
Days behind: assume the plan is spread evenly through each month; count days since the plan
first required the km actually achieved today (0 if on or ahead of plan).

### 8. Stuck stretches
(a) Parts of a layer approved more than 30 days ago where the next layer has no PENDING or
APPROVED segment (use interval subtraction). BC has no next layer.
(b) RFIs submitted more than 48 hours ago and still not inspected.
Make the current time injectable so tests can control it.

## Variant
ASSIGNED VARIANT: A — curing time (self-selected; Rodic has not assigned a variant).
Do not build any variant until this line names one. Then build only that one, with tests.
- A: curing time. Next layer can be requested only after a waiting time stored in a table
  (for example 24 h after GSB, 72 h after DBM).
- B: revoked approval after a failed lab test. Upper-layer RFIs on that stretch are flagged
  "at risk" and progress drops.
- C: realignment. At 14+600 chainage jumps back to 14+450. Lengths, overlaps and strip stay correct.
- D: minimum RFI length 100 m, except to fill a shorter gap between approved stretches.
Note: A changes the layer check, B changes progress, C changes how chainage is stored, D changes
validation. Keep those parts isolated. If it is C, tell me what must change before writing more code.

## API conventions
Base path /api/v1. Success: { success, data }. Error: { success: false, error: { code, message,
details } }. Use 400 bad input, 401, 403, 404, 409 conflict, 422 broken business rule.
Never take the user's id or role from the request body. Rate-limit login. No secrets in Git.

## Seed data
Repeatable, and must obey every rule above.
- PKG-1 is the clean demo package. Embankment and Subgrade approved on 10+000 to 11+000; GSB
  approved only on 10+000 to 10+500 and 10+700 to 11+000. NO WMM, DBM or BC data in PKG-1, so the
  demo shows exactly 0.3 km.
- PKG-2 has rich data: every status, a partial approval, plans, old approvals (stuck) and an
  RFI older than 48 h.
- One user per role, two contractor organisations, two engineers. List demo logins in README.

## Required panel test (automated integration test)
1. WMM for 10+000 to 11+000 on PKG-1 is refused, naming 10+500 to 10+700.
2. WMM for 10+000 to 10+500 is accepted. Schedule, inspect, approve only 10+000 to 10+300.
   WMM km done = 0.3 and R1 holds 10+300 to 10+500.
3. For another inspected RFI, send two approvals at the same time: one 200, one 409,
   and progress counted once.
