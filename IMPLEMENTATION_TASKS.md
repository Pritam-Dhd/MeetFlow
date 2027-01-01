# MeetFlow — Implementation Feature Breakdown

**Purpose:** Divide the product specification into small, reviewable implementation tasks.  
**Source of truth:** [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md) contains full product requirements, table definitions, API examples, security requirements, and provider references.  
**Status:** Planning document; no application code.

## How to use this plan

- Follow explicit dependencies and the reviewable delivery slices below; phase order is a guide rather than a reason to block independent work.
- Keep each task independently reviewable. Split a task again if it becomes too large for a short development cycle.
- Close a task only after its checklist and “Done when” condition are met.
- Use the source specification for exact column names, endpoint schemas, UI route details, and policy copy.
- P0 is required for MVP, P1 is a polished MVP capability, and P2 is future work.
- Provider/model items marked open require evaluation and a recorded decision before production use.

**For every implementation task:** Assess Sentry error monitoring, PostHog product events, and Playwright browser coverage as part of the task. Add or update the relevant instrumentation and synthetic browser tests alongside the feature; document when a tool is not applicable. Keep telemetry privacy-minimized and disabled until the required processing, disclosure, and consent/opt-out decisions are approved.

## Confirmed baseline

| Area | Decision |
|---|---|
| Audience / app | Small startup and remote product teams; responsive web app |
| Web interface languages | Multilingual web UI required; launch locales are undecided; English is the fallback |
| Meeting intake | Manual audio/video uploads only; maximum one hour per meeting |
| Speech and AI content | English transcription and analysis only; open-source speech models on GPU workers; exact stack undecided |
| AI workflow | Summary, decisions, actions, evidence quote/timestamp; user reviews each item before task creation |
| Work tracking | Built-in board with fixed To do, In progress, Done statuses |
| Projects | A meeting may be linked to zero or one project |
| Search | Keyword search over meeting titles, transcripts, and summaries |
| Workspace | Multiple workspaces per user; owner, admin, and member roles |
| Notifications | In-app and email |
| Follow-up emails | Editable drafts in MeetFlow for copy/download; no mailbox connection or auto-send |
| Privacy | Consent confirmation; delete raw recordings after 90 days; transcripts/summaries remain until workspace deletion |
| Authentication | Clerk; Google sign-in and passwordless email |
| Architecture | Next.js, separate Express REST API, Python speech worker, PostgreSQL/Prisma, S3-compatible object storage, Redis Streams, SSE |
| Billing | Free and paid per-user plans; NPR via eSewa/Khalti customer-approved monthly payment links; international USD via Stripe |
| LLM | OpenRouter free models only in production; individually vetted allowlist; fail closed if no model satisfies privacy policy |
| Hosting | One primary region is acceptable; cloud vendor remains open |

## Decisions that remain open

- Exact ASR, diarization, alignment model, and GPU configuration.
- Exact OpenRouter free model IDs and approved endpoint privacy terms.
- Whether a hosted OpenRouter endpoint meets transcript privacy terms; a self-hosted alternative requires an explicit change to the current free-OpenRouter-only policy.
- Cloud vendor, region, backup retention, RPO, and RTO.
- Final supported media types and upload-size limit. The source spec proposes 2 GB for evaluation.
- Which languages the web interface should support at launch, and whether locale preference is per-user or browser-based.
- Final usage and pricing. Proposals to validate: Free 3 hours/workspace/month, paid 10 hours/seat/month, USD 19/user/month.

## Dependency overview

~~~mermaid
flowchart LR
    D[Provider and product decisions] --> F[Platform foundation]
    F --> A[Auth and workspaces]
    F --> U[Upload and storage]
    U --> P[Speech processing]
    P --> I[AI insights and review]
    I --> W[Tasks and projects]
    P --> H[History and search]
    I --> N[Notifications and drafts]
    W --> N
    A --> B[Billing]
    U --> S[Privacy and retention]
    F --> O[Production operations]
    A --> O
    U --> O
    P --> O
    I --> O
    W --> O
    N --> O
    B --> O
~~~

## Phase 0 — Resolve launch blockers

### MF-001 — Benchmark speech model candidates · P0

**Goal:** Select an open-source English speech stack against quality, speed, license, and hardware needs.  
**Build:** Benchmark ASR, diarization, and alignment on representative meetings; keep the final stack open until results are reviewed.  
**Depends on:** None.  
**Done when:** A written comparison selects a stack or records why no option is launch-ready.

- [ ] Prepare consented or appropriately licensed English meeting samples.
- [ ] Compare word error rate, diarization quality, timestamp accuracy, GPU memory, and processing time.
- [ ] Review licenses and measure one-hour processing under the intended concurrency.

### MF-002 — Approve the LLM endpoint policy · P0

**Goal:** Decide which free OpenRouter endpoints may receive transcript text.  
**Build:** Define a versioned allowlist and review cadence. Production processing must stop safely when no endpoint passes the privacy gate.  
**Depends on:** None.  
**Done when:** The OpenRouter endpoint policy and fail-closed behavior are approved, or no eligible endpoint is found and processing remains blocked.

- [ ] Review provider retention, training, region, rate limit, and structured-output terms.
- [ ] Document approved model IDs, provider endpoints, and how approvals are rechecked.
- [ ] Decide whether any hosted free OpenRouter endpoint is acceptable. If self-hosting is required instead, record it as a proposed provider-policy change for user approval; do not implement it as an automatic fallback.

### MF-003 — Validate payment provider flows · P0

**Goal:** Confirm provider capabilities before building subscription state around them.  
**Build:** Verify Stripe for international USD through the supported-country entity and eSewa/Khalti for customer-approved NPR renewals.  
**Depends on:** Provider onboarding.  
**Done when:** Sandbox payment, webhook, failure, cancellation, refund, and reconciliation flows are documented.

- [ ] Confirm eligible legal entity, merchant account, settlement, currencies, and supported payment methods.
- [ ] Exercise Stripe subscription events and eSewa/Khalti payment verification in sandbox.
- [ ] Record renewal, grace period, failure, refund, cancellation, and support procedures.

### MF-004 — Validate usage limits and unit costs · P0

**Goal:** Turn proposed quotas and price points into configurable, measured launch values.  
**Build:** Measure GPU, storage, LLM, egress, retry, and shared infrastructure costs. Treat the proposed Free/paid allowances and USD 19 price as hypotheses.  
**Depends on:** MF-001 and MF-002.  
**Done when:** Approved quotas/prices are recorded and can be changed without code edits.

- [ ] Measure inference and storage cost for representative one-hour audio and video.
- [ ] Measure LLM request volume, provider limits, failure rates, and retry cost.
- [ ] Approve free/paid limits, price, currencies, and over-limit behavior.

### MF-005 — Finalize upload rules and consent copy · P0

**Goal:** Define safe media input and required uploader confirmation.  
**Build:** Approve containers/codecs, size cap, duration validation, and versioned consent wording.  
**Depends on:** MF-001 and storage/worker evaluation.  
**Done when:** The upload allowlist and consent text are ready for product and legal review.

- [ ] Define supported types/codecs and final maximum byte size.
- [ ] Enforce the one-hour meeting limit and define malformed-file behavior.
- [ ] Approve the rights/consent confirmation and participant-facing guidance.

## Phase 1 — Repository and service foundation

### MF-101 — Create monorepo and service skeletons · P0

**Goal:** Establish clear ownership for the web app, API, Node worker, and Python worker.  
**Build:** Create the agreed workspace layout and shared package boundaries.  
**Depends on:** None.  
**Done when:** Each service has a minimal build/run command and documented ownership.

- [ ] Create Next.js, Express API, Node worker, and Python speech worker applications.
- [ ] Install the Sentry, PostHog, and Playwright dependencies during project setup; configure them through the monitoring, analytics, and browser-testing tasks below, without enabling production telemetry before the required privacy review.
- [ ] Create shared API-contract, shared-types, email-template, and infrastructure directories.
- [ ] Add root README with setup, commands, environment configuration, and service boundaries.

### MF-102 — Build local development environment · P0

**Goal:** Run essential dependencies locally without production credentials.  
**Build:** Add Docker Compose dependencies, safe provider mocks, and sample data.  
**Depends on:** MF-101.  
**Done when:** A developer can start the baseline stack from documented instructions.

- [ ] Add PostgreSQL, Redis, S3-compatible local storage, and email sandbox.
- [ ] Add mock LLM responses and payment/webhook fixtures.
- [ ] Provide health checks, sample workspace data, and example environment variables.

### MF-103 — Set up Prisma schema and database conventions · P0

**Goal:** Apply tenant ownership, constraints, and migrations consistently.  
**Build:** Configure Prisma/PostgreSQL with UUIDs, UTC timestamps, migration flow, and shared enums.  
**Depends on:** MF-101 and MF-102.  
**Done when:** Migrations build a clean database and enforce the shared schema conventions.

- [ ] Define naming, timestamp, enum, nullability, and foreign-key conventions.
- [ ] Add initial users, workspaces, memberships, invitations, audit, and outbox tables.
- [ ] Add tenant indexes, composite constraints, and migration instructions.

### MF-104 — Define versioned REST/OpenAPI contracts · P0

**Goal:** Keep API implementation and client types aligned.  
**Build:** Use OpenAPI as the source for /v1 route contracts and validate requests/responses.  
**Depends on:** MF-101.  
**Done when:** Contract drift is caught in CI and all API modules follow common conventions.

- [ ] Define pagination, date/ID formats, idempotency, and standard error envelope.
- [ ] Document initial health, identity, workspace, and membership APIs.
- [ ] Add request validation and OpenAPI lint/drift checks.

### MF-105 — Add error handling, logging, and health checks · P0

**Goal:** Make failures diagnosable without recording sensitive meeting content.  
**Build:** Add request IDs, safe structured logs, error mapping, readiness/liveness, and trace context.  
**Depends on:** MF-101 and MF-104.  
**Done when:** Services return stable error codes and diagnostics can trace requests/jobs safely.

- [ ] Map validation, auth, permission, conflict, quota, provider, and internal errors consistently.
- [ ] Redact tokens, signed URLs, transcripts, media, and payment data from logs/traces.
- [ ] Add service health endpoints and baseline request/job metrics.

### MF-106 — Add CI and dependency checks · P0

**Goal:** Make builds, schema, and dependency quality repeatable.  
**Build:** Add CI for TypeScript, Python, Prisma, OpenAPI, and container builds.  
**Depends on:** MF-101 through MF-105.  
**Done when:** Every code change receives deterministic build and safety checks.

- [ ] Run format, lint, typecheck, and unit-test commands for each service.
- [ ] Validate migrations and API contracts in CI.
- [ ] Add secret, dependency, and container image scanning with pinned dependencies.
- [ ] Limit CI permissions and credentials; do not expose production secrets to untrusted changes. Record and address advisory findings rather than relying on a scan alone.

## Phase 2 — Identity, workspaces, and app shell

### MF-201 — Configure Clerk sign-in · P0

**Goal:** Support Google and passwordless email authentication.  
**Build:** Integrate Clerk into Next.js and verify sessions/JWTs in Express; do not request Gmail scopes.  
**Depends on:** MF-101, MF-104, MF-105.  
**Done when:** Protected UI and API routes reject missing or invalid sessions.

- [ ] Configure Google OAuth and passwordless email code/link.
- [ ] Verify tokens server-side and map Clerk identities to local users.
- [ ] Build sign-in, sign-up, sign-out, expired-session, and unauthorized states.

### MF-202 — Implement workspaces and membership context · P0

**Goal:** Let users create and switch between multiple workspaces.  
**Build:** Add workspace create/list/read/update APIs and active-workspace selection.  
**Depends on:** MF-103 and MF-201.  
**Done when:** Workspace switching changes all page and API context without leaking data.

- [ ] Implement workspace and membership models and endpoints.
- [ ] Build workspace creation, rename, timezone, member list, and privacy/retention disclosure screens.
- [ ] Scope client data and API access to the selected authorized workspace.

### MF-203 — Enforce roles and tenant isolation · P0

**Goal:** Apply owner/admin/member permissions on every tenant-owned operation.  
**Build:** Use database memberships as authority; never trust browser-supplied roles or workspace ownership.  
**Depends on:** MF-202.  
**Done when:** Cross-workspace ID substitution and unauthorized role operations are rejected.

- [ ] Implement reusable role and membership checks in the API.
- [ ] Scope tenant reads/writes to workspace ID and add composite constraints where needed.
- [ ] Add cross-tenant authorization tests and audit sensitive membership changes.

### MF-204 — Add invitations and member management · P0

**Goal:** Let owners/admins invite members and manage workspace roles.  
**Build:** Add invitation creation, expiry, revocation, acceptance, and role/status changes.  
**Depends on:** MF-203 and MF-901 email delivery.  
**Done when:** An invitation can be accepted only once, into its intended workspace, before expiry.

- [ ] Store secure invitation tokens/hashes, expiration, inviter, email, role, and status.
- [ ] Add invite/list/revoke/accept and member role APIs plus management UI.
- [ ] Send invitation email and audit membership changes.

### MF-205 — Build responsive workspace shell · P0

**Goal:** Provide consistent navigation and workspace context for signed-in pages.  
**Build:** Add route layout, workspace switcher, role-aware navigation, and common loading/error states.  
**Depends on:** MF-201 and MF-202.  
**Done when:** Navigation works at mobile/desktop sizes and by keyboard.

- [ ] Add workspace navigation, account menu, breadcrumbs, and selected workspace indicator.
- [ ] Show settings actions according to role.
- [ ] Add focus states, skeletons, empty states, and route error boundaries.

## Phase 3 — Public pages and shared UI

### MF-301 — Build public product and policy pages · P1

**Goal:** Explain the product, pricing, privacy, and terms before sign-in.  
**Build:** Add landing, pricing, privacy, and terms pages with accurate AI and retention disclosures.  
**Depends on:** MF-205 and approved policy copy.  
**Done when:** Public content reflects actual MVP capability and does not promise unvalidated service levels.

- [ ] Build /, /pricing, /privacy, and /terms routes.
- [ ] Explain meeting limits, plan allowances, AI processing, and recording responsibility.
- [ ] Add sign-up links, metadata, and responsive layouts.

### MF-302 — Build shared design system and accessibility baseline · P1

**Visual direction:** Use the selected Coastal teal direction in [DESIGN_STYLE_PROPOSALS.md](DESIGN_STYLE_PROPOSALS.md); the dark palette and remaining styling decisions require review.

**Goal:** Reuse accessible components and consistent visual tokens across features.  
**Build:** Create tokens, form controls, dialogs, alerts, status displays, tabs, and feedback patterns.  
**Depends on:** MF-205.  
**Done when:** Feature pages compose the shared components and meet the initial accessibility baseline.

- [ ] Define color, typography, spacing, focus, border, and status tokens.
- [ ] Add accessible buttons, inputs, dialogs, toasts, tabs, badges, and inline validation.
- [ ] Support semantic labels, non-color status, visible focus, reduced motion, and keyboard use.

### MF-303 — Add multilingual support for the web UI · P0

**Goal:** Let users use the web interface in multiple languages while keeping meeting processing English-only.  
**Build:** Add localization infrastructure for public and signed-in web pages. Localize interface text and formatting; transcript, summary, and AI output language remains English in the MVP.  
**Depends on:** MF-205 and MF-302.  
**Done when:** A user can select a supported interface language and complete core web journeys without untranslated interface strings.

- [ ] Select launch UI languages and the locale preference behavior; keep English as the fallback.
- [ ] Add Next.js locale routing or the selected locale strategy and translation catalogs for navigation, forms, errors, accessibility text, and public pages.
- [ ] Add a language selector and locale-aware date, time, number, and currency formatting.
- [ ] Test language switching, missing translation fallback, and key upload/review/task/billing journeys.
- [ ] Keep audio transcription, transcript text, summaries, decisions, action extraction, and generated follow-up content English-only for MVP.

## Phase 4 — Meeting upload and media storage

### MF-400 — Define object-storage integration · P0

**Goal:** Give the API and web app a cloud-neutral path to private S3-compatible storage.  
**Build:** Define the storage adapter and local implementation; production vendor provisioning follows the cloud decision.  
**Depends on:** MF-101 and MF-102.  
**Done when:** The application can create signed upload/download URLs and store private object metadata through the adapter.

- [ ] Define storage interface, object naming, metadata, checksum, and error behavior.
- [ ] Configure local S3-compatible storage and required browser CORS for signed transfers.
- [ ] Document production encryption, bucket privacy, lifecycle, and version-deletion requirements. Verify a design that cuts off already-issued download URLs at deletion or expiry; a database state change alone does not revoke a signed URL.

### MF-401 — Implement meeting and upload-intent API · P0

**Goal:** Create a workspace meeting and short-lived upload authorization.  
**Build:** Validate title, optional project, file metadata, consent, duration, and quota before issuing an upload URL.  
**Depends on:** MF-103, MF-203, MF-400, MF-005, MF-701.1, MF-1001.1, MF-1101.1.
**Done when:** Only an authorized member can create a valid upload intent with recorded consent and an atomic quota reservation.

- [ ] Add meeting, media asset, and consent fields/tables from the source schema.
- [ ] Validate workspace/project membership, declared media metadata, and usage; treat duration and other client claims as untrusted until MF-404 verifies the uploaded object.
- [ ] Return short-lived signed upload details without exposing reusable object keys.

### MF-402 — Build upload and consent interface · P0

**Goal:** Let a member select a file, choose a project, confirm consent, and see transfer status.  
**Build:** Add /meetings/new with drag/drop, file picker, upload progress, cancel, and retry.  
**Depends on:** MF-205, MF-302, MF-401.  
**Done when:** Limits, consent, progress, failures, and successful processing handoff are clear.

- [ ] Show approved formats, one-hour limit, and final maximum upload size.
- [ ] Require versioned rights/consent confirmation before upload starts.
- [ ] Support progress, cancellation, recoverable failures, and duplicate prevention.

### MF-403 — Upload to private object storage · P0

**Goal:** Store large files outside web/API servers with private access.  
**Build:** Upload directly from browser to S3-compatible storage via short-lived signed URL.  
**Depends on:** MF-401 and MF-402.  
**Done when:** Objects are private, checksummed, and tied to the correct meeting/workspace.

- [ ] Generate short-lived signed upload URLs with required headers.
- [ ] Generate random object keys; store verified size/checksum metadata.
- [ ] Prevent public access and allow downloads only through authorized signed links.

### MF-404 — Validate and finalize uploaded media · P0

**Goal:** Reject unsafe or unsupported files before queueing speech work.  
**Build:** Verify object existence, actual byte size, signature, checksum, duration, container, and codec in isolation.  
**Depends on:** MF-403 and MF-005.  
**Done when:** Invalid uploads fail with safe actionable errors; only valid files enter processing.

- [ ] Add idempotent upload-complete API and verify storage metadata.
- [ ] Parse media with resource/time limits and no network access by default.
- [ ] Enforce approved size/type/codec rules and one-hour duration limit.
- [ ] Test spoofed containers, malformed/truncated media and decompression/resource-exhaustion inputs in isolation; clean up rejected objects and release reserved quota idempotently.

### MF-405 — Build meeting list and detail shell · P0

**Goal:** Let users find meetings and understand processing state.  
**Build:** Add workspace-scoped meeting history, pagination, filters, and detail shell.  
**Depends on:** MF-401, MF-404, MF-205.  
**Done when:** A member can reopen a meeting and see its current status or a useful failure state.

- [ ] Add meeting list/detail queries with workspace filters and stable pagination.
- [ ] Build /meetings and meeting detail routes.
- [ ] Show uploaded, queued, transcribing, analyzing, review-required, complete, failed, and deleted-media states.

## Phase 5 — Queue, speech processing, and transcript

### MF-501 — Add transactional outbox and Redis Streams · P0

**Goal:** Dispatch processing jobs reliably across PostgreSQL and Redis.  
**Build:** Persist outbox/job state in PostgreSQL, publish to Redis Streams, and make consumers idempotent.  
**Depends on:** MF-103 for MF-501.1; MF-404 for MF-501.2.
**Done when:** Duplicate upload-complete calls cannot duplicate work and pending outbox events can be replayed.

- [ ] Add processing run, stage, attempt, progress, and idempotency fields.
- [ ] Publish outbox events and track consumer acknowledgements.
- [ ] Add backoff, retry, failure/dead-letter inspection, and safe replay.

### MF-502 — Build Python speech worker container · P0

**Goal:** Run media processing and model inference outside the API process.  
**Build:** Create a Python queue consumer with bounded resource use and GPU runtime support.  
**Depends on:** MF-001 and MF-501.  
**Done when:** A sample recording completes through a worker in an isolated environment.

- [ ] Add job consumer, health checks, cancellation, structured logs, and temp-file cleanup.
- [ ] Retrieve media privately; restrict network, CPU, memory, disk, and wall time.
- [ ] Pin runtime dependencies and document hardware requirements.

### MF-503 — Add timestamped English transcription · P0

**Goal:** Create readable transcript segments linked to meeting time.  
**Build:** Integrate the selected ASR model behind a replaceable adapter and persist model provenance.  
**Depends on:** MF-001 and MF-502.  
**Done when:** Transcript versions and ordered timestamped segments are stored and quality-evaluated.

- [ ] Normalize supported audio/video and split into bounded chunks when needed.
- [ ] Store transcript version, ordered segments, start/end milliseconds, language, and word count.
- [ ] Record model/version and processing metrics without logging transcript text.

### MF-504 — Add diarization and speaker renaming · P0

**Goal:** Label meeting-local speaker turns and let users rename labels.  
**Build:** Store diarization labels and segment references; do not perform voice identity matching.  
**Depends on:** MF-001 and MF-503.  
**Done when:** A speaker rename updates all relevant transcript segments.

- [ ] Add meeting-local speaker records and transcript segment references.
- [ ] Add speaker rename API and accessible transcript controls.
- [ ] Do not store voiceprints or match speakers across meetings.

### MF-505 — Build transcript view and corrections · P0

**Goal:** Let users read, navigate, and correct transcript text.  
**Build:** Add timestamp navigation and versioned edits so AI output can identify its input transcript.  
**Depends on:** MF-503 and MF-504.  
**Done when:** Corrections persist and downstream analysis can detect transcript-version changes.

- [ ] Build transcript timeline with speaker labels and timestamp links.
- [ ] Add segment correction API and transcript revision/version records.
- [ ] Define re-analysis behavior or mark existing insights as based on an older version.

### MF-506 — Add processing status, retry, and timing · P0

**Goal:** Make background processing understandable and recoverable.  
**Build:** Track validate, transcribe, diarize, analyze, and notify stages with progress and retry rules.  
**Depends on:** MF-501 through MF-504.  
**Done when:** Failures are visible/retryable and one-hour processing performance is measured.

- [ ] Persist stage, status, attempts, progress, timestamps, and safe error codes.
- [ ] Add authorized retry API/UI for retryable stages.
- [ ] Benchmark one-hour recordings at documented GPU/concurrency settings against the under-ten-minute goal.

## Phase 6 — AI analysis and human review

### MF-601 — Build privacy-gated OpenRouter adapter · P0

**Goal:** Send transcript text only to approved, configured endpoints.  
**Build:** Add server-side credentials, vetted allowlist, output validation, limits, and fail-closed behavior.  
**Depends on:** MF-002 and MF-105.  
**Done when:** Unapproved endpoints cannot receive transcript content and outages never weaken privacy rules.

- [ ] Store provider keys server-side and version allowed model/provider IDs.
- [ ] Enforce endpoint policy, timeout, request-size, retry, and structured-output rules.
- [ ] Exclude prompt/response bodies from logs and traces; fail closed when allowlist is empty.

### MF-602 — Generate summaries and key points · P0

**Goal:** Produce a useful overview tied to a transcript version.  
**Build:** Add versioned prompts and structured summary output for meeting overview.  
**Depends on:** MF-505 and MF-601.  
**Done when:** Schema-valid summaries display in the meeting page with model/prompt provenance.

- [ ] Define summary/key-point output schema and length limits.
- [ ] Persist summary version, source transcript version, model, and prompt version.
- [ ] Build summary view with loading, retry, empty, and failure states.

### MF-603 — Extract decisions/actions with evidence · P0

**Goal:** Identify decisions and proposed work, preserving source evidence.  
**Build:** Store typed insights with confidence, prompt/model version, quote, transcript time range, and supported classification fields.  
**Depends on:** MF-505 and MF-601.  
**Done when:** Every displayed item has a valid source quote/timestamp or is withheld as unsupported.

- [ ] Define and validate structured decision/action output.
- [ ] Suggest type, priority, and project context only when supported by meeting evidence; allow unknown values.
- [ ] Add insight and evidence tables linked to transcript segments and time offsets.
- [ ] Check quote, timestamp, duplicate, and unsupported-claim quality.

### MF-604 — Suggest owners and due dates · P0

**Goal:** Reduce manual work while keeping assignment/date choices under user control.  
**Build:** Suggest valid workspace members and dates only when supported; allow no suggestion.  
**Depends on:** MF-203 and MF-603.  
**Done when:** Suggestions remain visibly unapproved until a reviewer confirms or edits them.

- [ ] Validate suggested assignees are active workspace members.
- [ ] Normalize dates with meeting/workspace timezone context and preserve uncertainty.
- [ ] Store suggestions separately from reviewer-confirmed values.

### MF-605 — Build insight review queue · P0

**Goal:** Let users edit, approve, or reject each decision/action individually.  
**Build:** Add evidence-linked review cards, classification/assignment suggestions, and durable reviewer state.  
**Depends on:** MF-603 and MF-604.  
**Done when:** Only approved actions can create tasks; decisions can be approved and retained as decisions.

- [ ] Add edit/reject and decision-approval APIs with reviewer, time, and optional rejection reason. Action approval must use the atomic task-creation operation in MF-606; do not persist an approved action separately.
- [ ] Build Actions tab with quote, timestamp jump, confidence, type/priority/project and owner/date suggestions, and review state.
- [ ] Keep keyboard-accessible approval/rejection flows and audit changes.

### MF-606 — Create task once from approved action · P0

**Goal:** Convert a reviewed action item into a task atomically.  
**Build:** In one transaction, approve insight and create linked task with initial To do status.  
**Depends on:** MF-605.1 and MF-702.
**Done when:** Duplicate approval/retry cannot create duplicate tasks or inconsistent review state.

- [ ] Enforce unique task-per-insight and idempotent approval.
- [ ] Validate workspace/project/meeting/assignee consistency.
- [ ] Return task link and show confirmation in the review UI.

## Phase 7 — Projects and task workflow

### MF-701 — Implement project management · P0

**Goal:** Group tasks and optionally relate a meeting to one project.  
**Build:** Add workspace-scoped project list/detail/create/update/archive.  
**Depends on:** MF-203 and MF-103.  
**Done when:** Project IDs cannot cross workspaces and meetings support zero or one project.

- [ ] Add project schema, constraints, indexes, API routes, and OpenAPI definitions.
- [ ] Build project list/detail/create/edit/archive pages.
- [ ] Show related meetings and tasks; add optional project choice during upload.

### MF-702 — Implement task data and APIs · P0

**Goal:** Persist task fields, assignments, source links, and activity.  
**Build:** Add create/read/update/archive endpoints with fixed status values and relationship validation.  
**Depends on:** MF-701.1 and MF-103.
**Done when:** Task, source meeting, project, insight, and assignee remain in the same workspace.

- [ ] Add tasks and task_activity schema, constraints, and indexes.
- [ ] Implement task list/detail/create/update/archive APIs.
- [ ] Validate member assignment, project/source links, and status transitions.

### MF-703 — Build task list and board · P0

**Goal:** Make the built-in tracker the main place to manage work.  
**Build:** Add task list, fixed three-column board, and task detail panel.  
**Depends on:** MF-702 and MF-302.  
**Done when:** Users can create, edit, assign, and change status using mouse or keyboard.

- [ ] Build /tasks and /tasks/board with filters for status, assignee, project, due date, and source.
- [ ] Show evidence/source meeting and task activity in details.
- [ ] Support accessible status updates without drag and drop.

### MF-704 — Calculate project progress · P0

**Goal:** Show deterministic project completion from task states.  
**Build:** Calculate Done / non-archived tasks, and show “not started” when no active tasks exist.  
**Depends on:** MF-702.  
**Done when:** Progress refreshes after status/archive changes and uses one backend rule.

- [ ] Implement and document the progress calculation in one domain service.
- [ ] Recompute or invalidate aggregates when task status/archive changes.
- [ ] Display progress and task counts on project and dashboard pages.

### MF-705 — Draft narrative progress updates · P1

**Goal:** Help explain project progress while keeping publication under human control.  
**Build:** Generate editable “AI draft” from tasks and approved meeting outcomes.  
**Depends on:** MF-602, MF-603, MF-704, MF-601.  
**Done when:** An authorized user must review and publish; drafts show their source context.

- [ ] Add progress draft/publish records and APIs.
- [ ] Build generate, edit, preview, and publish controls.
- [ ] Label generated text as AI draft until a user publishes it.

## Phase 8 — History, search, and dashboard

### MF-801 — Complete meeting detail tabs · P0

**Goal:** Connect summary, transcript, actions, tasks, and follow-up around one meeting.  
**Build:** Finish Summary, Transcript, Actions, and Email Draft navigation and cross-links.  
**Depends on:** MF-405, MF-505, MF-602, MF-605.  
**Done when:** A user can move from an insight to evidence and its created task without losing context.

- [ ] Build all meeting detail routes and tab navigation.
- [ ] Show project, status, summary, transcript, review results, and task links.
- [ ] Handle loading, processing, error, deleted-media, empty, and permission states.

### MF-802 — Add meeting history and filters · P0

**Goal:** Browse prior meetings efficiently within a workspace.  
**Build:** Add paginated history with title query, status, project, and date filters.  
**Depends on:** MF-405.  
**Done when:** Results are stable, workspace-scoped, and open the correct meeting.

- [ ] Implement list API with workspace scope, filters, and cursor pagination.
- [ ] Build meeting history page, search input, filters, and empty states.
- [ ] Add indexes for common workspace/status/project/date queries.

### MF-803 — Add PostgreSQL keyword search · P0

**Goal:** Search meeting titles, transcript text, and summaries with contextual results.  
**Build:** Use PostgreSQL full-text search initially; semantic search is future scope.  
**Depends on:** MF-602 and MF-802.  
**Done when:** Search returns scoped, paginated snippets and transcript timestamps where available.

- [ ] Add indexes for titles, summaries, and transcript content.
- [ ] Implement safe query parsing, ranking, result limits, and workspace filtering.
- [ ] Build /search with snippets and links to the matching meeting/time.

### MF-804 — Build workspace dashboard · P1

**Goal:** Give users a current view of meetings, tasks, projects, and usage.  
**Build:** Show recent meetings, processing, overdue/unassigned tasks, project snapshots, and usage.  
**Depends on:** MF-405, MF-703, MF-704, MF-1002.  
**Done when:** Dashboard cards navigate to relevant work and first-use states guide next steps.

- [ ] Add workspace dashboard summary API.
- [ ] Build recent meetings, processing status, task attention, progress, and usage cards.
- [ ] Add first-upload, empty workspace, loading, and service-failure states.

## Phase 9 — Notifications, SSE, and email drafts

### MF-901 — Add Resend transactional email service · P1

**Goal:** Send product email through a reusable, retryable delivery service.  
**Build:** Add Resend adapter and versioned templates; minimize meeting content in emails.  
**Depends on:** MF-101 and MF-105.  
**Done when:** Delivery is idempotent, status-tracked, and uses sandbox configuration outside production.

- [ ] Configure server-side API key, sender domain, and test/sandbox mode.
- [ ] Add invitation, processing, assignment/due, and billing reminder templates.
- [ ] Store delivery state/provider ID and avoid transcript/media content by default.

### MF-902 — Implement in-app notifications · P1

**Goal:** Notify users about processing, assigned work, due dates, and billing reminders.  
**Build:** Add user-owned notification storage, list/read API, and notification center.  
**Depends on:** MF-103 and MF-901.  
**Done when:** Users can only read/update their own notifications in an authorized workspace.

- [ ] Add notification schema, API, ownership checks, and duplicate prevention.
- [ ] Build notification badge and /notifications list with read/unread state.
- [ ] Add producers for agreed MVP notification types.

### MF-903 — Add authenticated SSE updates · P1

**Goal:** Stream processing and notification changes to the web app.  
**Build:** Add workspace-scoped SSE with reconnect and expiry behavior.  
**Depends on:** MF-203, MF-506, MF-902.  
**Done when:** Reconnected clients recover current state and unauthorized streams close.

- [ ] Define safe event types/payloads without transcripts or secrets.
- [ ] Add authorization, heartbeat, reconnect cursor, expiry, and connection limits.
- [ ] Update UI from events with a refresh fallback.

### MF-904 — Generate and edit follow-up drafts · P1

**Goal:** Prepare a follow-up email without sending it or granting mailbox access.  
**Build:** Generate from summary and approved actions; store editable draft in MeetFlow for copy/download.  
**Depends on:** MF-602, MF-605, MF-601.  
**Done when:** No email send endpoint or Gmail permission is used.

- [ ] Add draft schema and generate/read/edit APIs for recipients, subject, body, and timestamps.
- [ ] Build editor with copy/download and editable-draft labeling.
- [ ] Keep Google sign-in scopes to identity only; do not request Gmail access.

### MF-905 — Add due-date and renewal reminders · P1

**Goal:** Send scheduled reminders without duplicates.  
**Build:** Add worker schedules for task due dates and manual renewal invoices, honoring user/workspace timezone.  
**Depends on:** MF-702, MF-902, MF-1004.  
**Done when:** Completed, rescheduled, or paid items cancel future reminders.

- [ ] Define reminder timing, cancellation, and timezone behavior.
- [ ] Add scheduled jobs with unique idempotency keys.
- [ ] Send in-app/email reminders and track delivery failures.

## Phase 10 — Plans, metering, and payments

### MF-1001 — Implement plan catalog and usage metering · P0

**Goal:** Enforce Free and paid processing-hour allowances atomically.  
**Build:** Add configurable plans/prices and usage records for processed media duration.  
**Depends on:** MF-004, MF-103, MF-501.1.
**Done when:** Concurrent uploads cannot bypass quota and retries do not double-count usage.

- [ ] Add plans, prices, subscriptions, usage events, invoices, and relevant indexes.
- [ ] Implement workspace usage summaries and atomic pre-processing quota checks.
- [ ] Configure proposal values as data; do not hard-code unapproved pricing/allowances.

### MF-1002 — Build billing and usage pages · P0

**Goal:** Show current plan, usage, seats, invoices, and payment status.  
**Build:** Add owner/admin billing UI with currency and renewal mode explained.  
**Depends on:** MF-1001 and MF-205.  
**Done when:** Users understand limits and state before starting a payment flow.

- [ ] Build /settings/billing plan, seat, usage, invoice, and payment state views.
- [ ] Show NPR/USD, renewal mode, period dates, grace state, and allowance.
- [ ] Enforce role access and handle past-due, canceled, loading, and failure states.

### MF-1003 — Integrate Stripe international billing · P0

**Goal:** Offer approved international USD subscriptions through Stripe.  
**Build:** Create checkout server-side and update access only from verified events.  
**Depends on:** MF-003, MF-1001, MF-1002.  
**Done when:** Duplicate events are harmless and browser redirects cannot grant paid access.

- [ ] Configure server-side Stripe products/prices and checkout.
- [ ] Verify signatures and persist unique webhook event IDs before async processing.
- [ ] Handle success, renewal, failed payment, cancellation, refund, and reconciliation.

### MF-1004 — Integrate eSewa/Khalti local payment links · P0

**Goal:** Support customer-approved monthly NPR payment, not automatic wallet debit.  
**Build:** Create invoices/payment links, verify transactions server-side, and update access.  
**Depends on:** MF-003, MF-901, MF-1001, MF-1002.  
**Done when:** Redirect parameters alone never mark an invoice paid.

- [ ] Generate NPR monthly invoice/payment links with due dates and provider references.
- [ ] Verify eSewa/Khalti status server-side and handle callbacks idempotently.
- [ ] Add invoice history, reminders, grace/expiry behavior, and reconciliation status.

### MF-1005 — Add webhook reconciliation tools · P0

**Goal:** Recover safely from delayed, repeated, or out-of-order provider events.  
**Build:** Persist minimal event records, process asynchronously, and provide audited replay.  
**Depends on:** MF-1003 and MF-1004.  
**Done when:** Subscription state can be reconciled without duplicating invoices or access changes.

- [ ] Add webhook event storage with provider/event uniqueness and replay protection.
- [ ] Add asynchronous handlers, retries, and audited manual replay.
- [ ] Add internal comparison of provider references, invoices, and subscription state.

## Phase 11 — Privacy, retention, and security

### MF-1101 — Persist consent and show privacy notices · P0

**Goal:** Preserve uploader confirmation and explain recording responsibilities.  
**Build:** Store text version, user, workspace, meeting, and timestamp; link notices from upload.  
**Depends on:** MF-005 and MF-103 for MF-1101.1; MF-401 and MF-402 for MF-1101.2.
**Done when:** Every finalized upload has a required consent record and users see privacy/AI disclosures.

- [ ] Store immutable consent confirmation metadata.
- [ ] Show versioned consent wording and privacy/AI processing notice.
- [ ] Explain uploader confirmation does not replace participant notice/consent obligations.

### MF-1102 — Delete raw and derived recordings after 90 days · P0

**Goal:** Apply the agreed retention window to all meeting media.  
**Build:** Schedule deletion of original and derived media at upload time plus 90 days.  
**Depends on:** MF-403 and MF-501.  
**Done when:** Expired objects and their versions are removed; failures retry and alert.

- [ ] Set expiration metadata for all media assets.
- [ ] Add idempotent retention worker and object-version lifecycle policy. Verify that an already-issued URL cannot retrieve expired or deleted media even if object cleanup is retrying; block release if the selected storage design cannot enforce this.
- [ ] Record deletion status and alert on repeated object deletion failures.

### MF-1103 — Implement workspace export and deletion · P0

**Goal:** Let owners manage retained workspace content and support data-rights requests.  
**Build:** Export/delete transcripts, summaries, insights, tasks, media, and related product data.  
**Depends on:** Tenant data features and MF-1102.  
**Done when:** Deletion covers DB, objects, derived data, indexes, and deletion tombstones replay after restore.

- [ ] Define owner-authorized request, confirmation, status, audit, and exception flows.
- [ ] Add policy-controlled meeting deletion and cleanup for its derived transcript, summary, insights, tasks, and media.
- [ ] Implement cascading deletion or tombstone-driven cleanup across services.
- [ ] Preserve legally required financial records separately from meeting-content retention.

### MF-1104 — Harden API, browser, and webhooks · P0

**Goal:** Apply baseline controls at service boundaries.  
**Build:** Validate schemas, restrict origins, rate-limit sensitive operations, set security headers, and verify signatures.  
**Depends on:** MF-104, MF-105, MF-201, MF-1003, MF-1004.  
**Done when:** Controls are covered by security tests and sensitive content/secrets are absent from logs.

- [ ] Configure exact CORS origins, secure auth handling, CSRF protections if cookie auth is used, and security headers.
- [ ] Limit request/query sizes and rate-limit auth, upload, search, AI, and billing endpoints.
- [ ] Verify webhook signatures against raw bodies and enforce replay/idempotency rules.
- [ ] Test expired/revoked sessions, cross-workspace object and SSE access, CSRF/origin behavior, injection in untrusted text, and forged/replayed payment and identity events.
- [ ] Review applicable controls against [OWASP ASVS 5.0.0](https://asvs.owasp.org/); record evidence, findings, owners and release decisions without claiming certification.

### MF-1105 — Add audit log and internal support views · P1

**Goal:** Trace security-sensitive changes and troubleshoot without broad meeting-content access.  
**Build:** Create separately protected /admin health/operations views and audit queries.  
**Depends on:** MF-105, MF-203, MF-501, MF-1005.  
**Done when:** Internal access is least-privileged, audited, and redacted by default.

- [ ] Record actor, workspace, action, resource, time, and request/job ID for key events.
- [ ] Protect internal routes separately from customer workspace roles.
- [ ] Show sanitized queue, webhook, service-health, and deletion failures.

### MF-1106 — Prepare privacy and compliance operations · P1

**Goal:** Document customer data handling and review jurisdiction-specific obligations.  
**Build:** Create data map, subprocessor/retention list, deletion process, and incident contact procedure.  
**Depends on:** MF-002, MF-1101 to MF-1103, cloud/provider choices.  
**Done when:** Privacy, recording, payment, tax, and cross-border handling receive appropriate review.

- [ ] Document data purposes, processors, retention, AI processing, and transfer locations.
- [ ] Prepare privacy notice, DPA/subprocessor disclosures, and access/correction/export/deletion procedures.
- [ ] Obtain jurisdiction-specific legal review; do not claim compliance based only on this plan.

## Phase 12 — Quality, deployment, and launch

### MF-1201 — Test core domain rules · P0

**Goal:** Protect permission, quota, task, project, and lifecycle invariants.  
**Build:** Add unit tests using Vitest/pytest as appropriate.  
**Depends on:** Relevant domain modules.  
**Done when:** Critical business rules have deterministic automated coverage in CI.

- [ ] Test role checks, tenant isolation, task transitions, and review-to-task idempotency.
- [ ] Test quota concurrency, usage accounting, and project progress calculation.
- [ ] Test retention, retry, payment event deduplication, and timezone reminder rules.

### MF-1202 — Test API and service integrations · P0

**Goal:** Verify API/database/queue/storage/provider boundaries and failure cases.  
**Build:** Use disposable PostgreSQL/Redis/storage and provider mocks/sandboxes.  
**Depends on:** MF-106 and feature APIs.  
**Done when:** Critical successful and failure paths run in CI without production data/secrets.

- [ ] Test OpenAPI validation, auth, workspace filtering, pagination, errors, and idempotency.
- [ ] Test upload finalization, outbox dispatch, worker retry, transcript persistence, and SSE authorization.
- [ ] Test payment verification, duplicate/out-of-order events, email retry, and deletion jobs.
- [ ] Test concurrent quota reservation and release for failed, expired, canceled and retried uploads, including outbox/worker crashes and duplicate delivery.
- [ ] Test consent persistence before finalization and ensure post-restore deletion replay precedes restored content becoming accessible.

### MF-1203 — Test frontend, E2E, and accessibility · P0

**Goal:** Protect primary journeys at desktop and mobile breakpoints.  
**Build:** Use component tests and Playwright end-to-end journeys.  
**Depends on:** MF-302, MF-303, and feature UI.  
**Done when:** Critical flows pass CI and manual keyboard/screen-reader review is recorded.

- [ ] Test upload consent, transcript navigation, insight review, task board, and billing components.
- [ ] Test workspace setup, upload-to-task, search, and payment sandbox journeys.
- [ ] Test locale switching and critical journeys in each selected web UI language.
- [ ] Review keyboard, screen reader, focus, contrast, zoom, and small-screen use.

### MF-1204 — Create AI evaluation and release gates · P0

**Goal:** Measure model and prompt quality before changing production configuration.  
**Build:** Maintain consented/de-identified examples and score speech, evidence, extraction, and schema reliability.  
**Depends on:** MF-001, MF-002, MF-503, MF-603.  
**Done when:** Model/prompt changes meet approved thresholds and trigger re-evaluation.

- [ ] Track WER, diarization, timestamps, evidence accuracy, action precision/recall, and schema validity.
- [ ] Track review acceptance/edit/rejection, latency, retry count, and provider failures.
- [ ] Version evaluation data/models/prompts; do not train on customer data without separate lawful basis and explicit policy.
- [ ] Include synthetic prompt-injection, fabricated evidence, invalid member/date and malformed-output cases; verify unsupported insights are withheld and model output cannot create tasks without human approval.

### MF-1205 — Run performance, load, and cost tests · P0

**Goal:** Validate expected early scale and processing time.  
**Build:** Test API, uploads, queue, SSE, search, and GPU workers for the initial under-100-team target.  
**Depends on:** MF-506, MF-803, MF-903, hosting choice.  
**Done when:** Capacity assumptions, bottlenecks, and cost per processed hour are recorded.

- [ ] Load test concurrent uploads, API traffic, search, SSE, and queue backlog.
- [ ] Benchmark one-hour processing at documented GPU/concurrency settings.
- [ ] Set cost and latency budgets for GPU, LLM, storage, and provider throttling.

### MF-1206 — Containerize services and environments · P0

**Goal:** Build consistent deployment units for local, staging, and production.  
**Build:** Create separate web, API, Node worker, speech worker, and migration images.  
**Depends on:** MF-101, MF-102, MF-106.  
**Done when:** Images use production-safe defaults and are not coupled to a specific cloud vendor.

- [ ] Use pinned dependencies, multi-stage builds, minimal base images, and non-root users.
- [ ] Add resource limits, health checks, and per-environment configuration boundaries.
- [ ] Never copy production recordings or secrets into development/staging.

### MF-1207 — Build deployment and migration workflow · P0

**Goal:** Deploy safely after the hosting provider is selected.  
**Build:** Add CI/CD promotion, staging checks, production rollout, and expand/contract migrations.  
**Depends on:** MF-106, MF-1206, cloud decision.  
**Done when:** Releases can be observed and rolled back without destructive startup migrations.

- [ ] Build, scan, and publish versioned images from CI.
- [ ] Deploy staging with sandbox payment flows, approved model checks, and smoke/E2E checks.
- [ ] Define production rollout/rollback and compatible database migration order.

### MF-1208 — Configure monitoring, alerts, and runbooks · P0

**Goal:** Detect service failures and recover without exposing customer content.  
**Build:** Add OpenTelemetry traces, structured metrics/logs, cost alerts, and operator procedures.  
**Depends on:** MF-105, MF-501, MF-506, MF-1005, MF-1207.  
**Done when:** Operators can diagnose processing, payment, deletion, and provider failures from safe metadata.

- [ ] Trace browser/API/jobs/workers/providers without transcript text in spans.
- [ ] Alert on queue age, slow processing, GPU budget, provider privacy blocks, failed deletion, payment drift, and backups.
- [ ] Write queue replay, provider outage, reconciliation, deletion, and incident runbooks.

### MF-1209 — Configure backups and recovery drills · P0

**Goal:** Restore service data while respecting deletion and retention rules.  
**Build:** Configure encrypted PostgreSQL backup/PITR and set RPO/RTO after cloud selection.  
**Depends on:** Cloud decision, MF-103, MF-1102, MF-1103, MF-1207.  
**Done when:** A restore drill meets approved objectives and replays deletion tombstones.

- [ ] Configure automated backups, encryption, retention, and least-privilege restore access.
- [ ] Approve RPO, RTO, backup retention, and financial-record retention.
- [ ] Run and document restore/deletion replay drills with measured recovery time.

### MF-1210 — Run controlled beta and launch review · P0

**Goal:** Validate value, quality, privacy, reliability, and unit economics with early teams.  
**Build:** Run a limited beta with small startup/remote teams and close release-gate gaps.  
**Depends on:** All P0 tasks, production readiness, and P1 tasks required by the product specification, including notifications/SSE, follow-up drafts, reminders, and privacy operations (MF-901–MF-905 and MF-1106).
**Done when:** Product owners approve broader launch from measured beta results.

- [ ] Observe consented meeting-to-task journeys and collect review/edit/rejection feedback.
- [ ] Verify isolation, 90-day deletion, quotas, payment checks, and backup restore end to end.
- [ ] Review accessibility, processing time, cost, support ownership, and incident readiness.

## Reviewable delivery slices

The IDs below are child milestones of the existing tasks, not extra product scope. Complete each in order with the relevant server authorization, validation, failure handling, and focused checks. A child can be reviewed independently; its parent is done only after all its children and the original parent acceptance criteria pass. Track the child checkboxes as work progresses. Schema changes belong to the child that needs them. If a dependency or product decision is unavailable, mark only the affected child blocked.

**MF-101**

- [ ] MF-101.1 — Create the Next.js web and Express API skeletons with documented commands.
- [ ] MF-101.2 — Create Node and Python worker skeletons with minimal run commands.
- [ ] MF-101.3 — Add shared contracts and root setup documentation only as needed by the skeletons.

**MF-401**

- [ ] MF-401.1 — Build workspace/project-scoped upload intent validation, including MF-1101.1 consent and MF-1001.1 quota reservation.
- [ ] MF-401.2 — Issue signed upload details and verify unauthorized, invalid and duplicate requests fail safely.

**MF-501**

- [ ] MF-501.1 — Build PostgreSQL outbox and Redis publisher/consumer with retry and replay independently of upload finalization.
- [ ] MF-501.2 — After MF-404, connect finalization to the outbox and verify duplicate completion cannot duplicate jobs.

**MF-605**

- [ ] MF-605.1 — Add authorized edit/reject and decision-approval state operations; do not separately approve actions.
- [ ] MF-605.2 — After MF-606, build the evidence-linked queue and wire action approval to the atomic operation.

**MF-606**

- [ ] MF-606.1 — Add the atomic approve-and-create operation with workspace validation and unique task-per-insight.
- [ ] MF-606.2 — Expose the result to the review UI and verify duplicate/retry behavior.

**MF-701**

- [ ] MF-701.1 — Add workspace-scoped project data and API needed by upload and task relationships.
- [ ] MF-701.2 — Add project management pages and related task/meeting views.

**MF-702**

- [ ] MF-702.1 — Add task schema, ownership constraints and fixed statuses.
- [ ] MF-702.2 — Add authorized task APIs with source and assignee validation.

**MF-1001**

- [ ] MF-1001.1 — After MF-004, MF-103 and MF-501.1, implement configured allowance, atomic reservation and release/reconciliation for upload attempts; expose it to MF-401. Expired, rejected and abandoned uploads must release reservations idempotently.
- [ ] MF-1001.2 — Add the remaining usage summaries and billing records, ensuring retries never double-count.

**MF-1003**

- [ ] MF-1003.1 — Create authorized Stripe checkout using approved configuration.
- [ ] MF-1003.2 — Verify and idempotently process subscription events, including failure, cancellation and refund.

**MF-1004**

- [ ] MF-1004.1 — Create NPR invoices and customer-approved payment links.
- [ ] MF-1004.2 — Verify each provider server-side and handle idempotent payment updates.
- [ ] MF-1004.3 — Add reminders, grace state and reconciliation after the underlying payment flow works.

**MF-1101**

- [ ] MF-1101.1 — Persist versioned uploader consent with actor, workspace, meeting and time before upload finalization; make it available to MF-401.
- [ ] MF-1101.2 — Add notices to the upload UI and verify finalization cannot proceed without recorded consent.

**MF-1103**

- [ ] MF-1103.1 — Add owner-authorized workspace export with scoped data and clear status.
- [ ] MF-1103.2 — Add retryable meeting and workspace deletion across records, media and derived content.
- [ ] MF-1103.3 — Verify deletion tombstones replay after restore and financial retention remains separate.

## Future work — only after MVP validation

### MF-1301 — Transcript bookmarks · P2

**Goal:** Let a workspace member save a transcript moment with a short note and return to it.

**Depends on:** MF-203, MF-505, and an owner decision on note visibility and transcript-edit behavior.

**Delivery slices**

- [ ] MF-1301.1 — Confirm note visibility (creator-only or authorized workspace members) and how bookmarks behave when a transcript is edited; document the decisions before implementation.
- [ ] MF-1301.2 — Add workspace/meeting-scoped bookmark records and authorized create, list, edit, and delete operations, with a transcript timestamp and bounded note.
- [ ] MF-1301.3 — Add an accessible transcript control and bookmark list that returns the user to the saved moment; handle deleted or changed source text according to the approved behavior.
- [ ] MF-1301.4 — Include bookmarks in the applicable export, meeting/workspace deletion and retention workflows; test wrong-workspace access, visibility, transcript revisions, deletion, and keyboard use.

**Done when:** Authorized members can save and revisit transcript moments under the approved visibility rules, without exposing notes or meeting content to unauthorized users. This is not an MVP release gate.

Other future possibilities require their own prioritization and tasks:

- Linear, Trello, Jira, and Asana integrations.
- Zoom/Meet/Drive imports or calendar bots.
- Semantic search and additional spoken languages.
- Native mobile apps, guest/client roles, enterprise SSO, and regional data residency.
- Automatic mailbox draft creation or sending.
- Custom task statuses.

## Cross-feature definition of done

Apply these checks to each feature where relevant:

- [ ] Authentication, workspace scope, and role are enforced in the API.
- [ ] Inputs/outputs are validated; loading, empty, error, and safe retry states exist.
- [ ] Visible web UI text uses translation catalogs and the selected locale; meeting/AI content remains English-only for MVP.
- [ ] Migrations, indexes, constraints, and retention/deletion effects are defined.
- [ ] Logs/analytics do not expose secrets, signed URLs, transcripts, or unnecessary personal data.
- [ ] Tests cover expected behavior plus relevant error, permission, and idempotency cases.
- [ ] Open provider/product decisions remain configurable and are not silently hard-coded.

## Sentry, PostHog, and Playwright implementation tasks

- [ ] Configure Sentry error monitoring for the application when the application exists; sanitize errors and disable collection of sensitive content and credentials.
- [ ] Review Sentry and PostHog processing terms, retention, region, disclosures, and applicable consent/opt-out requirements before production use.
- [ ] Configure PostHog with a minimal approved event set and privacy controls; prevent sensitive user content, credentials, and session identifiers from being sent.
- [ ] Configure Playwright with isolated synthetic accounts and a repeatable test environment; add a smoke test and cover critical user journeys as they are implemented.
- [ ] Verify telemetry redaction and consent/opt-out behavior, and run the Playwright suite in CI without real customer data.
