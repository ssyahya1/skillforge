# SkillForge

**Learn. Practice. Build.**\
A programming education platform that combines structured learning,
hands-on coding exercises, automated code evaluation, and student
progress tracking.

> **Project status:** SkillForge's backend learning workflows,
> authentication, submission processing, execution orchestration,
> automated tests, and CI pipeline have been implemented. The frontend
> and cloud deployment are part of the overall product plan and should
> be marked as in progress until their implementation and end-to-end
> validation are complete. The code-execution infrastructure is also
> undergoing ARM64 compatibility and sandbox validation. This README
> documents the complete product vision and architecture without
> presenting unfinished components as shipped features.

------------------------------------------------------------------------

## 1. Product vision

SkillForge is designed to give students one place to learn programming
concepts and immediately apply them through practical exercises.

The initial learning tracks are:

-   JavaScript
-   Python
-   C++

The platform supports two primary roles:

-   **Student:** discovers courses, enrolls, studies lessons, solves
    exercises, submits code, views results, and monitors progress.
-   **Administrator / Instructor:** manages courses, lessons, exercises,
    test cases, and learning content.

The long-term goal is to provide a dependable learning environment that
connects educational content with real programming practice.

## 2. Core product experience

### Student journey

1.  A student creates an account or signs in.
2.  The student reaches a personalized dashboard.
3.  The student browses the course catalogue.
4.  The student opens a course and reviews its description, curriculum,
    and learning objectives.
5.  The student enrolls and works through lessons.
6.  The student opens an exercise associated with a lesson.
7.  The student selects a supported programming language and writes a
    solution in the code editor.
8.  The student submits the solution.
9.  SkillForge evaluates the submission against configured test cases.
10. The student reviews the result, corrects mistakes, and retries.
11. The dashboard and course view reflect the student's learning
    progress.

### Administrator journey

1.  An administrator signs in with an authorized account.
2.  The administrator opens the administration area.
3.  The administrator creates or edits courses.
4.  The administrator organizes lessons and exercises.
5.  The administrator configures supported languages and test cases.
6.  The administrator reviews content and publishes the course.
7.  Students can then discover and enroll in the published course.

------------------------------------------------------------------------

## 3. Features

### 3.1 Authentication and account management

Backend capabilities include:

-   Supabase-backed signup and login.
-   Session refresh and logout.
-   Password-reset and password-change workflows.
-   HTTP-only access and refresh token cookies.
-   Protected routes.
-   Role-based administrator authorization.
-   Authentication rate limiting.
-   CORS and origin validation.
-   Security headers using Helmet.

Planned frontend experience:

-   Registration page.
-   Login page.
-   Forgot-password and password-reset screens.
-   Authenticated account area.
-   Session-aware navigation and protected pages.
-   Clear validation and authentication error messages.

### 3.2 Student dashboard

The dashboard is the student's starting point after login.

Planned dashboard sections:

-   Welcome area and account summary.
-   Enrolled courses.
-   Overall learning progress.
-   Recently opened courses or lessons.
-   Pending or recently attempted exercises.
-   Recent submission outcomes.
-   Quick links to continue learning.

Dashboard metrics should be calculated from persisted learning data
rather than fabricated client-side values.

### 3.3 Course catalogue

Students should be able to:

-   Browse published courses.
-   View course titles, descriptions, and learning objectives.
-   Review course curriculum and lesson structure.
-   Open course detail pages.
-   Enroll in available courses.
-   Continue courses they have already enrolled in.

Suggested catalogue filters for a later iteration include programming
language, difficulty, and topic.

### 3.4 Course and lesson learning

The course learning interface should provide:

-   Course overview and curriculum navigation.
-   Ordered lesson list.
-   Lesson content area.
-   Previous and next lesson navigation.
-   Exercise links associated with lessons.
-   Completion and progress indicators.
-   Resume-learning behavior.

Administrators can manage course and lesson content through protected
backend routes. The exact frontend authoring interface remains a product
implementation task.

### 3.5 Programming exercises and code editor

The exercise workspace is a central SkillForge feature.

Planned interface:

-   Exercise title and description.
-   Problem statement and constraints.
-   Input/output examples.
-   Programming-language selector.
-   Code editor with syntax highlighting.
-   Run/submit controls, according to supported backend behavior.
-   Submission status and execution feedback.
-   Test-case result summary.
-   Retry workflow.

Initial language targets:

  Language       Default Judge0 language ID
  ------------ ----------------------------
  JavaScript                             63
  Python                                 71
  C++                                    54

The IDs are configurable through environment variables and must be
verified against the deployed Judge0 version.

### 3.6 Submission results

The platform's backend supports submission processing and result
retrieval.

The student-facing result screen should distinguish outcomes such as:

-   Accepted.
-   Wrong answer.
-   Compilation error.
-   Runtime error.
-   Time limit exceeded.
-   Memory limit exceeded.
-   Internal execution error.

The interface should present useful feedback without exposing secrets,
internal infrastructure details, or other students' data.

### 3.7 Learning progress

SkillForge includes enrollment and progress-related backend workflows.

The planned frontend should display:

-   Course completion percentage.
-   Completed lessons.
-   Exercise completion and outcomes.
-   Progress within each enrolled course.
-   Resume-learning links.

Progress should be based on server-persisted state and should remain
consistent when a student revisits the platform.

### 3.8 Administration and content management

Protected backend functionality covers administrative course and
learning-content operations.

The intended administration interface includes:

-   Admin dashboard.
-   Course list and course editor.
-   Course publishing and archiving controls.
-   Lesson creation and ordering.
-   Exercise management.
-   Language configuration.
-   Test-case configuration.
-   Content review and validation.

Administrative pages must be protected by server-side authorization.
Hiding a button in the frontend is not an authorization mechanism.

------------------------------------------------------------------------

## 4. Frontend application

The frontend is part of the complete SkillForge product. Its final
framework, folder structure, component library, and editor package
should be documented here once selected and implemented. The following
is the intended information architecture, not a claim that these screens
are already deployed.

### 4.1 Main pages

  -----------------------------------------------------------------------
  Page                    Purpose                 Access
  ----------------------- ----------------------- -----------------------
  Landing page            Introduce SkillForge    Public
                          and its learning        
                          benefits                

  Course catalogue        Browse published        Public or signed-in
                          courses                 

  Course details          View course overview    Public or signed-in
                          and curriculum          

  Signup                  Create a student        Public
                          account                 

  Login                   Sign in                 Public

  Forgot password         Request password reset  Public

  Student dashboard       View enrolled courses   Student
                          and progress            

  My courses              View enrolled courses   Student

  Course learning         Navigate lessons and    Enrolled student
                          course content          

  Lesson page             Read lesson material    Enrolled student
                          and open exercises      

  Exercise workspace      Read problem and write  Authorized student
                          code                    

  Submission results      Review execution        Submission owner /
                          feedback                authorized admin

  Profile / account       View and manage account Signed-in user
                          details                 

  Admin dashboard         Manage learning content Administrator

  Course editor           Create and update       Administrator
                          courses                 

  Lesson editor           Manage lessons          Administrator

  Exercise editor         Configure exercises and Administrator
                          test cases              
  -----------------------------------------------------------------------

### 4.2 Suggested frontend component structure

A maintainable frontend can be organized around reusable components and
feature modules:

``` text
frontend/
├── public/
├── src/
│   ├── app/
│   │   ├── router/
│   │   └── providers/
│   ├── assets/
│   ├── components/
│   │   ├── layout/
│   │   ├── navigation/
│   │   ├── forms/
│   │   ├── courses/
│   │   ├── lessons/
│   │   ├── exercises/
│   │   └── feedback/
│   ├── features/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── courses/
│   │   ├── learning/
│   │   ├── submissions/
│   │   └── admin/
│   ├── services/
│   │   └── api/
│   ├── hooks/
│   ├── utils/
│   ├── styles/
│   └── main.jsx
├── package.json
└── ...
```

This is a proposed organization. Adapt it to the actual frontend
framework and repository structure when frontend development begins.

### 4.3 Frontend design principles

-   Responsive layouts for desktop, tablet, and mobile.
-   Consistent navigation and page hierarchy.
-   Accessible labels, keyboard navigation, and visible focus states.
-   Clear loading, empty, success, and error states.
-   Reusable form controls and validation messages.
-   Consistent typography, spacing, and color tokens.
-   Secure session handling.
-   No privileged secrets or database credentials in frontend code.

### 4.4 Frontend-to-backend communication

The frontend should communicate with the SkillForge API over HTTPS in
production.

The backend uses cookie-based authentication. Configure browser requests
to include credentials where required, and configure the API's exact
CORS origins and cookie settings to match the deployed frontend domain.

Do not store access or refresh tokens in `localStorage`. Do not assume
that a frontend route guard replaces backend authorization.

------------------------------------------------------------------------

## 5. System architecture

``` text
                 Student / Administrator
                           |
                           v
                    SkillForge Frontend
                     Browser Application
                           |
                       HTTPS API
                           |
                           v
                    SkillForge Backend
                     Node.js / Express
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
      Supabase         PostgreSQL          Redis
      Auth             Application DB      Queue / Rate Limits
                           |                |
                           |                v
                           |           BullMQ Queue
                           |        skillforge-execution
                           |                |
                           |                v
                           |         Execution Worker
                           |                |
                           |                v
                           |             Judge0
                           |                |
                           |                v
                           |         Isolated Runtime
                           |                |
                           +<---------------+
                           |
                           v
                  Submission / Progress Data
```

This is the target logical architecture. Production readiness of the
execution path depends on successful Judge0, compiler-image,
architecture, and sandbox validation.

### Backend service separation

The backend supports running the API and execution worker as separate
processes:

-   API process: `npm start` with `RUN_WORKER=false`.
-   Worker process: `npm run worker`.

Both processes need access to the required database and Redis
configuration. The worker also requires Judge0 configuration.

------------------------------------------------------------------------

## 6. Technology stack

  -----------------------------------------------------------------------
  Layer                               Technology
  ----------------------------------- -----------------------------------
  Backend runtime                     Node.js

  Backend framework                   Express 5

  Backend language                    JavaScript, ES modules

  Authentication                      Supabase Auth

  Database                            PostgreSQL via Supabase

  Database access                     `pg`

  Queue                               BullMQ

  Queue storage                       Redis

  Code execution API                  Judge0

  Sandbox investigation               Isolate

  Validation                          Zod

  Security middleware                 Helmet, CORS, cookie-parser, rate
                                      limiting

  Testing                             Vitest, Supertest

  CI                                  GitHub Actions

  Cloud host under setup              Oracle Cloud Infrastructure

  Frontend                            Planned; confirm actual framework
                                      and dependencies in the frontend
                                      repository
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 7. Backend capabilities and modules

The backend is organized into feature modules. Main route groups
include:

  -----------------------------------------------------------------------
  API base path                       Responsibility
  ----------------------------------- -----------------------------------
  `/api/auth`                         Signup, login, logout, refresh,
                                      password reset, current user,
                                      password change

  `/api/admin`                        Administrator operations

  `/api/admin/courses`                Course and lesson administration

  `/api/admin/lessons`                Exercise administration

  `/api/submissions`                  Submission operations

  `/api/execution`                    Queue execution and retrieve
                                      results

  `/api/student`                      Student learning, enrollment, and
                                      progress

  `/api/health`                       Liveness

  `/api/ready`                        Readiness
  -----------------------------------------------------------------------

Known execution endpoints:

-   `POST /api/execution/:submissionId/execute`
-   `GET /api/execution/:submissionId/results`

For exact payloads, validation rules, and response structures, refer to
the corresponding route, controller, and validation modules in the
backend source.

### Health checks

-   `GET /api/health` provides a basic liveness response.
-   `GET /api/ready` checks required Redis connections and database
    access. It also checks worker readiness when the worker is expected
    to run in the API process.

When the worker runs separately, monitor that process independently.

------------------------------------------------------------------------

## 8. Code execution lifecycle

Code execution is asynchronous and designed to protect the API from
long-running compilation and evaluation work.

1.  An authenticated student requests execution for a submission.
2.  The API validates the request and enqueues a BullMQ job.
3.  The execution worker claims the submission and acquires an execution
    lock.
4.  The worker loads configured test cases.
5.  A durable checkpoint is created before submitting to Judge0.
6.  The worker sends source code and test input to Judge0.
7.  The returned Judge0 token is persisted when available.
8.  The worker retrieves the final result.
9.  The completed checkpoint and test result are stored.
10. The worker calculates the overall submission outcome.
11. The submission and learning progress are finalized in PostgreSQL.

Durable checkpoints help the backend distinguish completed work from
uncertain remote outcomes. A request timeout alone does not prove that
Judge0 failed to receive a submission.

### Important sandbox boundary

Isolate has been compiled and tested separately on the ARM64 cloud host
as part of the infrastructure investigation. That does not by itself
prove that the Judge0 container uses that host installation. Judge0's
own runtime and compiler images must be made architecture-compatible and
validated as an integrated system before public code execution is
enabled.

------------------------------------------------------------------------

## 9. Repository structure

The following is a high-level view of the known repository areas. The
frontend tree below is a proposed future structure, not a verified
existing directory.

``` text
skillforge/
├── .github/
│   └── workflows/
│       └── backend-ci.yml
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── database/
│   │   ├── jobs/
│   │   ├── middleware/
│   │   ├── modules/
│   │   │   ├── admin/
│   │   │   ├── auth/
│   │   │   ├── courses/
│   │   │   ├── exercises/
│   │   │   ├── execution/
│   │   │   ├── lessons/
│   │   │   ├── progress/
│   │   │   ├── student-learning/
│   │   │   └── submissions/
│   │   ├── app.js
│   │   └── server.js
│   ├── package.json
│   └── package-lock.json
├── frontend/                  # Planned product area; verify before use
│   └── src/
│       ├── app/
│       ├── components/
│       ├── features/
│       ├── services/
│       └── styles/
├── infrastructure/
│   └── judge0/
│       └── judge0-v1.13.1/
│           └── docker-compose.yml
└── README.md
```

------------------------------------------------------------------------

## 10. Local development setup

### Requirements

For backend development:

-   Node.js 22 (the CI workflow uses Node.js 22).
-   npm.
-   Git.
-   A configured Supabase project.
-   PostgreSQL schema and migrations for the selected environment.
-   Redis.
-   A compatible Judge0 service for end-to-end execution testing.

Frontend requirements depend on the frontend framework and package
manifest selected for the implementation.

### Clone and install backend

``` bash
git clone https://github.com/ssyahya1/skillforge.git
cd skillforge/backend
npm ci
```

Create `backend/.env` using the environment reference below. Do not
commit real secrets.

### Start Redis

The backend's default Redis URL is:

``` text
redis://127.0.0.1:6380
```

If Redis listens on the default port `6379`, set `REDIS_URL`
accordingly.

### Start API

``` bash
npm run dev
```

The API defaults to port `5000`.

### Start worker separately

In another terminal:

``` bash
npm run worker
```

For this split-process arrangement, set `RUN_WORKER=false` in the API
process environment.

### Verify API

``` bash
curl http://localhost:5000/api/health
```

Readiness requires configured dependencies:

``` bash
curl http://localhost:5000/api/ready
```

------------------------------------------------------------------------

## 11. Environment configuration

Create `backend/.env`. The following is a template only; replace every
placeholder with the correct value for the environment.

``` dotenv
NODE_ENV=development
PORT=5000

# Supabase
SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
SUPABASE_PUBLISHABLE_KEY=YOUR_SUPABASE_PUBLISHABLE_KEY
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE

# Redis
REDIS_URL=redis://127.0.0.1:6380

# Browser origins (comma-separated exact origins)
CORS_ORIGINS=http://localhost:3000

# Judge0
JUDGE0_API_URL=http://127.0.0.1:2358
JUDGE0_AUTH_TOKEN=REPLACE_WITH_A_LONG_RANDOM_SECRET
JUDGE0_AUTH_HEADER=X-Judge0-Token

# Judge0 language IDs
JUDGE0_JAVASCRIPT_LANGUAGE_ID=63
JUDGE0_PYTHON_LANGUAGE_ID=71
JUDGE0_CPP_LANGUAGE_ID=54

# API process when worker runs separately
RUN_WORKER=false
```

  ------------------------------------------------------------------------------------
  Variable                          Required                Purpose
  --------------------------------- ----------------------- --------------------------
  `NODE_ENV`                        Deployment              Use `production` in
                                                            production.

  `PORT`                            No                      API port; defaults to
                                                            `5000`.

  `SUPABASE_URL`                    Yes                     Supabase project URL.

  `SUPABASE_PUBLISHABLE_KEY`        Yes                     Supabase publishable key
                                                            used by the current auth
                                                            integration.

  `DATABASE_URL`                    Yes                     PostgreSQL connection
                                                            string.

  `REDIS_URL`                       Yes                     Redis connection string.

  `CORS_ORIGINS`                    Production              Exact trusted frontend
                                                            origins, comma-separated.

  `JUDGE0_API_URL`                  Code execution          Judge0 base URL; defaults
                                                            to
                                                            `http://127.0.0.1:2358`.

  `JUDGE0_AUTH_TOKEN`               Code execution          Shared Judge0
                                                            authentication secret.

  `JUDGE0_AUTH_HEADER`              No                      Auth header; defaults to
                                                            `X-Judge0-Token`.

  `JUDGE0_JAVASCRIPT_LANGUAGE_ID`   No                      JavaScript language ID;
                                                            defaults to `63`.

  `JUDGE0_PYTHON_LANGUAGE_ID`       No                      Python language ID;
                                                            defaults to `71`.

  `JUDGE0_CPP_LANGUAGE_ID`          No                      C++ language ID; defaults
                                                            to `54`.

  `RUN_WORKER`                      No                      Set to `false` when API
                                                            and worker are separate
                                                            processes.
  ------------------------------------------------------------------------------------

Never place database passwords, service-role keys, Judge0 tokens, or
other privileged secrets in frontend environment variables that are
exposed to the browser.

------------------------------------------------------------------------

## 12. Database and migrations

Supabase provides the PostgreSQL database and authentication service.
The backend connects to PostgreSQL using `DATABASE_URL`.

Before applying migrations:

1.  Confirm the selected Supabase project and environment.
2.  Review the migration files and migration history.
3.  Back up production data.
4.  Apply migrations using the repository's Supabase CLI workflow.
5.  Verify expected tables, constraints, indexes, and functions.
6.  Test the API against the migrated database.

Do not run destructive migrations against production without a reviewed
backup and recovery plan.

------------------------------------------------------------------------

## 13. Testing and CI

The latest recorded backend verification was:

-   **64 test files**
-   **1,239 passing tests**
-   **0 reported npm audit vulnerabilities** at the time of that run.

These are recorded results, not a guarantee about future commits. Re-run
checks before release.

``` bash
cd backend
npm ci
node --check src/server.js
node --check src/modules/execution/workerRunner.js
npm test
npm audit
```

The GitHub Actions workflow runs on relevant pushes to `main` and pull
requests. It uses Node.js 22, installs dependencies with `npm ci`, runs
syntax checks, and executes the Vitest suite.

------------------------------------------------------------------------

## 14. Deployment architecture

The intended deployment target is an Ubuntu server on Oracle Cloud
Infrastructure. The planned layout is:

  -----------------------------------------------------------------------
  Component                           Deployment responsibility
  ----------------------------------- -----------------------------------
  Frontend                            Browser-facing web application

  API                                 Public application API behind HTTPS
                                      reverse proxy

  Execution worker                    Private background job processor

  Redis                               Private queue and rate-limit
                                      storage

  Judge0                              Private code execution service,
                                      only after compatibility and
                                      sandbox validation

  Supabase                            Managed PostgreSQL and
                                      authentication
  -----------------------------------------------------------------------

### Deployment sequence

1.  Provision and secure the Ubuntu host.
2.  Configure SSH access, firewall rules, and a restricted service user.
3.  Install a supported Node.js release and Redis.
4.  Configure Supabase and apply reviewed database migrations.
5.  Deploy the backend from a pinned Git commit.
6.  Store production secrets securely.
7.  Run the API with `RUN_WORKER=false`.
8.  Run the worker as a separate managed process.
9.  Deploy the frontend and configure its production API origin.
10. Configure a reverse proxy and HTTPS.
11. Verify authentication, cookies, CORS, database, Redis, and worker
    behavior.
12. Validate Judge0 and the sandbox on the target CPU architecture.
13. Run end-to-end, security, and load tests.
14. Configure backups, monitoring, alerts, and rollback procedures.

### Network policy

Public ingress should be limited to the ports actually required by the
application, typically SSH from trusted administrative sources and
HTTP/HTTPS for web traffic.

Do not expose Redis, PostgreSQL, or Judge0 directly to the public
internet. Keep internal services bound to loopback or a private network
and restrict access.

### Cost and availability

Cloud free-tier eligibility, resource availability, quotas, and billing
terms can change. Verify the provider's current terms and monitor usage
and billing. Do not describe the service as permanently free or highly
available without evidence.

------------------------------------------------------------------------

## 15. Security and production safeguards

### Application safeguards

-   Enforce HTTPS.
-   Use exact production CORS origins.
-   Preserve HTTP-only cookie authentication.
-   Keep privileged credentials server-side.
-   Apply least-privilege service permissions.
-   Restrict database and Redis network access.
-   Keep dependencies patched.
-   Monitor authentication and application errors.
-   Back up the database and test restoration.
-   Apply abuse controls to submissions and API endpoints.

### Code execution safeguards

Running untrusted student code is a high-risk operation. Before public
launch, verify:

-   Per-submission isolation.
-   No host filesystem or credential access.
-   Network isolation.
-   CPU and wall-clock limits.
-   Memory limits.
-   Process-count and file-size limits.
-   Reliable sandbox cleanup.
-   No privilege escalation or container escape.
-   Compatible compiler and runtime images.
-   Correct behavior under malicious and resource-exhaustion inputs.

Do not enable public code execution until the execution environment has
passed a security review. A successful Isolate component test alone is
not proof of a secure production Judge0 deployment.

------------------------------------------------------------------------

## 16. Current implementation status

  -----------------------------------------------------------------------
  Area                                Status
  ----------------------------------- -----------------------------------
  Backend authentication and security Implemented

  Course and lesson backend workflows Implemented

  Enrollment and progress backend     Implemented
  workflows                           

  Exercise and submission backend     Implemented
  workflows                           

  BullMQ execution orchestration      Implemented

  Durable execution checkpoints       Implemented

  Backend automated tests             Implemented; re-run before release

  GitHub Actions backend CI           Configured

  Student-facing frontend             Product design / implementation to
                                      be completed and verified

  Admin frontend                      Product design / implementation to
                                      be completed and verified

  OCI server baseline                 Provisioned and configured for
                                      investigation

  ARM64 Isolate component             In progress
  investigation                       

  Judge0 ARM64 runtime and compiler   Not yet validated
  compatibility                       

  Production sandbox security         Not yet completed
  validation                          

  Public production launch            Not yet completed
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 17. Production launch checklist

### Product and frontend

-   [ ] Landing page and navigation completed.
-   [ ] Signup, login, logout, and password recovery tested in the
    browser.
-   [ ] Student dashboard completed.
-   [ ] Course catalogue and course detail pages completed.
-   [ ] Lesson learning experience completed.
-   [ ] Exercise workspace and code editor completed.
-   [ ] Submission results and progress UI completed.
-   [ ] Admin content-management interface completed.
-   [ ] Responsive and accessibility checks completed.
-   [ ] Frontend-to-backend integration tests completed.

### Backend and data

-   [ ] Current backend commit passes CI.
-   [ ] Production environment variables configured.
-   [ ] All production migrations reviewed and applied.
-   [ ] Authentication and role authorization tested end to end.
-   [ ] CORS and cookie behavior verified on production domains.
-   [ ] API and worker are supervised and monitored.
-   [ ] Error handling and logs verified.

### Infrastructure and operations

-   [ ] SSH and firewall hardened.
-   [ ] TLS configured and renewal automated.
-   [ ] Redis private and protected.
-   [ ] Database backups and restoration tested.
-   [ ] Disk, memory, CPU, and service health monitored.
-   [ ] Deployment and rollback procedures documented.
-   [ ] Billing and resource usage monitored.

### Code execution

-   [ ] Judge0 and all compiler images support the deployment
    architecture.
-   [ ] Sandbox runtime works end to end.
-   [ ] Network isolation verified.
-   [ ] CPU, memory, process, and wall-time limits verified.
-   [ ] Malicious-input and escape testing completed.
-   [ ] Public execution endpoint protected against abuse.
-   [ ] Execution service is not publicly exposed.

------------------------------------------------------------------------

## 18. Contributing

1.  Create a feature branch.
2.  Make a focused change.
3.  Add or update tests.
4.  Run the backend test and audit commands.
5.  Open a pull request with a clear description and verification notes.

Do not commit `.env` files, production credentials, database dumps, or
private SSH keys.

------------------------------------------------------------------------

## 19. License

The repository currently declares the backend package license as `ISC`.
Confirm the intended project-wide license and add a root-level `LICENSE`
file before distributing the complete project. Do not assume that a
package-level license automatically covers every asset or third-party
component.

------------------------------------------------------------------------

## 20. Project links

-   **Repository:** https://github.com/ssyahya1/skillforge
-   **Issues:** https://github.com/ssyahya1/skillforge/issues

------------------------------------------------------------------------

**SkillForge --- Learn programming by building, practicing, and
improving.**
