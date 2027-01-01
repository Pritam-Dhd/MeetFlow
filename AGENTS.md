# MeetFlow Agent Instructions

## Task workflow rules

- After completing each task, create `task-summaries/<branch-name>.md` on its branch. If the branch name contains `/`, preserve it as subdirectories under `task-summaries`.
- Write a detailed record of the actual changes in each file, including behavior, configuration, migrations, dependencies, risks, and outstanding work where relevant. Do not copy the task description as the summary.
- Record tests and checks already performed with commands and observed results, tests still needed, and clear QA steps with expected results and prerequisites. Identify skipped or blocked checks and their reasons; never claim unrun checks passed. Do not include secrets or sensitive user data.

- Before starting each task, create and switch to a new task-specific branch, such as `feature_taskName`.
- For frontend tasks that change the design, create a rough HTML design and obtain the user's confirmation before implementing the frontend changes.
- Whenever a question, confusion, or uncertainty arises, ask the user for clarification; do not assume or guess.

These instructions apply to the whole repository. Read them before editing. A nested AGENTS.md may add more specific rules for its directory, but it may not silently reverse a confirmed product decision.

## Read these project documents first

1. Read PROJECT_DOCUMENTATION.md for the approved product and technical specification.
2. Read IMPLEMENTATION_TASKS.md and identify the task IDs that match the requested work.
3. Check the actual repository state before assuming code, scripts, or infrastructure exist.

The two project documents are the current product source of truth. Keep them in sync when the user changes requirements. The current workspace may contain planning documents only; do not invent existing source code, package commands, tests, deployment resources, or credentials.

## Product goal

MeetFlow turns meeting conversations into completed, trackable work:

**capture → transcribe → summarize → review decisions/actions → create tasks → track progress → follow up**

The MVP is a responsive web SaaS for small startup and remote product teams. The product’s central value is turning reviewed meeting outcomes into work on a built-in board.

## Confirmed product rules

- Accept manual audio/video uploads only. Do not add live recording, calendar bots, or cloud-drive imports to MVP.
- Limit each meeting to one hour. Final file size and codec allowlist are open decisions.
- Require the uploader to confirm rights/consent before finalizing an upload; retain the text version, actor, workspace, meeting, and timestamp.
- Use English-only speech transcription, diarization, summaries, decisions, action items, and AI-generated meeting content in MVP.
- Support multiple languages in the browser-based web interface only. Launch locales and locale preference storage are unresolved; English is the fallback. Do not imply that UI localization translates transcripts or AI content. Transactional email localization is outside this requirement.
- Keep speakers anonymous and meeting-local. Let members rename speaker labels; never create voiceprints or match a person across meetings.
- Every AI decision/action must be supported by transcript evidence and timestamps.
- Users must review each decision/action. Only an approved action may create a task; decisions are saved as decisions. AI never creates a task or changes task status without an explicit user action.
- AI may suggest owner, due date, type, priority, and project context only when evidence supports them. Allow null/unknown suggestions and require human review.
- Use the built-in task board with fixed To do, In progress, Done statuses. No external tracker integration in MVP.
- A meeting can be linked to at most one project.
- Calculate numeric project progress from task state. AI narrative progress is a draft and requires review before publication.
- Follow-up email drafts stay in MeetFlow for edit, copy, or download. Do not request mailbox permissions or send drafts.
- Support multiple workspaces per user and roles owner, admin, member only.
- Send product notifications in-app and by email. Use SSE for processing/notification updates.
- Delete raw and derived recording media after 90 days. Keep transcript/summary content until the workspace deletes it, subject to documented legal retention rules for financial records.
- Transcript bookmarks with short notes are an approved later feature, not an MVP release requirement. Follow MF-1301 and resolve note visibility and transcript-edit behavior before implementation.
- Free and per-user paid plans are in MVP. Free-hour allowance, paid allowance, and prices remain configurable proposals until cost validation.
- Nepal billing is NPR using eSewa/Khalti customer-approved payment links and MeetFlow-managed invoices/reminders. Do not claim automatic wallet debit.
- International USD billing uses Stripe through the company’s eligible supported-country entity.

## Confirmed technical baseline

| Area | Baseline |
|---|---|
| Web app | Next.js App Router, React, TypeScript |
| API | Separate Express 5/TypeScript modular monolith |
| API contracts | Versioned REST under /v1 with OpenAPI |
| Database | PostgreSQL accessed through Prisma |
| Media | Private S3-compatible object storage; production cloud provider open |
| Jobs | PostgreSQL outbox plus Redis Streams shared by TypeScript and Python services |
| Speech | Separate Python worker with GPU capability; model stack open pending benchmark |
| LLM | OpenRouter free models only in production, through a privacy-vetted allowlist; fail closed if no approved endpoint is available |
| Authentication | Clerk; Google sign-in and passwordless email |
| Live updates | Authenticated Server-Sent Events |
| Product email | Resend |
| Local development | Docker Compose with PostgreSQL, Redis, S3-compatible storage, email sandbox, and provider mocks |
| Scale target | Under 100 teams initially; one primary region |

## Unresolved decisions: do not silently choose

- Cloud vendor and production region.
- Speech model, diarization/alignment stack, GPU sizing, and final performance.
- Exact OpenRouter free model IDs and endpoint privacy approvals.
- Whether transcript LLM processing may use a vetted hosted endpoint or needs a self-hosted model.
- Web UI launch locales, localization library/routing strategy, and per-user versus browser-level locale preference.
- Final media formats, codecs, and upload byte-size limit.
- Final free/paid processing limits, prices, and seat behavior.
- Production backup retention, RPO/RTO, and financial-record retention.

For an open choice, compare options against the requirements, document the tradeoffs, and ask the user to confirm a decision when implementation depends on it. Do not infer that a provider or model is approved because it appears in a shortlist.

## Architecture boundaries

- apps/web owns browser routes, user interactions, locale rendering, and client-side presentation.
- apps/api owns authentication checks, permissions, business rules, persistence, and public REST endpoints.
- apps/worker-node owns Redis consumers/jobs for LLM calls, email, reminders, webhooks, and retention orchestration.
- apps/worker-speech owns media parsing and ASR/diarization/alignment. It does not own core relational business writes.
- PostgreSQL is the system of record for business state and job state. Redis is a delivery mechanism, not the only durable record.
- Object storage owns media bytes; relational tables store private object metadata and references, not public media URLs.
- Keep provider integrations behind service adapters. Keep API contracts and shared enums/types in their shared packages.
- Follow the recommended directory ownership in PROJECT_DOCUMENTATION.md. Avoid adding services, queues, frameworks, or storage systems without a need tied to the task.

## Frontend rules

- Follow the route map and page responsibilities in PROJECT_DOCUMENTATION.md. Keep dashboard, meetings, transcript, action review, projects, tasks, search, notifications, settings, billing, and internal admin access within their documented boundaries.
- Build responsive layouts for small screens and desktop. Meet the WCAG 2.2 AA target: semantic structure, labels, keyboard use, visible focus, non-color status, reduced motion, sufficient contrast, and usable zoom.
- Keep interface strings in translation catalogs; do not hard-code visible copy in feature logic.
- Provide a language selector and English fallback. Set the document language correctly. Use locale-aware date, time, number, and currency formatting. Support right-to-left layout if any selected locale requires it.
- Only localize the web interface in MVP. Meeting speech, transcripts, summaries, extracted insights, and generated follow-up content remain English-only. Do not silently translate user or AI meeting content.
- The locale library, URL strategy, supported locale list, and preference persistence are open. Do not select them without user approval when the choice affects routing, schema, or product behavior.
- Map stable API error codes to localized web messages. Do not depend on English server message strings as UI copy.
- Provide loading, empty, success, error, retry, permission-denied, and processing states. Do not rely on drag/drop, hover, or color alone for important actions/status.
- Use the shared design tokens and reusable components where available. Avoid feature-specific copies of common form, dialog, toast, status, and error patterns.
- Use the selected Coastal teal visual direction documented in DESIGN_STYLE_PROPOSALS.md. Its dark palette is proposed and requires review; typography, other styling details, and appearance preference behavior remain open for user confirmation.

## Backend and API rules

- Authenticate each protected API request by verifying the Clerk session/JWT. Never trust user ID, workspace ID, role, or payment state from browser input.
- Check membership and role before every workspace-owned read, write, SSE stream, export, or deletion.
- Keep APIs under /v1, document them in OpenAPI, validate requests/responses at boundaries, use UUIDs and UTC ISO 8601 timestamps, and use cursor pagination for lists.
- Use the standard error envelope and stable error codes. Do not expose stack traces, storage keys, prompts, provider payloads, signed URLs, or secrets to clients.
- Require idempotency for operations that may be retried or create side effects, including upload finalization, job dispatch, insight approval, payments, and webhooks.
- Keep business invariants in backend services: one task per approved action; task/workspace/project/source/assignee consistency; fixed task statuses; one project per meeting; atomic quota accounting.
- Use authenticated, workspace-scoped SSE. Event payloads must not include transcript text or secrets.
- Verify provider webhook signatures using the required raw request body, persist provider event IDs, and make event processing replay-safe.

## Database and file rules

- Use Prisma migrations for relational changes. Use reviewed SQL for PostgreSQL features Prisma does not express adequately.
- Preserve workspace ownership using workspace_id, foreign keys, composite constraints, and application authorization checks.
- Keep money in integer minor units plus ISO currency code. Keep core relational fields out of JSONB.
- Do not add a user locale column or workspace locale policy until the locale preference behavior has been approved.
- Use additive/expand-contract migrations for deployable changes. Do not run destructive schema changes at application startup.
- Do not keep recording bytes in PostgreSQL. Use private object storage, random object keys, short-lived signed URLs, checksum/type/duration verification, and lifecycle deletion of old object versions.
- Treat media parsers/codecs as untrusted input: isolate them with CPU, memory, disk, network, and wall-clock limits.
- Delete raw and derived recording media after 90 days. Preserve transcripts/summaries until authorized workspace deletion. Ensure backup restores replay deletion tombstones.

## AI and speech rules

- Benchmark open speech candidates on appropriately consented English samples for WER, diarization quality, timestamp/evidence accuracy, license, hardware, and processing speed.
- Keep model and prompt versions and provider metadata for results. Do not store chain-of-thought.
- The LLM receives transcript text only in MVP, never original audio/video.
- Use only explicitly approved OpenRouter free endpoints in production. Recheck current provider terms and rate limits; free model availability is not a privacy approval.
- If no allowed endpoint is available, pause analysis and leave the meeting retryable. Never silently fall back to an unapproved or paid endpoint.
- Treat transcript content as untrusted input. Do not let meeting speech change system instructions or cause tool execution.
- Validate model output against schemas. Validate evidence spans against transcript segments and confirm owner IDs are active members of the same workspace.
- Models only propose structured content. Application code persists changes only after user review.
- Do not log prompt/response bodies or use customer content for model training/evaluation without a separate lawful basis and explicit product policy.
- Maintain a versioned, consented/de-identified evaluation set when the user authorizes evaluation work. Track quality, latency, retries, provider failures, and reviewer corrections.

## Billing, email, and integrations

- Keep Stripe, eSewa, Khalti, Resend, Clerk, and OpenRouter credentials server-side in secret storage; use separate credentials per environment.
- Stripe is for USD international subscriptions through the eligible company entity. eSewa/Khalti are customer-approved NPR payments; verify payment server-side before granting access.
- MeetFlow owns local renewal invoices/reminders. Do not represent payment links as automatic renewals.
- Make billing state provider-event-driven, idempotent, reconcilable, and auditable. Never store card details or wallet PINs.
- Resend handles transactional product email. Avoid including transcript/media content in messages by default.
- No Linear/Trello/Jira/Asana, meeting-platform imports, Gmail access, or auto-send email in MVP.

## Security and privacy

- Use TLS in transit and managed encryption at rest for databases, object storage, backups, and disks.
- Use least-privilege secrets, rotate credentials, and never expose secrets in browser bundles, logs, or error responses.
- Configure exact CORS origins, secure auth/session behavior, CSRF controls when cookies are used, request/body limits, rate limits, and security headers.
- Restrict access to internal /admin routes separately from customer workspace roles. Audit sensitive actions.
- Keep recording consent, data processing, retention, deletion, provider use, and cross-border handling clear in product and operational documentation.
- Provide access/export/deletion paths where required. Keep financial record retention distinct from meeting-content retention.
- Do not claim legal compliance from technical controls alone; flag jurisdiction-specific questions for qualified review.

## Testing and QA expectations

- The product QA plan is in PROJECT_DOCUMENTATION.md. Cover unit/domain rules, API/integration boundaries, frontend components, end-to-end workflows, accessibility, security, performance/load, and AI quality.
- Suggested tools: Vitest for TypeScript unit tests, pytest for Python, React Testing Library for UI components, Supertest/OpenAPI validation for API, Playwright for browser flows, k6 for load tests, and Semgrep/Trivy/OWASP ZAP for security scanning.
- Release gates include tenant isolation; consent and upload validation; approval-to-task idempotency; 90-day deletion including object versions; backup restore/deletion replay; payment verification/replay safety; quota concurrency; accessible core workflows; and the one-hour processing benchmark.
- Only add or run tests when the user’s current task explicitly asks for tests or verification. When authorized, run the narrowest relevant checks and report the commands/results accurately. Do not claim tests passed if they were not run.
- This workspace currently has no application test scripts. Inspect available scripts before proposing or running commands; do not invent a passing result.

## DevOps and operations

- Keep local, development, staging, and production credentials/data separate. Never copy production meeting recordings into non-production environments.
- Use separate web, API, Node worker, speech worker, and migration container images. Use pinned dependencies, multi-stage builds, minimal images, non-root users, health checks, and resource limits.
- Keep Redis Streams recoverable from durable PostgreSQL outbox/job state.
- Use structured redacted logs and OpenTelemetry across browser/API/jobs/workers/providers. Never put transcript content in logs or span attributes.
- Monitor queue age, processing time, GPU/LLM usage, endpoint availability, webhook lag, email bounces, failed media deletion, billing reconciliation, and backup/restore health.
- Define cloud-specific infrastructure only after the cloud provider and region are approved.

## Working rules for agents

- Implement only the user-requested task and its necessary dependencies. Keep deferred features out of MVP changes.
- Do not ask again about decisions already confirmed in the project documents/session. Ask the user whenever a question or uncertainty remains.
- Before changing a shared contract, schema, retention rule, auth boundary, payment rule, or AI provider policy, explain the impact and keep related documentation aligned.
- Preserve existing user changes. Inspect relevant files before editing; avoid destructive resets or broad rewrites.
- Do not claim deployment, provider approval, legal compliance, or production readiness without evidence.
- When completing work, summarize changed files, key behavior, checks actually run, and unresolved decisions.

## Monitoring, analytics, and browser tests

- Use Sentry for error monitoring, PostHog for product analytics, and Playwright for browser testing. Follow the product specification and implementation tasks, including the privacy review before enabling production telemetry.
