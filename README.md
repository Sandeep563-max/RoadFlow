# StrataFlow

## Open the workspace

For a personal account, open **Sign up** on the login page, enter an email and a password of at least eight characters, then sign in with the same credentials. Registration creates a contractor account with its own organisation. An administrator assigns package access under **User directory → Packages**.

Docker Compose reads the root `.env`. On a new checkout, copy `.env.example` to `.env`, generate a private JWT signing key with the Node command in the template, and set `JWT_SECRET` to that value. The template lists the database connections, service ports, frontend/API settings, demo password and optional browser-test settings. Git ignores the private file.

From the repository root, run `docker compose up --build --wait`. Open the login page and sign in with an account from **Demo logins** below. To see the dashboard, use `manager@demo.test` with the default local password `StrataFlow-Demo-Only`.

| Service | Default local address | Purpose |
| --- | --- | --- |
| Frontend | [localhost:3001/login](http://localhost:3001/login) | Sign in and use the workspace |
| API | [localhost:3000/api/v1/health](http://localhost:3000/api/v1/health) | Check the API and database connection |
| Swagger UI | [localhost:3000/api-docs/](http://localhost:3000/api-docs/) | Browse the API endpoints |
| PostgreSQL | `db:5432` inside Compose | Database for the app, with no published host port |

To change a browser-facing port, edit `FRONTEND_PORT` or `API_PORT` in the root `.env` and rerun the startup command. Use the new host port in the corresponding localhost URLs below. Inside Compose, Next.js reaches Express at `http://api:3000/api/v1` by default.

The workspace shows assigned packages and role-specific navigation. Contractors see their organisation's RFIs, engineers see pending inspections, project managers see approved layer lengths, and admins see the user directory. Each view reads the Express API through Next.js. The backend token stays in an HTTP-only cookie.

Contractors can open **My RFIs** to create a draft, enter stretches such as `10+000` to `10+500`, save edits and submit. Engineers can open **Inspections** to schedule, inspect and record a decision. Partial approval and rejection create a correction draft under the same RFI number. Open **Revision and audit history** inside the RFI to see earlier stretches, decisions and actions.

To run the browser checks against the running, seeded Compose app, open a terminal in `frontend` and run `npm ci`, `npx playwright install chromium`, then `npm test`. On a machine with Google Chrome installed, set `$env:CHROME_CHANNEL='chrome'` in PowerShell to use that browser. For custom host ports, set `FRONTEND_TEST_URL` and `FRONTEND_TEST_API_URL` in the shell running the tests. Set `DEMO_PASSWORD` there too if you changed the demo password.

The RFI browser tests create new packages and records. To keep them in a separate database, set `API_PORT=3092` and `FRONTEND_PORT=3093` and start `docker compose -p strataflow-f2-test up --build --wait`. Point `FRONTEND_TEST_URL` at `http://localhost:3093` and `FRONTEND_TEST_API_URL` at `http://localhost:3092/api/v1` for that test run.

## Selected variant A — curing time

I chose Variant A for this submission. Rodic has not assigned me a variant.

On submission or resubmission, each requested metre must have finished curing on the layer immediately below. PostgreSQL stores the wait per lower layer in `CuringRule.waitingHours`: **24 hours after GSB**, **72 hours after DBM**, and **zero hours for an unlisted layer**. The clock starts at each approved segment's `approvedAt`. A stretch is eligible at the exact deadline. Embankment has no lower layer.

A premature submission returns HTTP 422. `error.details.curingRanges` lists the affected metre ranges and their UTC `eligibleAt` timestamps. `missingRanges` lists any stretches still awaiting lower-layer approval, whose eligibility time is unknown. The draft can be retried with the same version. The PKG-1 demo seeds GSB approvals about 50 days before startup so the panel can run immediately.

StrataFlow tracks requests for inspection and road progress. Contractors can draft and submit RFIs. Engineers can schedule inspections and approve or reject inspected stretches. Rejected stretches return to the contractor for correction.

## Run and check

Start Docker Desktop with Linux containers. From the repository root, run the following in PowerShell.

```powershell
docker compose up --build --wait
curl.exe -i http://localhost:3000/api/v1/health
```

Expect HTTP 200 and this body when PostgreSQL answers the query.

```json
{"success":true,"data":{"status":"ok","database":"connected"}}
```

Run the tests, inspect the request logs and stop the services with these commands.

```powershell
docker compose run --build --rm tests
docker compose logs --tail 10 api
docker compose --profile test down
```

The backend tests start their own PostgreSQL instance at `test-db:5432` inside Compose, with the database `strataflow_test`. Normal startup starts the frontend, API and persistent database.

## Backend

Express 5 handles HTTP in plain JavaScript ES modules. Zod checks environment settings before the server listens. Pino writes JSON logs to stdout with a request ID, method, route, status and elapsed time. The response includes the same ID in `X-Request-Id`. The error middleware uses the common API envelope. Helmet sets security headers. Set `CORS_ORIGIN` in the API environment to allow a browser frontend on another origin.

Prisma and its JavaScript client are pinned to 6.19.3. On startup, the API container applies pending migrations, then runs the demo seed in its own transaction. Restarts preserve edits. Each RFI belongs to a package, layer and organisation. Revisions hold the requested ranges and status. Segments hold the metre intervals and their outcomes. PostgreSQL enforces the active-range exclusion constraint and protects the append-only audit log.

## Demo logins

The local demo password is `StrataFlow-Demo-Only` for these accounts. To choose a different password, set `DEMO_PASSWORD` before the database is first seeded.

| Email | Role | Packages |
| --- | --- | --- |
| alpha@demo.test | Alpha Roads contractor | PKG-1, PKG-2 |
| beta@demo.test | Beta Roads contractor | PKG-2 |
| engineer1@demo.test, engineer2@demo.test | Engineer | Both |
| manager@demo.test | Project manager | Both |
| admin@demo.test | Admin | Both |

Sign in and read Alpha Roads' RFIs in PowerShell.

```powershell
$api = 'http://localhost:3000/api/v1'
$body = @{ email = 'alpha@demo.test'; password = 'StrataFlow-Demo-Only' } | ConvertTo-Json
$login = Invoke-RestMethod -Method Post -Uri "$api/auth/login" -ContentType 'application/json' -Body $body
$headers = @{ Authorization = "Bearer $($login.data.token)" }
$list = Invoke-RestMethod "$api/packages/PKG-2/rfis" -Headers $headers
$list.data | Select-Object id, number, organisationId
Invoke-RestMethod "$api/packages/PKG-2/rfis/$($list.data[0].id)" -Headers $headers
```

Package members can read RFIs. Contractor reads also require the same organisation. Out-of-scope package and RFI lookups return 404. Only member admins and project managers can read `GET /api/v1/packages/:code/members`.

## RFI workflow API

All paths below start with `/api/v1/packages/:code/rfis`. Use the numeric RFI `id` in the URL. Revision numbers start at 0. Successful writes return the RFI detail, including the new revision version and segments.

| Method | Path suffix | Who | JSON body |
| --- | --- | --- | --- |
| GET | Collection | Package member | — |
| GET | `/:id` | Package member | — |
| POST | Collection | Contractor | `layerId`, `description`, `requestedRanges` |
| PATCH | `/:id/revisions/:revisionNo` | Contractor | `expectedVersion` and a new description, ranges, or both |
| POST | `/:id/revisions/:revisionNo/submit` | Contractor | `expectedVersion` |
| POST | `/:id/revisions/:revisionNo/schedule` | Engineer | `expectedVersion`, optional ISO timestamp `scheduledAt` with time zone |
| POST | `/:id/revisions/:revisionNo/inspect` | Engineer | `expectedVersion` |
| POST | `/:id/revisions/:revisionNo/decision` | Engineer | `expectedVersion`, `approvedRanges`, and a `reason` whenever any work is rejected |

For a draft covering 10+000 to 10+500, send `"requestedRanges": [{"startM":10000,"endM":10500}]`. Creation returns 201 and starts at version 0. Each successful edit or transition increases the version by one. Submit returns 422 with all missing stretches if the lower layer lacks approval, or 409 with the conflicting RFI number and overlapping interval if another RFI already holds part of the stretch. A stale version returns 409 with the current revision status and version.

For an inspected revision at version 3, a partial decision can look like this.

```json
{"expectedVersion":3,"approvedRanges":[{"startM":10000,"endM":10300}],"reason":"Recompact the last 200 m."}
```

Approving the entire request closes the revision as `APPROVED`. An empty approval list rejects all work. For a partial or full rejection, the response includes the next draft revision under the same RFI number, containing every rejected stretch. The contractor can edit and submit that revision through the same workflow. Concurrent decisions return one success and one 409 carrying the committed status and version.

Bearer tokens expire after one hour. Set `JWT_SECRET` to a private random value of at least 32 characters for stable logins across restarts. Local development generates a fresh signing key per process when the setting is absent. Production mode requires the setting. Ten failed login attempts from the same IP in 15 minutes trigger a 429 response.

The app factory is in [backend/src/app.js](backend/src/app.js). Runtime configuration and shutdown are wired in [backend/src/server.js](backend/src/server.js). Vitest covers environment validation and Supertest exercises the Express app.

See [assignment decisions](docs/ASSUMPTIONS.md) and [verified progress](docs/PROGRESS.md).

## Dashboard and administration

Open **Layer progress** as a manager, engineer or administrator and select a package. Click a coloured stretch to see its RFIs. Select a chart layer to compare cumulative planned and approved kilometres. The dashboard also lists days behind, stretches waiting for the next layer and overdue inspections. Use PKG-2 for the seeded plans and overdue work.

Project managers can upload a plan CSV from this screen. Administrators can open **User directory** and switch between **Users**, **Packages** and **Layers** to manage accounts, package membership and layer order.

Open [Swagger UI](http://localhost:3000/api-docs/) for the complete HTTP API and response schemas, or download the [OpenAPI document](http://localhost:3000/api/v1/openapi.json). Log in through the login operation and paste the returned token into **Authorize**.

Member engineers, project managers and admins can read `progress`, `strip`, `planned-actual` and `stuck` under `/api/v1/packages/:code/`. RFI history is available at `rfis/:id/history` under the same base path and uses the same visibility rules as detail.

To replace a package's monthly plan, sign in as its project manager and send a CSV file as the request body. Each month in the file replaces that entire month. For example, save the following as `plan.csv`.

```csv
month,layer,km
2026-12,GSB,1.250
2026-12,WMM,0.500
```

```powershell
$api = 'http://localhost:3000/api/v1'
$managerBody = @{ email = 'manager@demo.test'; password = 'StrataFlow-Demo-Only' } | ConvertTo-Json
$managerLogin = Invoke-RestMethod -Method Post -Uri "$api/auth/login" -ContentType 'application/json' -Body $managerBody
$managerHeaders = @{ Authorization = "Bearer $($managerLogin.data.token)" }
Invoke-RestMethod -Method Put -Uri "$api/packages/PKG-2/plans" -Headers $managerHeaders -ContentType 'text/csv' -InFile plan.csv
```

The admin operations under `/api/v1/admin` manage package setup and membership, layer order and user accounts. The Swagger examples describe the required role and fields for each operation.

Use `GET /api/v1/packages` to find the signed-in user's packages and `GET /api/v1/packages/:code/layers` to find layer IDs. Revision responses include a display number such as `PKG-1/GSB/0042/R1`.

Member engineers, project managers and admins can request historical progress using `progress?asOf=YYYY-MM-DD`, download the current strip at `strip.png` and download a package report at `weekly.pdf?weekOf=YYYY-MM-DD` under the package path. The report lists newly approved and cumulative km for each layer. The date is optional and defaults to today in UTC. See the [B7 backend review](docs/BACKEND_REVIEW.md) for requirement coverage and route checks.
