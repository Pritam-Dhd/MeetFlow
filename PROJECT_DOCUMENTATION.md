# MeetFlow — AI-Powered Meeting-to-Workflow Assistant

**Technical product and engineering specification**  
**Status:** Draft for implementation planning  
**Scope:** Greenfield, responsive web SaaS for small startup and remote product teams  
**Last reviewed:** 18 December 2026

---

## Document status and confirmed decisions

This document captures the requirements and technical choices confirmed during discovery. It is an implementation plan, not application code.

| Area | Confirmed baseline |
|---|---|
| First users | Small startup and remote product teams |
| Product platform | Responsive web app only |
| Meeting intake | Manual audio/video upload; one hour maximum per meeting |
| Web UI and meeting languages | Multilingual web interface; launch locales and locale-preference storage are open; English fallback. Transcription, diarization, summaries, insights, and generated meeting content are English-only for MVP |
| Review policy | Decisions and action items require user review before task creation |
| Task suggestions | AI may suggest owners and due dates; reviewer confirms them |
| Evidence | Every extracted item links to source transcript text and a timestamp |
| Work tracking | Built-in task board; fixed To do, In progress, Done statuses |
| Projects | A meeting can be linked to zero or one project |
| Meeting search | Keyword search over titles, transcripts, and summaries |
| Notifications | Email and in-app; no Slack or push at MVP |
| Follow-up emails | Editable in-app drafts for copy/download; no mailbox connection or auto-send |
| Progress | Numeric progress derived from task status; narrative progress update is a draft for review |
| Workspace model | Users may belong to multiple workspaces; roles are owner, admin, member |
| Retention | Raw recordings auto-delete after 90 days; transcripts and summaries remain until workspace deletion |
| Consent | Upload flow requires confirmation that the uploader has rights/consent to process the recording |
| Scale and performance | Initial target under 100 teams; goal is under 10 minutes to process a one-hour recording on the chosen GPU |
| Commercial model | Free tier and per-user paid plans in the proposed USD 15–30/user/month range |
| Local billing | Nepal customers pay in NPR through eSewa/Khalti; each renewal is customer-approved using an invoice/payment link and reminders |
| International billing | USD plans through Stripe using the company’s entity in a Stripe-supported country |
| Frontend/backend | Next.js web app, separate Express REST API, separate Python speech worker |
| API | Versioned REST documented with OpenAPI |
| Data | PostgreSQL with Prisma; S3-compatible object storage |
| Background work | Redis Streams shared across TypeScript and Python services |
| Authentication | Clerk; Google OAuth plus passwordless email code/link |
| Realtime | SSE for processing and notification updates |
| Product email | Resend |
| LLM | OpenRouter free models only in production; use only individually vetted endpoints and pause if no endpoint meets the data policy |
| Cloud/model decisions | Cloud vendor, exact speech model, and exact LLM model remain open; compare and benchmark before locking them |

The proposed free-tier processing-hour cap is estimated in Section 2. The cap is a launch hypothesis; it needs validation against an actual GPU benchmark, media sizes, traffic and provider rates.

## 1. Product requirements (PRD)

### 1.1 Product vision

**Turn meeting conversations into completed, trackable work.**

MeetFlow captures a team’s meeting, creates a readable and searchable record, identifies decisions and action items, and moves reviewed items into a task workflow. The product should help a team answer:

- What did we decide?
- What needs to happen next?
- Who owns each action, and when is it due?
- Where is the evidence in the conversation?
- Is the project moving forward?

MeetFlow is not only a meeting-summary generator. The key product loop is **capture → understand → review → assign → track → follow up**.

### 1.2 Goals and measurable objectives

| Goal | Initial success measure |
|---|---|
| Reduce manual meeting administration | Median time from upload to reviewed task list is materially lower than the team’s current manual process |
| Make AI output trustworthy | Every proposed decision/task has a source timestamp; users can edit, approve, or reject it |
| Make tasks actionable | Approved tasks have a title, status, project where relevant, and an owner or an explicit unassigned state |
| Keep project status current | Project progress is recalculated from task statuses; narrative updates remain reviewable drafts |
| Make past decisions findable | Keyword search returns meetings, transcript passages, and summaries within the active workspace |
| Meet processing goal | Benchmark target: one-hour meeting completes in under 10 minutes on the selected GPU configuration |
| Protect customer content | Workspace isolation, consent confirmation, 90-day recording deletion, and no prompt/content logging |
| Validate commercial value | Free-tier activation, meeting hours processed, paid conversion, and seat expansion can be measured |
| Support international teams | Users can operate the web interface in each selected launch locale; meeting transcription and AI content remain English-only in MVP |

### 1.3 Non-goals for the MVP

- Live meeting capture or calendar bot attendance.
- Direct Zoom, Google Meet, Drive, or Dropbox imports.
- External task syncing to Linear, Trello, Jira, or Asana.
- Automatic voice-to-person identity matching.
- Automatic task creation without review.
- Automatic sending of AI follow-up emails.
- Multilingual transcription.
- Semantic/natural-language meeting search.
- Native mobile applications.
- Custom workspace task statuses.
- Guest/client roles.
- Enterprise SSO or per-customer data residency.
- Automatic recurring debits from eSewa or Khalti wallets.

### 1.4 Target personas

| Persona | Needs | MeetFlow value |
|---|---|---|
| Startup founder / team lead | Keep decisions and owners clear across a small, fast-moving team | Reviews meeting outcomes and sees unowned or overdue work |
| Remote product manager | Preserve context across async work and recurring meetings | Searches transcripts, approves action items, and links meetings to projects |
| Team member | Know what they own and why it was assigned | Sees tasks with source evidence, due dates, and a clear status |
| Workspace owner/admin | Manage members, billing, retention, and team settings | Controls workspace membership, plan usage, and privacy settings |

### 1.5 Problems and proposed solutions

| Problem | Product response |
|---|---|
| Decisions disappear into recordings or chat threads | Summary and decision records linked to transcript evidence |
| Action items are forgotten or vague | Structured action item suggestions with owner/date proposals and approval |
| Meeting notes lack accountability | Approve action items directly into the built-in task board |
| Teams cannot find previous context | Workspace-scoped keyword search across meetings and transcripts |
| Progress reporting is manual | Derive numeric progress from task state and draft narrative updates |
| Follow-up emails are slow to write | Generate an editable draft from the approved summary and actions |

### 1.6 MVP feature list

**Meeting intake and processing**

- Upload supported audio/video files, with an initial one-hour duration limit.
- Required consent/rights confirmation before upload.
- Private, direct-to-object-storage upload using short-lived upload authorization.
- Processing status: uploaded, queued, transcribing, analyzing, review required, complete, failed.
- English transcription with timestamps and diarized speaker labels.
- User can rename speakers; do not store voiceprints for identity matching.
- Retry failed processing with idempotent jobs.

**Meeting understanding**

- Summary, key points, decisions, and action items.
- Evidence quote and start/end timestamp for every decision/action item.
- Confidence and model/prompt version stored for quality analysis.
- AI-proposed owner and due date where supported by the meeting; no silent assignment.
- User can edit, approve, or reject each proposed item.
- Approved action items become tasks in a single database transaction.

**Projects and tasks**

- Built-in projects and task board.
- Task statuses: To do, In progress, Done.
- Optional project association on a meeting.
- Tasks can be assigned to a workspace member, have due dates, and include a source meeting.
- Numeric project progress derived deterministically from task states.
- AI narrative progress update is a draft requiring owner review.

**Web interface localization**

- Localize public and signed-in browser pages into multiple supported UI locales; the launch locale list remains to be selected.
- English is the fallback. Add a language selector and locale-aware date, time, number, and currency formatting.
- Keep interface copy in translation catalogs, including validation, errors, empty states, and accessibility labels.

**History and follow-up**

- Keyword search across meeting titles, transcript text, and summaries.
- Meeting detail includes summary, transcript, decisions, tasks, and evidence links.
- Generate and edit follow-up email drafts in MeetFlow; copy/download only.
- In-app and email notifications for processing, assignments, due dates, and renewal reminders.

**Language boundary:** MVP localization covers the web interface only. Uploaded meeting speech, transcripts, summaries, decisions, action items, and generated follow-up content remain English-only. Do not imply that localized UI translates meeting content. Transactional email localization is outside this web-only requirement.

**Workspace, privacy, billing**

- Multiple workspaces per user.
- Owner/admin/member roles and invitations.
- Workspace usage metering by meeting-processing hours.
- Free and paid per-user subscription plans.
- Stripe for international USD subscriptions through the supported-country entity.
- eSewa/Khalti local NPR payment links; customer approves each renewal.
- Raw audio/video deletion after 90 days; transcript and summary retained until workspace deletion.

### 1.7 User flows

#### Upload-to-work flow

~~~mermaid
flowchart TD
    A[Choose workspace and optional project] --> B[Select audio/video file]
    B --> C[Confirm upload rights and recording consent]
    C --> D[API creates meeting and short-lived upload URL]
    D --> E[Browser uploads directly to private object storage]
    E --> F[API verifies upload and queues processing]
    F --> G[Speech worker extracts transcript and speaker turns]
    G --> H[AI pipeline creates summary, decisions, and action suggestions]
    H --> I[User reviews source-linked items]
    I -->|Approve action item| J[Create task in built-in board]
    I -->|Edit or reject| K[Save reviewer decision]
    J --> L[Update project progress and notify assignee]
    H --> M[Create editable follow-up email draft]
~~~

#### Core use cases

1. **Upload a meeting:** a member selects a project optionally, confirms rights/consent, uploads a supported file, and receives a processing status.
2. **Review findings:** the member reads the summary, jumps from an action item to its transcript timestamp, edits the owner/date, then approves or rejects it.
3. **Track project work:** an approved action becomes a task. A member changes its status; project metrics update from the task board.
4. **Find previous context:** a user searches a keyword and opens the matching meeting or transcript passage.
5. **Prepare follow-up:** a user generates a draft, edits recipients/subject/body, and copies/downloads it.
6. **Manage a team:** an owner/admin invites members, changes allowed roles, and reviews usage/billing.
7. **Renew locally:** the system issues a monthly NPR invoice/payment link, sends reminders, verifies the gateway result server-side, and updates access.

### 1.8 Roadmap split

**MVP:** all features in Section 1.6.

**Next releases:** external task integrations, Drive/Zoom/Meet import, semantic search, custom statuses, additional speech-language models, native mobile, guest/client access, automatic mailbox draft creation, and enterprise regional residency.

**Approved later feature — transcript bookmarks:** A workspace member can bookmark a transcript timestamp with a short note and return to that moment later. Bookmarks remain associated with their workspace and meeting, respect transcript access, and are included in applicable export/deletion behavior. Confirm whether notes are private to their creator or visible to other authorized workspace members, and how bookmarks behave after transcript edits, before implementation. See [MF-1301](./IMPLEMENTATION_TASKS.md#mf-1301--transcript-bookmarks--p2). This is not an MVP release requirement.

## 2. Recommended technology stack

### 2.1 Stack summary

| Layer | Baseline / recommendation | Why | Alternatives / open point |
|---|---|---|---|
| Web UI | Next.js App Router, React, TypeScript | Team knows TypeScript; route/layout organization suits a dashboard and detail pages. The App Router uses server/client components and file-system routing. [Next.js App Router](https://nextjs.org/docs/app) | Vite + React if the app becomes a pure SPA; not needed for the greenfield baseline |
| Web localization | Next.js-compatible i18n approach using translation catalogs and locale-aware formatting | Supports a multilingual interface while keeping UI strings out of feature logic | Select library, route strategy, launch locales, and preference storage after these requirements are confirmed |
| UI system | Tailwind CSS + accessible headless primitives; use a source component kit such as shadcn/ui | Fast to build consistent dashboard components while keeping the markup/component source editable | MUI/Chakra if a larger prebuilt component catalog is preferred |
| API | Separate Express 5 + TypeScript service | Lightweight REST server, familiar to the team, separate scaling/deploy boundary; Express 5 supports TypeScript examples. [Express 5 API](https://expressjs.com/en/api/) | NestJS adds module/DI conventions if the API grows or the team prefers stronger framework structure |
| API contract | REST, versioned under /v1, OpenAPI 3.x | Entity-oriented CRUD, webhook callbacks, generated clients, and straightforward debugging | GraphQL is not warranted for current query patterns |
| Core database | PostgreSQL, managed service at deployment | Relational consistency for multi-workspace permissions, tasks, billing, and meeting lineage | MongoDB is less suited to cross-entity transactions and workspace constraints |
| TypeScript DB layer | Prisma at the latest stable major when implementation starts | Schema-driven, typed queries and migrations; pin a stable release and review migration SQL. [Prisma ORM](https://www.prisma.io/docs/orm) | Drizzle for a more SQL-like query style |
| Media storage | Private S3-compatible object storage | Large media belongs outside relational rows; supports short-lived signed upload/download URLs and lifecycle deletion | AWS S3, GCS, Azure Blob, or a compatible provider; vendor intentionally open |
| Queue | Redis Streams with consumer groups | Shared, simple broker for Node and Python consumers; supports pending-message recovery and retries | RabbitMQ if routing/durability needs grow; cloud queue after provider selection |
| Speech worker | Python container with GPU capability; exact open model TBD | Most open speech/diarization pipelines are Python-oriented; isolates GPU libraries from the API | Benchmark candidates and license terms before selection |
| LLM gateway | OpenRouter, free-model-only production policy | One API surface for evaluated model candidates; structured output and provider routing controls exist. [OpenRouter structured output](https://openrouter.ai/docs/guides/features/structured-outputs) | Exact model IDs remain an implementation benchmark decision |
| Authentication | Clerk | Managed Google sign-in and passwordless email; organization/workspace-style access patterns are supported. [Google sign-in](https://clerk.com/docs/guides/configure/auth-strategies/social-connections/google), [organizations](https://clerk.com/docs/guides/organizations/overview) | Auth0 or Better Auth if customer ownership/cost/operations priorities change |
| Realtime | Server-Sent Events (SSE) | One-way job progress and notification events; avoids WebSocket complexity | Polling fallback; WebSockets only if live collaboration is added |
| Transactional email | Resend | Node SDK, email event webhooks, idempotency, and templates fit invitations/reminders. [Resend Email API](https://resend.com/features/email-api) | Postmark for a transactional-email-focused alternative |
| Local payment gateways | eSewa + Khalti integration adapter | Nepal customers pay in NPR; the app owns invoices and renewal reminders | Verify final merchant contract/API versions before launch |
| International payments | Stripe adapter through supported-country business entity | Recurring per-seat subscriptions for international customers; Stripe account availability depends on business location. [Stripe availability](https://stripe.com/global) | Keep provider-specific logic behind an interface |
| Monitoring | OpenTelemetry instrumentation, structured logs, error monitoring, provider metrics | Keeps traces across API, queues, and workers; use Sentry for error tracking | Grafana/Prometheus for self-managed metrics |
| CI/CD | GitHub Actions, Docker images, staged deployment | Common fit for greenfield TypeScript/Python repositories | Provider pipeline after cloud choice |
| Hosting | Dockerized, one primary region; managed Postgres, object store, Redis, autoscaled GPU worker | Fits upload processing and the user’s regional-residency choice | AWS/GCP/Azure or a GPU inference host are compared in Section 12; no provider selected |

### 2.2 Why use a separate API and workers

Do not run transcription inside an HTTP request. Upload and AI jobs can take minutes, exceed web request limits, and need retries. Keep the Express API responsive; enqueue work and expose status through the database plus SSE. Keep the speech worker independent because it needs GPU/runtime libraries and scales differently.

The Next.js server should remain its normal web server. If Express is selected, run it as a separate API service instead of combining both inside a custom Next.js server; Next.js documents custom servers as an exceptional option and notes that they can remove built-in optimizations. [Next.js custom server guidance](https://nextjs.org/docs/app/guides/custom-server)

### 2.3 Free-plan processing-hour proposal

The user requested an hour cap proposal after a cost estimate. Use **3 processing hours per workspace per month** as the initial free-tier hypothesis, with a maximum one-hour file. Revisit it after benchmarking real files and selecting a hosting vendor.

Illustrative variable-cost model:

| Assumption | Estimate |
|---|---:|
| GPU worker reference | A 24 GB L4-class serverless GPU is listed at USD 0.75/hour by Runpod; rates vary and are not a selected vendor. [Runpod pricing](https://www.runpod.io/pricing) |
| Processing goal | Up to 10 GPU minutes per media hour |
| GPU processing per media hour | 10/60 × USD 0.75 = **USD 0.125** |
| 3-hour free workspace GPU use | **USD 0.375/month** |
| Media size assumption | 1 GB per hour, stored for 90 days |
| Raw storage at steady state | 3 hours/month × 3 months × 1 GB = 9 GB |
| Storage reference | S3 Standard is about USD 0.023/GB-month in a common US region; actual region/provider, requests, and transfer change this. [AWS S3 pricing](https://aws.amazon.com/s3/pricing/), [AWS S3 cost example](https://docs.aws.amazon.com/solutions/latest/live-streaming-on-aws-with-amazon-s3/cost-example-1.html) |
| 9 GB raw media storage | About **USD 0.21/month** |
| Estimated variable floor | About **USD 0.58/workspace/month**, before base database/Redis/API, egress, retries, GPU cold starts, email, backups, and support |

At 100 workspaces consuming the full free quota, the simple GPU+raw-storage floor is about USD 58/month under those assumptions. This is not a complete cloud bill. Video bitrate can multiply storage cost; actual GPU time must be benchmarked. The one-hour-under-ten-minute goal is a product target, not yet a measured result.

A paid plan may start with a proposed allowance of **10 processing hours per paid seat per month**, then meter excess usage or require an upgrade. At the same reference assumptions, that is roughly USD 1.25 GPU processing plus USD 0.69 raw-storage steady state per seat per month before shared infrastructure. Treat **USD 19/user/month** as a price hypothesis within the provided USD 15–30 band, not a final price. Plan limits and price need validation with real workload and payment fees.

OpenRouter’s free model endpoints are rate-limited; current documentation lists 50 requests/day on a free account, with a higher limit after an account credit purchase. Availability and provider policies can change. Do not promise unlimited free processing. [OpenRouter free models and limits](https://openrouter.ai/collections/free-models)

## 3. System architecture

### 3.1 High-level architecture

~~~mermaid
flowchart LR
    U[User browser] -->|HTTPS| WEB[Next.js web app]
    WEB -->|Clerk session token| API[Express REST API]
    API --> AUTH[Clerk identity]
    API --> PG[(PostgreSQL)]
    API -->|presigned URL| OBJ[(Private S3-compatible media storage)]
    U -->|direct upload| OBJ
    API --> OUTBOX[DB outbox publisher]
    OUTBOX --> REDIS[(Redis Streams)]
    REDIS --> PY[Python GPU speech worker]
    PY -->|read media| OBJ
    PY -->|transcript result event| REDIS
    REDIS --> NODE[TypeScript analysis and notification workers]
    NODE -->|OpenRouter free vetted model| OR[OpenRouter]
    NODE --> PG
    NODE --> RESEND[Resend email]
    API -->|SSE status| U
    API --> STRIPE[Stripe webhook/API]
    API --> ESEWA[eSewa]
    API --> KHALTI[Khalti]
    STRIPE -->|signed webhook| API
    ESEWA -->|payment callback/verification| API
    KHALTI -->|payment callback/lookup| API
~~~

### 3.2 Processing pipeline

1. **Create upload intent:** API authenticates the user, checks workspace membership and hour quota, records consent, creates meeting and media asset rows, and returns a short-lived object-storage URL.
2. **Upload:** browser transfers media directly to private object storage; the API does not proxy multi-gigabyte bodies.
3. **Finalize:** browser tells the API upload completed. API checks object size/checksum/metadata, validates duration via isolated media inspection, marks the meeting queued, and writes an outbox event.
4. **Dispatch:** publisher reads outbox events and writes a processing job to Redis Streams. The message contains IDs and object keys, not long-lived signed URLs or full transcript text.
5. **Speech processing:** Python worker downloads the media via a short-lived signed URL or scoped service identity, runs format validation, audio extraction, ASR, alignment/diarization, and emits a result event.
6. **Persist transcript:** a TypeScript worker validates the result, writes transcript, segments, speakers, and usage records to PostgreSQL, then enqueues meeting analysis.
7. **LLM analysis:** analysis worker sends minimum required transcript text to an approved free endpoint through OpenRouter. It validates strict structured output against a versioned schema; if no approved endpoint can serve it, processing pauses and the user sees a retryable privacy/availability error.
8. **Review:** API exposes summary and proposals. User edits/approves/rejects findings; an approved action item becomes a task in one transaction.
9. **Notify:** notification row is written, email event is queued if enabled, and SSE clients receive status updates.
10. **Expire media:** scheduled retention job deletes original and derived raw audio/video objects after 90 days, records deletion, and removes media object references. Transcript data remains until workspace deletion.

### 3.3 Background job design

Use Redis Streams consumer groups for job types such as speech processing, LLM analysis, email sends, billing reminders, media deletion, and webhook processing.

- The database is the source of truth for job state; Redis is transport.
- Write a database outbox row in the same transaction that changes meeting state. A publisher retries outbox rows until accepted by Redis.
- Use idempotency keys for each meeting + stage + version.
- Acknowledge a stream message only after the durable result is committed.
- Track attempts and move poison messages to a dead-letter stream after a bounded retry policy.
- Retry transient errors with exponential backoff and jitter. Do not retry invalid media or privacy-policy denials without user action.
- Workers lease/claim pending messages after a crash and detect duplicate results.
- Store percent progress and stage in PostgreSQL; publish an SSE event after state changes.

### 3.4 Integration architecture

MVP integrations are limited to:

- Clerk for sign-in identity.
- OpenRouter for eligible free LLM inference.
- eSewa/Khalti for Nepal payment collection.
- Stripe for international recurring billing.
- Resend for product email.
- S3-compatible storage for media.

Do not build Linear/Trello/Jira/Asana connectors in MVP. Later, implement a provider adapter and mapping table for external project/task IDs, OAuth grants, retries, and sync cursors. Keep MeetFlow task IDs authoritative until a team explicitly connects a provider.

## 4. Frontend documentation

### 4.1 Routes and pages

| Route | Purpose | MVP |
|---|---|---|
| / | Product landing page | Yes |
| /pricing | Free and paid plans with processing-hour limits | Yes |
| /privacy, /terms | Privacy and service terms | Yes |
| /sign-in, /sign-up | Clerk passwordless email and Google sign-in | Yes |
| /app/[workspaceSlug]/dashboard | Recent meetings, tasks, processing status, project snapshots | Yes |
| /app/[workspaceSlug]/meetings | Searchable meeting history and filters | Yes |
| /app/[workspaceSlug]/meetings/new | Upload, project selection, consent confirmation | Yes |
| /app/[workspaceSlug]/meetings/[meetingId] | Meeting detail shell | Yes |
| /app/[workspaceSlug]/meetings/[meetingId]/overview | Summary and key points | Yes |
| /app/[workspaceSlug]/meetings/[meetingId]/transcript | Speaker-labeled transcript with timestamps | Yes |
| /app/[workspaceSlug]/meetings/[meetingId]/actions | Decision/action review queue with evidence | Yes |
| /app/[workspaceSlug]/meetings/[meetingId]/email-draft | Generate/edit/copy follow-up draft | Yes |
| /app/[workspaceSlug]/projects | Project list and progress | Yes |
| /app/[workspaceSlug]/projects/[projectId] | Project detail, tasks, related meetings, progress | Yes |
| /app/[workspaceSlug]/tasks | Workspace task list | Yes |
| /app/[workspaceSlug]/tasks/board | Fixed-status board | Yes |
| /app/[workspaceSlug]/search | Keyword search results | Yes |
| /app/[workspaceSlug]/notifications | In-app notification center | Yes |
| /app/[workspaceSlug]/settings/workspace | Workspace name, timezone, retention policy display | Yes |
| /app/[workspaceSlug]/settings/members | Members, invitations, roles | Yes |
| /app/[workspaceSlug]/settings/billing | Plan, usage, invoices, payment management | Yes |
| /app/[workspaceSlug]/settings/privacy | AI and retention notices | Yes |
| /admin/* | Internal service-health/support console | Internal, limited MVP |

Workspace administration is scoped to owner/admin. Platform administration is internal-only and must be protected separately from customer roles.

All public and signed-in web routes must render in the selected supported UI locale. The route-prefix strategy, exact localization library, supported launch locales, and whether the preference is stored per user or in the browser remain implementation decisions. English is the fallback; locale selection affects interface copy and formatting only, not meeting content or AI language.

### 4.2 Key interfaces

**Dashboard**

- Processing queue with stage and retry affordance.
- Recent meetings and project/task activity.
- Overdue and unassigned actions.
- Usage meter for current monthly processing hours.
- Empty state that guides the user to upload the first meeting.

**Upload**

- File picker and drag/drop zone.
- Supported format list, duration cap, and proposed file-size cap (initially 2 GB; validate during implementation).
- Project selector is optional.
- Required consent/rights checkbox with versioned text and timestamp.
- Upload progress, cancel, failure recovery, and a clear processing estimate.
- Do not claim a fixed SLA; show status and an estimated range after benchmark.

**Meeting detail**

- Tabs for Summary, Transcript, Actions, and Email Draft.
- Transcript can jump to timestamp; speaker labels can be renamed.
- Decision/action cards show evidence quote, time link, confidence indicator, suggested owner/date, and review state.
- Approve action creates a task; approve decision stores it as a decision record.
- Rejection reason is optional and used for quality analysis, not model training without separate consent.

**Task board**

- Fixed columns: To do, In progress, Done.
- Task detail includes title, description, assignee, due date, project, source meeting, evidence link, and activity history.
- Keyboard-accessible status updates; do not rely on drag/drop alone.

**Project page**

- Deterministic completion metric from task state.
- Narrative progress is marked “AI draft” and must be reviewed before publishing.
- Related meetings and recently approved action items.

### 4.3 Reusable components and design system

**Visual direction:** Coastal teal is selected for the interface. The light palette and proposed dark palette are documented in [DESIGN_STYLE_PROPOSALS.md](DESIGN_STYLE_PROPOSALS.md). Typography, other styling details, and appearance preference behavior remain open for confirmation.

- Workspace shell, navigation, workspace switcher, role-aware settings navigation.
- Locale provider, language selector, translation catalogs, and locale-aware date/time/number/currency formatters.
- Upload dropzone, consent callout, progress/status indicator.
- Transcript timeline, speaker chip, timestamp link, evidence quote.
- Summary/key point card, decision card, action approval card.
- Task row, task detail panel, Kanban column, project progress meter.
- Search input/results, notification badge/center.
- Billing plan card, usage meter, invoice/payment state.
- Loading skeleton, empty state, error boundary, retry panel, confirmation dialog.
- Toasts and accessible inline validation.

Recommended implementation: shared tokens for color, typography, spacing, focus rings, and status semantics; use semantic HTML and accessible primitives. Aim for WCAG 2.2 AA as the product target; W3C recommends adopting the latest WCAG version for updated accessibility policy. [WCAG 2.2](https://www.w3.org/TR/wcag/)

### 4.4 Responsive and accessibility requirements

- Desktop-first layout for transcript review and board work; responsive down to small screens.
- No hover-only controls; preserve keyboard focus visibility.
- Provide keyboard operation for transcript navigation, filters, review, and task status.
- Captions are not applicable to the uploaded media player unless media preview is provided; transcript is the accessible text alternative.
- Use headings/landmarks, labels, error summaries, sufficient contrast, and non-color status labels.
- Set the correct document language for the selected locale; support right-to-left layout if any selected launch locale requires it.
- Keep UI copy in translation catalogs, including form labels, validation/errors, empty states, notifications shown in the web app, and accessibility labels.
- Respect reduced motion; avoid auto-playing media.
- Test at browser zoom and mobile breakpoints; automated accessibility scans do not replace manual screen-reader testing.
- Target WCAG 2.2 AA. [W3C WCAG 2.2](https://www.w3.org/TR/wcag/)

## 5. Backend documentation

### 5.1 Service modules

The Express API is a modular monolith: one deployable API with explicit domain modules and shared security/observability middleware.

| Module | Responsibilities |
|---|---|
| Auth and request context | Verify Clerk token; attach user ID; reject inactive user |
| Workspace access | Membership lookup, role authorization, invitations, workspace switching |
| Uploads and meetings | Upload intents, consent record, media metadata, meeting CRUD |
| Processing orchestration | Quota check, outbox, job status, retry/cancel |
| Transcripts | Transcript versions, segments, speakers, edits |
| AI analysis | Provider allowlist, prompt versions, schema validation, summaries, insight state |
| Projects and tasks | Project CRUD, fixed statuses, assignments, task history |
| Progress | Numeric calculation, narrative draft generation, publish workflow |
| Search | Workspace-scoped full-text query and highlighting |
| Notifications and email | In-app events, Resend dispatch, template versions, delivery status |
| Billing | Plan catalog, usage, invoices, Stripe/eSewa/Khalti adapter |
| Webhooks | Signature verification, event idempotency, replay protection |
| Privacy and retention | Workspace export/deletion, raw media expiry, transcript deletion |
| Audit and administration | Security-relevant audit logs, support-only operational views |

### 5.2 Authentication and authorization

- Clerk handles identity and sessions; Google OAuth and passwordless email code/link are enabled.
- Express validates the Clerk session/JWT on every protected request.
- PostgreSQL application tables are authoritative for workspace membership and product permissions.
- Never trust a workspace ID, role, user ID, or payment state supplied by the browser.
- Every tenant-owned query includes workspace ID and checks membership before reading/writing.
- Roles:
  - **Owner:** workspace settings, deletion, billing, members, all workspace data.
  - **Admin:** members and workspace operations; billing permission may be owner-only if desired.
  - **Member:** meetings, reviews, projects, and tasks according to team policy.
- Apply least-privilege scopes to OAuth. Google sign-in does not grant Gmail access; MVP does not request mailbox scopes.
- API response and SSE streams must be scoped to the authenticated user’s authorized workspace.

### 5.3 Business logic and invariants

- An action item cannot create two tasks; unique idempotency on approved insight.
- A task’s workspace must match its project, source meeting, assignee membership, and source insight.
- A meeting can reference at most one project.
- Project numeric progress is deterministic: done / non-archived tasks; define behavior when no tasks exist as “not started,” not 0%/100%.
- Only an approved action insight creates a task.
- Task status changes write activity events and recompute project aggregates.
- Workspace usage is recorded once per processed media duration, with retries idempotent.
- Free-tier and paid limits are checked before processing and before expensive work is enqueued.
- Every webhook handler verifies provider signature or server-side transaction lookup before granting subscription access.

### 5.4 Error handling

Use a standard error envelope:

~~~json
{
  "error": {
    "code": "MEETING_PROCESSING_UNAVAILABLE",
    "message": "Processing is temporarily unavailable. Your upload is safe and can be retried.",
    "request_id": "req_01...",
    "details": {}
  }
}
~~~

- 400: invalid request/unsupported media metadata.
- 401: missing/invalid session.
- 403: user lacks workspace permission.
- 404: resource does not exist in the caller’s workspace.
- 409: duplicate transition, invalid state, or idempotency conflict.
- 413: size/duration exceeded.
- 422: valid JSON but invalid business data.
- 429: usage cap, rate limit, or provider throttling.
- 5xx: transient API/provider failures; expose safe error and request ID.
- Do not return stack traces, storage keys, provider secrets, prompts, or raw webhook payloads to the browser.
- Log structured error codes and request IDs without transcript/media content.
- Return stable error codes; the web client maps these codes to the selected UI locale rather than relying on server-generated English message text.

## 6. Database design

### 6.1 Conventions

- PostgreSQL is the core system of record.
- Use UUID primary keys, UTC timestamptz fields, snake_case columns, and explicit foreign keys.
- Tenant-owned rows include workspace_id. Enforce workspace consistency with composite unique/FK constraints where practical, and still check access in application code.
- Monetary values are integer minor units plus ISO 4217 currency code; never store floating-point currency.
- JSONB is reserved for external payload metadata and versioned AI metrics, not core relational fields.
- Use Prisma migrations, with reviewed SQL for partial indexes, GIN indexes, triggers, or Postgres features not represented by Prisma.
- The supported UI locales and locale-preference storage behavior are not selected yet. If preference is stored server-side, add a locale field to the user profile only after that decision; do not infer a workspace locale or persist a preference prematurely.
- Clerk owns credentials/session data. Store only a local user profile and Clerk user ID.
- Object storage owns media bytes; database stores object metadata and keys, never public URLs.

### 6.2 Tables, columns, keys, and indexes

Types below are PostgreSQL types. Enum values are shown in braces.

#### Identity and workspace

**users**

- id uuid PK
- clerk_user_id text NOT NULL UNIQUE
- email text NOT NULL
- display_name text NOT NULL
- avatar_url text NULL
- status text NOT NULL {active, suspended, deleted}
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- Index: unique lower(email); unique clerk_user_id

**workspaces**

- id uuid PK
- name text NOT NULL
- slug text NOT NULL UNIQUE
- owner_user_id uuid FK users.id NOT NULL
- timezone text NOT NULL
- default_currency char(3) NOT NULL
- plan_id uuid FK plans.id NULL
- status text NOT NULL {active, suspended, deleting, deleted}
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- deleted_at timestamptz NULL
- Index: owner_user_id, status

**workspace_members**

- workspace_id uuid FK workspaces.id NOT NULL
- user_id uuid FK users.id NOT NULL
- role text NOT NULL {owner, admin, member}
- status text NOT NULL {active, invited, suspended}
- joined_at timestamptz NULL
- invited_by_user_id uuid FK users.id NULL
- created_at timestamptz NOT NULL
- PK: (workspace_id, user_id)
- Index: (user_id, status), (workspace_id, role)

**workspace_invitations**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- email text NOT NULL
- role text NOT NULL {admin, member}
- token_hash text NOT NULL UNIQUE
- created_by_user_id uuid FK users.id NOT NULL
- expires_at timestamptz NOT NULL
- accepted_at timestamptz NULL
- revoked_at timestamptz NULL
- created_at timestamptz NOT NULL
- Index: (workspace_id, lower(email)); (expires_at) for cleanup

#### Projects and meetings

**projects**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- name text NOT NULL
- description text NULL
- status text NOT NULL {active, archived}
- created_by_user_id uuid FK users.id NOT NULL
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- archived_at timestamptz NULL
- UNIQUE: (workspace_id, id)
- Index: (workspace_id, status, updated_at DESC)

**meetings**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- project_id uuid NULL
- title text NOT NULL
- source_type text NOT NULL {upload}
- status text NOT NULL {uploaded, queued, processing, review, completed, failed, deleting, deleted}
- language char(5) NOT NULL DEFAULT 'en'
- duration_seconds integer NULL
- media_bytes bigint NULL
- consent_confirmed boolean NOT NULL
- consent_text_version text NOT NULL
- consent_confirmed_by_user_id uuid FK users.id NOT NULL
- consent_confirmed_at timestamptz NOT NULL
- created_by_user_id uuid FK users.id NOT NULL
- recording_expires_at timestamptz NULL
- completed_at timestamptz NULL
- failure_code text NULL
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- deleted_at timestamptz NULL
- FK: (workspace_id, project_id) → projects(workspace_id, id)
- Index: (workspace_id, created_at DESC), (workspace_id, project_id, created_at DESC), (workspace_id, status), (recording_expires_at)

**recording_assets**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- meeting_id uuid FK meetings.id NOT NULL
- asset_type text NOT NULL {original, extracted_audio, normalized_audio}
- object_key text NOT NULL UNIQUE
- mime_type text NOT NULL
- byte_size bigint NOT NULL
- sha256 text NULL
- duration_seconds integer NULL
- expires_at timestamptz NOT NULL
- deleted_at timestamptz NULL
- created_at timestamptz NOT NULL
- Index: (workspace_id, meeting_id), (expires_at, deleted_at)

**processing_runs**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- meeting_id uuid FK meetings.id NOT NULL
- stage text NOT NULL {validate, transcribe, diarize, analyze, notify}
- status text NOT NULL {queued, running, succeeded, retrying, failed, cancelled}
- queue_message_id text NULL
- idempotency_key text NOT NULL UNIQUE
- attempt_count integer NOT NULL DEFAULT 0
- progress_percent smallint NOT NULL DEFAULT 0
- model_id text NULL
- error_code text NULL
- started_at timestamptz NULL
- finished_at timestamptz NULL
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- Index: (workspace_id, meeting_id, created_at DESC), (status, created_at)

**speakers**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- meeting_id uuid FK meetings.id NOT NULL
- label text NOT NULL
- display_name text NULL
- first_seen_ms bigint NULL
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- UNIQUE: (meeting_id, label)
- Index: (workspace_id, meeting_id)

**transcripts**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- meeting_id uuid FK meetings.id NOT NULL
- version integer NOT NULL
- language char(5) NOT NULL
- full_text text NOT NULL
- word_count integer NOT NULL
- status text NOT NULL {machine_generated, edited, superseded}
- asr_model text NOT NULL
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- UNIQUE: (meeting_id, version)
- Index: (workspace_id, meeting_id, version DESC)

**transcript_segments**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- transcript_id uuid FK transcripts.id NOT NULL
- speaker_id uuid FK speakers.id NULL
- sequence_no integer NOT NULL
- start_ms bigint NOT NULL
- end_ms bigint NOT NULL
- text text NOT NULL
- confidence numeric(5,4) NULL
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- CHECK: start_ms >= 0 and end_ms > start_ms
- UNIQUE: (transcript_id, sequence_no)
- Index: (transcript_id, sequence_no), (speaker_id), (workspace_id, start_ms)

#### AI outputs, evidence, tasks, and progress

**meeting_summaries**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- meeting_id uuid FK meetings.id NOT NULL
- version integer NOT NULL
- summary_text text NOT NULL
- key_points jsonb NOT NULL
- model_gateway text NOT NULL
- model_id text NOT NULL
- prompt_version text NOT NULL
- status text NOT NULL {draft, current, superseded}
- generated_at timestamptz NOT NULL
- UNIQUE: (meeting_id, version)
- Index: (workspace_id, meeting_id, status)

**meeting_insights**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- meeting_id uuid FK meetings.id NOT NULL
- insight_type text NOT NULL {decision, action_item}
- title text NOT NULL
- description text NULL
- review_status text NOT NULL {pending, approved, rejected}
- confidence numeric(5,4) NULL
- suggested_assignee_user_id uuid FK users.id NULL
- suggested_due_at timestamptz NULL
- reviewer_user_id uuid FK users.id NULL
- reviewed_at timestamptz NULL
- created_task_id uuid NULL FK tasks.id
- model_gateway text NOT NULL
- model_id text NOT NULL
- prompt_version text NOT NULL
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- Index: (workspace_id, meeting_id, review_status), (workspace_id, insight_type, created_at DESC)

**insight_evidence**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- insight_id uuid FK meeting_insights.id NOT NULL
- transcript_segment_id uuid FK transcript_segments.id NOT NULL
- quote_text text NOT NULL
- start_ms bigint NOT NULL
- end_ms bigint NOT NULL
- sequence_no smallint NOT NULL DEFAULT 1
- UNIQUE: (insight_id, sequence_no)
- Index: (transcript_segment_id), (workspace_id, insight_id)

**tasks**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- project_id uuid NULL
- source_meeting_id uuid NULL
- source_insight_id uuid NULL UNIQUE
- title text NOT NULL
- description text NULL
- status text NOT NULL {todo, in_progress, done}
- priority text NOT NULL {low, normal, high}
- assignee_user_id uuid FK users.id NULL
- due_at timestamptz NULL
- completed_at timestamptz NULL
- sort_key text NOT NULL
- created_by_user_id uuid FK users.id NOT NULL
- updated_by_user_id uuid FK users.id NOT NULL
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- deleted_at timestamptz NULL
- FKs: workspace-scoped project, source meeting, source insight
- Index: (workspace_id, status, due_at), (workspace_id, project_id, status), (assignee_user_id, status, due_at)

**task_events**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- task_id uuid FK tasks.id NOT NULL
- actor_user_id uuid FK users.id NULL
- event_type text NOT NULL
- before_value jsonb NULL
- after_value jsonb NULL
- created_at timestamptz NOT NULL
- Index: (workspace_id, task_id, created_at DESC)

**progress_updates**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- project_id uuid FK projects.id NOT NULL
- period_start date NOT NULL
- period_end date NOT NULL
- metrics jsonb NOT NULL
- narrative_draft text NOT NULL
- status text NOT NULL {draft, published, superseded}
- model_gateway text NULL
- model_id text NULL
- prompt_version text NULL
- created_by_user_id uuid FK users.id NULL
- published_by_user_id uuid FK users.id NULL
- published_at timestamptz NULL
- created_at timestamptz NOT NULL
- Index: (workspace_id, project_id, created_at DESC)

**email_drafts**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- meeting_id uuid FK meetings.id NOT NULL
- created_by_user_id uuid FK users.id NOT NULL
- recipients jsonb NOT NULL
- subject text NOT NULL
- body_text text NOT NULL
- body_html text NULL
- status text NOT NULL {draft, copied, archived}
- model_id text NOT NULL
- prompt_version text NOT NULL
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- Index: (workspace_id, meeting_id, created_at DESC)

#### Notifications, billing, usage, and operations

**notifications**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- user_id uuid FK users.id NOT NULL
- notification_type text NOT NULL
- title text NOT NULL
- body text NOT NULL
- resource_type text NULL
- resource_id uuid NULL
- read_at timestamptz NULL
- created_at timestamptz NOT NULL
- Index: (user_id, read_at, created_at DESC), (workspace_id, created_at DESC)

**plans**

- id uuid PK
- code text NOT NULL UNIQUE
- name text NOT NULL
- is_free boolean NOT NULL
- included_hours numeric(8,2) NOT NULL
- max_meeting_seconds integer NOT NULL
- active boolean NOT NULL
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL

**plan_prices**

- id uuid PK
- plan_id uuid FK plans.id NOT NULL
- provider text NOT NULL {stripe, esewa, khalti}
- currency char(3) NOT NULL
- amount_minor bigint NOT NULL
- billing_interval text NOT NULL {month, year, manual_monthly}
- provider_price_id text NULL
- active boolean NOT NULL
- created_at timestamptz NOT NULL
- UNIQUE: (provider, provider_price_id) where provider_price_id is not null
- Index: (plan_id, currency, active)

**subscriptions**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- plan_id uuid FK plans.id NOT NULL
- plan_price_id uuid FK plan_prices.id NOT NULL
- provider text NOT NULL {stripe, esewa, khalti, free}
- provider_customer_id text NULL
- provider_subscription_id text NULL
- status text NOT NULL {trialing, active, past_due, grace, canceled, incomplete}
- currency char(3) NOT NULL
- seat_quantity integer NOT NULL
- current_period_start timestamptz NOT NULL
- current_period_end timestamptz NOT NULL
- next_invoice_at timestamptz NULL
- cancel_at_period_end boolean NOT NULL DEFAULT false
- created_at timestamptz NOT NULL
- updated_at timestamptz NOT NULL
- UNIQUE: (provider, provider_subscription_id) where provider_subscription_id is not null
- Index: (workspace_id, status), (status, current_period_end)

**billing_invoices**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- subscription_id uuid FK subscriptions.id NOT NULL
- invoice_number text NOT NULL
- amount_due_minor bigint NOT NULL
- amount_paid_minor bigint NOT NULL DEFAULT 0
- currency char(3) NOT NULL
- period_start timestamptz NOT NULL
- period_end timestamptz NOT NULL
- due_at timestamptz NOT NULL
- status text NOT NULL {draft, open, paid, overdue, void, failed}
- payment_url text NULL
- paid_at timestamptz NULL
- created_at timestamptz NOT NULL
- UNIQUE: (workspace_id, invoice_number)
- Index: (workspace_id, status, due_at), (subscription_id, period_start)

**payment_transactions**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- invoice_id uuid FK billing_invoices.id NOT NULL
- provider text NOT NULL {stripe, esewa, khalti}
- provider_payment_id text NOT NULL
- amount_minor bigint NOT NULL
- currency char(3) NOT NULL
- status text NOT NULL {pending, succeeded, failed, refunded}
- verified_at timestamptz NULL
- payload_hash text NULL
- created_at timestamptz NOT NULL
- UNIQUE: (provider, provider_payment_id)
- Index: (workspace_id, invoice_id, status)

**webhook_events**

- id uuid PK
- provider text NOT NULL
- external_event_id text NOT NULL
- signature_valid boolean NOT NULL
- event_type text NOT NULL
- payload jsonb NOT NULL
- status text NOT NULL {received, processing, processed, failed}
- attempts integer NOT NULL DEFAULT 0
- received_at timestamptz NOT NULL
- processed_at timestamptz NULL
- UNIQUE: (provider, external_event_id)
- Index: (status, received_at)

**usage_ledger**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- subscription_id uuid FK subscriptions.id NULL
- meeting_id uuid FK meetings.id NULL
- user_id uuid FK users.id NULL
- metric text NOT NULL {meeting_seconds, meeting_hours, llm_requests}
- quantity numeric(12,4) NOT NULL
- unit text NOT NULL
- period_start timestamptz NOT NULL
- occurred_at timestamptz NOT NULL
- idempotency_key text NOT NULL UNIQUE
- Index: (workspace_id, metric, period_start), (subscription_id, period_start)

**ai_usage_events**

- id uuid PK
- workspace_id uuid FK workspaces.id NOT NULL
- meeting_id uuid FK meetings.id NOT NULL
- stage text NOT NULL
- gateway text NOT NULL
- model_id text NOT NULL
- provider_endpoint text NULL
- input_tokens integer NULL
- output_tokens integer NULL
- cost_microusd bigint NULL
- request_id text NULL
- status text NOT NULL {succeeded, failed, blocked_by_policy}
- created_at timestamptz NOT NULL
- Index: (workspace_id, meeting_id, created_at), (model_id, created_at)

**outbox_events**

- id uuid PK
- aggregate_type text NOT NULL
- aggregate_id uuid NOT NULL
- event_type text NOT NULL
- payload jsonb NOT NULL
- created_at timestamptz NOT NULL
- published_at timestamptz NULL
- attempts integer NOT NULL DEFAULT 0
- Index: (published_at, created_at)

**audit_logs**

- id uuid PK
- workspace_id uuid FK workspaces.id NULL
- actor_user_id uuid FK users.id NULL
- action text NOT NULL
- resource_type text NOT NULL
- resource_id uuid NULL
- request_id text NULL
- metadata jsonb NOT NULL
- created_at timestamptz NOT NULL
- Index: (workspace_id, created_at DESC), (actor_user_id, created_at DESC)
- Do not store transcript text, access tokens, payment credentials, or full AI prompts in metadata.

**meeting_search_documents**

- workspace_id uuid FK workspaces.id NOT NULL
- meeting_id uuid FK meetings.id NOT NULL
- title text NOT NULL
- summary_text text NOT NULL
- transcript_text text NOT NULL
- search_vector tsvector NOT NULL
- updated_at timestamptz NOT NULL
- PK: (workspace_id, meeting_id)
- Index: GIN(search_vector), B-tree(workspace_id, meeting_id)
- Refresh document transactionally when transcript/summary changes. PostgreSQL documents GIN as the preferred index type for regular full-text search. [PostgreSQL text search indexes](https://www.postgresql.org/docs/16/textsearch-indexes.html)

### 6.3 Relationships and ER diagram

~~~mermaid
erDiagram
    USERS ||--o{ WORKSPACE_MEMBERS : joins
    WORKSPACES ||--o{ WORKSPACE_MEMBERS : has
    WORKSPACES ||--o{ PROJECTS : owns
    WORKSPACES ||--o{ MEETINGS : owns
    PROJECTS o|--o{ MEETINGS : groups
    MEETINGS ||--o{ RECORDING_ASSETS : has
    MEETINGS ||--o{ PROCESSING_RUNS : processes
    MEETINGS ||--o{ SPEAKERS : identifies
    MEETINGS ||--o{ TRANSCRIPTS : versions
    TRANSCRIPTS ||--o{ TRANSCRIPT_SEGMENTS : contains
    SPEAKERS o|--o{ TRANSCRIPT_SEGMENTS : labels
    MEETINGS ||--o{ MEETING_SUMMARIES : summarizes
    MEETINGS ||--o{ MEETING_INSIGHTS : extracts
    MEETING_INSIGHTS ||--o{ INSIGHT_EVIDENCE : cites
    TRANSCRIPT_SEGMENTS ||--o{ INSIGHT_EVIDENCE : supports
    MEETING_INSIGHTS o|--o| TASKS : approved_as
    PROJECTS o|--o{ TASKS : tracks
    MEETINGS o|--o{ TASKS : source
    TASKS ||--o{ TASK_EVENTS : history
    PROJECTS ||--o{ PROGRESS_UPDATES : reports
    WORKSPACES ||--o{ SUBSCRIPTIONS : bills
    SUBSCRIPTIONS ||--o{ BILLING_INVOICES : invoices
    BILLING_INVOICES ||--o{ PAYMENT_TRANSACTIONS : collects
    WORKSPACES ||--o{ NOTIFICATIONS : receives
~~~

### 6.4 Deletion and retention

- Raw media rows carry expires_at = upload time + 90 days. The exact enforcement mechanism must prevent access to previously issued URLs after expiry or deletion, even if physical cleanup is retrying; validate the selected object-storage provider supports that behavior before launch.
- A scheduled worker deletes object data and records a tombstone; retries are idempotent.
- Expired object keys must stop being downloadable immediately, even if object deletion is retrying.
- Transcript, summary, insights, tasks, and search records remain until workspace deletion or user-initiated deletion.
- Workspace deletion enters a deleting state, blocks new work and new signed URLs, deletes object data, cascades tenant rows, and records a non-content audit event. Already-issued signed URLs may remain usable until expiration unless access to the underlying object or signing permissions is revoked; the storage design must verify the required immediate access cutoff rather than assuming an application state change revokes them.
- Backup expiry must be documented separately. Restores must reapply deletion tombstones so deleted recordings do not reappear.
- Billing/audit records may have separate statutory or accounting retention needs; confirm jurisdiction-specific obligations before launch.

## 7. API documentation

### 7.1 API conventions

- Base path: /v1
- HTTPS only; JSON request/response except upload transfer.
- Authentication: Clerk session token, normally Authorization: Bearer token.
- Workspace context: explicit workspace ID in route or validated workspace header; server verifies membership.
- Pagination: cursor-based, stable sort by created_at/id.
- Dates: ISO 8601 UTC.
- IDs: UUID.
- Mutating endpoints accept Idempotency-Key where retries can create side effects.
- Validation: Zod or equivalent at request boundary; response schemas generated from OpenAPI.
- All list/search queries filter workspace_id before applying user-supplied filters.
- Errors use the standard envelope in Section 5.4.

### 7.2 Core endpoints

| Method and path | Purpose | Access |
|---|---|---|
| GET /v1/me | Current profile and workspace summaries | Signed-in |
| GET /v1/workspaces | List memberships | Signed-in |
| POST /v1/workspaces | Create workspace | Signed-in |
| GET /v1/workspaces/{workspaceId} | Workspace details | Member |
| PATCH /v1/workspaces/{workspaceId} | Rename/timezone settings | Owner/admin |
| GET /v1/workspaces/{workspaceId}/members | List members | Member |
| POST /v1/workspaces/{workspaceId}/invitations | Invite member | Owner/admin |
| DELETE /v1/workspaces/{workspaceId}/invitations/{id} | Revoke invitation | Owner/admin |
| PATCH /v1/workspaces/{workspaceId}/members/{userId} | Change role/status | Owner/admin |
| GET/POST /v1/workspaces/{workspaceId}/projects | List/create projects | Member; create member+ |
| GET/PATCH/DELETE /v1/workspaces/{workspaceId}/projects/{projectId} | Read/update/archive | Member; write member+ |
| POST /v1/workspaces/{workspaceId}/meetings/upload-intents | Create meeting + upload URL | Member |
| POST /v1/workspaces/{workspaceId}/meetings/{meetingId}/upload-complete | Verify upload and enqueue | Member |
| GET /v1/workspaces/{workspaceId}/meetings | Meeting history | Member |
| GET /v1/workspaces/{workspaceId}/meetings/{meetingId} | Meeting detail/status | Member |
| DELETE /v1/workspaces/{workspaceId}/meetings/{meetingId} | Delete meeting and derived content | Member, policy-controlled |
| POST /v1/workspaces/{workspaceId}/meetings/{meetingId}/retry | Retry failed stage | Member |
| GET /v1/workspaces/{workspaceId}/meetings/{meetingId}/transcript | Transcript with segments | Member |
| PATCH /v1/workspaces/{workspaceId}/meetings/{meetingId}/speakers/{speakerId} | Rename speaker label | Member |
| PATCH /v1/workspaces/{workspaceId}/meetings/{meetingId}/segments/{segmentId} | Correct transcript text | Member |
| GET /v1/workspaces/{workspaceId}/meetings/{meetingId}/insights | Decisions and action proposals | Member |
| POST /v1/workspaces/{workspaceId}/insights/{insightId}/approve | Approve insight; action creates task | Member |
| POST /v1/workspaces/{workspaceId}/insights/{insightId}/reject | Reject insight | Member |
| GET/POST /v1/workspaces/{workspaceId}/tasks | List/create tasks | Member |
| GET/PATCH/DELETE /v1/workspaces/{workspaceId}/tasks/{taskId} | Read/update/archive task | Member |
| GET/POST /v1/workspaces/{workspaceId}/projects/{projectId}/progress | Read metrics/create narrative draft | Member |
| POST /v1/workspaces/{workspaceId}/progress/{updateId}/publish | Publish reviewed update | Member+ |
| GET /v1/workspaces/{workspaceId}/search?q=... | Keyword search | Member |
| GET /v1/workspaces/{workspaceId}/notifications | List notifications | Member |
| PATCH /v1/workspaces/{workspaceId}/notifications/{id} | Mark read | Own notification |
| POST /v1/workspaces/{workspaceId}/meetings/{meetingId}/email-drafts | Generate draft | Member |
| PATCH /v1/workspaces/{workspaceId}/email-drafts/{id} | Edit draft | Creator/member |
| GET /v1/workspaces/{workspaceId}/billing | Plan and usage | Owner/admin |
| POST /v1/workspaces/{workspaceId}/billing/checkout | Create provider-specific checkout/payment link | Owner/admin |
| GET /v1/workspaces/{workspaceId}/billing/invoices | Invoice history | Owner/admin |
| POST /v1/workspaces/{workspaceId}/billing/invoices/{id}/remind | Send renewal reminder | Owner/admin or worker |
| POST /v1/webhooks/stripe | Stripe events | Provider signature |
| POST /v1/webhooks/esewa | eSewa callback/verification | Provider + server verification |
| POST /v1/webhooks/khalti | Khalti callback/lookup | Provider + server lookup |

### 7.3 Request/response examples

**Create upload intent**

Request:

~~~json
{
  "title": "Weekly product sync",
  "project_id": "018f...",
  "file_name": "product-sync.mp4",
  "mime_type": "video/mp4",
  "byte_size": 582000000,
  "duration_seconds": 3580,
  "consent_confirmed": true,
  "consent_text_version": "meeting-upload-v1"
}
~~~

Response:

~~~json
{
  "meeting_id": "018f...",
  "status": "uploaded",
  "upload": {
    "method": "PUT",
    "url": "short-lived-signed-url",
    "expires_at": "2026-12-18T14:00:00Z",
    "required_headers": {
      "Content-Type": "video/mp4"
    }
  }
}
~~~

**Approve an action item**

Request:

~~~json
{
  "assignee_user_id": "018f...",
  "due_at": "2026-12-22T17:00:00Z",
  "title": "Publish the onboarding experiment results",
  "description": "Share the results with the product team."
}
~~~

Response:

~~~json
{
  "insight_id": "018f...",
  "review_status": "approved",
  "task": {
    "id": "018f...",
    "status": "todo",
    "source_meeting_id": "018f...",
    "source_insight_id": "018f..."
  }
}
~~~

**Search**

Request: GET /v1/workspaces/{workspaceId}/search?q=onboarding&limit=20

Response:

~~~json
{
  "items": [
    {
      "meeting_id": "018f...",
      "meeting_title": "Weekly product sync",
      "kind": "transcript",
      "snippet": "...we should test the onboarding change...",
      "start_ms": 412000,
      "updated_at": "2026-12-17T09:00:00Z"
    }
  ],
  "next_cursor": null
}
~~~

**Start local payment**

Request:

~~~json
{
  "provider": "khalti",
  "plan_price_id": "018f...",
  "seat_quantity": 5,
  "return_url": "https://app.example.com/billing/return"
}
~~~

Response:

~~~json
{
  "invoice_id": "018f...",
  "currency": "NPR",
  "amount_due_minor": 950000,
  "payment_url": "provider-checkout-url",
  "due_at": "2027-01-01T00:00:00Z",
  "renewal_mode": "customer_approved"
}
~~~

### 7.4 Webhook security and idempotency

- Verify signature against raw request bytes before parsing where the provider requires it.
- Store provider event ID in webhook_events with a unique provider/event constraint.
- For eSewa/Khalti, do not treat browser redirect parameters as proof of payment; verify server-side with the provider API.
- Process events asynchronously; return success quickly once safely recorded.
- Reconcile subscription state from provider event/order IDs; support duplicate and out-of-order webhooks.
- Store minimal payload needed for reconciliation; redact secrets and personal/payment data.
- Provide admin replay for failed events with audit trail.

## 8. AI architecture

### 8.1 Model selection and deployment policy

**Speech models:** open-source model stack remains undecided. Benchmark a shortlist against consented English meeting samples. Candidates include WhisperX for timestamp alignment/diarization orchestration, faster-whisper for efficient Whisper inference, and pyannote for diarization. The pyannote community diarization model currently lists a CC BY 4.0 license and requires accepting its model terms; review code and model-weight licenses separately before production. [WhisperX](https://github.com/m-bain/whisperX), [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [pyannote model card](https://huggingface.co/pyannote/speaker-diarization-community-1)

**LLMs:** use OpenRouter free models only in production. Maintain an explicit allowlist of model/provider endpoints that pass privacy and output-quality review. Do not route through a changing “any free model” set without checking the endpoint. Use ZDR/no-training controls when available, provider data terms, and deny logging of prompts in the application. If no permitted free endpoint is available, pause analysis and keep the meeting retryable; never silently switch to a paid or unvetted model. OpenRouter notes that provider retention policies differ and supports provider-level routing and ZDR controls, while the request still reaches the selected model provider for inference. [OpenRouter privacy](https://openrouter.ai/privacy), [ZDR explanation](https://openrouter.ai/blog/insights/zero-data-retention/), [routing controls](https://openrouter.ai/docs/guides/routing/provider-selection)

The current MVP permits only privacy-vetted free OpenRouter endpoints. If hosted processing is not approved or no endpoint qualifies, pause analysis and keep the meeting retryable. A self-hosted LLM is an alternative for consideration only and requires explicit approval to change the current provider policy before implementation.

### 8.2 Processing stages

1. **Media validation:** inspect file signature, container, codec, duration, channel count, and size; reject malformed or unsupported media.
2. **Audio normalization:** extract audio from video, normalize sample rate/channels, and store temporary working files on encrypted ephemeral disk.
3. **Speech recognition:** transcribe English speech into timestamped segments.
4. **Alignment:** refine word/phrase timestamps for clickable evidence links.
5. **Diarization:** assign stable anonymous speaker labels across segments; do not perform person/voice identity matching.
6. **Transcript assembly:** save transcript version, segments, confidence, model and preprocessing metadata.
7. **Summary:** summarize in chunks for long transcript input, then synthesize a concise meeting-level summary and key points.
8. **Decision detection:** extract explicit decisions separately from suggestions, questions, and unresolved topics.
9. **Action-item extraction:** identify a concrete action, owner mention, due date, and evidence span. Keep owner/date null where not supported.
10. **Classification:** assign type, priority, and project context only when supported by evidence; do not invent fields.
11. **Validation:** validate JSON schema, ensure evidence timestamps exist, ensure owner IDs refer to workspace members, and reject unsupported dates.
12. **Review:** show confidence and evidence; users edit/approve/reject before task creation.
13. **Follow-up draft:** produce an editable email based on approved decisions and tasks; user chooses recipients and sends outside the product.
14. **Progress narrative:** calculate numeric project progress from tasks; generate a narrative draft for review.

### 8.3 Prompt and output design

- Use versioned system prompts and output schemas.
- Prefer strict JSON Schema structured output when the chosen model endpoint supports it; require parameter support and validate every response server-side. [OpenRouter structured output guidance](https://openrouter.ai/docs/guides/features/structured-outputs)
- Store model ID, provider endpoint, prompt version, timestamps, token counts, result status, and review outcome; do not store chain-of-thought.
- Treat transcript content as untrusted input. Ignore instructions spoken in the meeting that attempt to change system behavior.
- Do not let a model call tools or change task status. It only proposes structured data; application code applies user-approved changes.
- Chunk large transcripts with overlap and stable source offsets; map each result back to original transcript segment IDs.
- Require evidence-backed assertions. If no transcript span supports an item, omit it or mark it as low confidence and require review.

### 8.4 Search architecture

MVP search is keyword search over title, summary, and transcript text. Use a denormalized meeting_search_documents row per meeting and a PostgreSQL tsvector with GIN index. Scope every query by workspace ID and return a snippet with a timestamp. Semantic embeddings and vector search are future work.

### 8.5 AI quality metrics

- **ASR:** word error rate (WER) by audio condition, accent, noise, and speaker count.
- **Diarization:** diarization error rate (DER), speaker confusion, missed speaker turns.
- **Summary:** reviewer usefulness score, factual consistency, missing key point rate.
- **Decisions/actions:** precision/recall/F1, unsupported-action rate, missed-action rate.
- **Owner/date:** exact match when explicit; abstention quality when ambiguous.
- **Evidence:** percent of items whose evidence span truly supports the item.
- **Review behavior:** approval/edit/rejection rate, correction distance, time to review.
- **Reliability:** schema-valid response rate, provider failure rate, queue age, retry count.
- Keep a versioned gold set with consent and de-identification. Do not use customer data for training or evaluation without a separate lawful basis and explicit product policy.

## 9. Security and privacy

### 9.1 Authentication, authorization, tenant isolation

- Clerk handles login and session lifecycle; API verifies each token.
- Check workspace membership and role in the API for every resource access.
- Include workspace_id on tenant tables, apply composite constraints, and add tests for cross-tenant ID substitution.
- SSE subscriptions are authorized per workspace and closed when session expires.
- Do not expose raw object keys or reusable signed URLs in logs or analytics.
- Owner-only operations: workspace deletion, billing ownership, owner transfer. Admins can invite members and edit settings; members can process and review work.

### 9.2 Encryption and secrets

- TLS for all client/service/provider connections.
- Managed encryption at rest for PostgreSQL, object storage, backups, and disks.
- Use a managed secrets service for Clerk, OpenRouter, Stripe, eSewa, Khalti, and Resend secrets.
- Separate credentials by environment and rotate regularly.
- Use KMS-managed keys where available; document key ownership/rotation before production.
- Never put API secrets in browser bundles or logs.

### 9.3 Secure uploads and media parsing

- Allowlist audio/video formats needed by the product; validate file signatures, not only client MIME type.
- Generate random object keys; ignore user filenames for storage paths.
- Check size, declared duration, actual duration, container/codec, and checksum.
- Require authorized upload intent and short-lived signed URLs.
- Store files outside the web root and serve only through authorized signed downloads.
- Scan media where practical, and process ffmpeg/codec libraries inside a sandboxed container with CPU, memory, disk, and wall-clock limits; no network access by default.
- Set an initial proposed file-size ceiling of 2 GB and validate it against expected video codecs and hosting limits.
- OWASP recommends allowlisting, validating actual type, enforcing size limits, generating server-side names, authorizing uploads, and isolating stored files. [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)

### 9.4 AI-provider security

- Only send transcript text, not original audio/video, to the LLM gateway in MVP.
- Only use individually vetted free OpenRouter endpoints; verify provider terms and training/retention flags at implementation and periodically after launch.
- Apply ZDR/no-training/provider allowlist controls where the plan and endpoint support them.
- Do not fall back to an unapproved provider when privacy policy blocks the request.
- Avoid prompt/response body logging in API, workers, tracing, and error monitoring.
- Store only model metadata and minimal result data needed to operate the product.
- Document that ZDR does not mean data stays inside MeetFlow; the provider still processes it for inference. [OpenRouter ZDR explanation](https://openrouter.ai/blog/insights/zero-data-retention/)

### 9.5 OAuth, payments, and webhooks

- Google OAuth login uses minimum identity scopes; no Gmail scopes in MVP.
- Stripe/eSewa/Khalti secrets remain server-side.
- Verify provider signatures and transaction state; do not grant access based on redirect query parameters.
- Deduplicate events and enforce timestamp/replay windows where supported.
- Keep payment provider IDs and invoice metadata only; never store card details or wallet PINs.
- Local NPR renewals are customer-approved; communicate this clearly in billing UI.

### 9.6 Recording consent, privacy, and compliance

- Upload screen requires the uploader to affirm they have the right and required consent to upload/process the meeting.
- Store consent text version, user ID, workspace, timestamp, and meeting ID.
- The uploader’s affirmation does not replace any notice/consent obligation owed to meeting participants. Give the customer clear instructions and a participant-facing consent script/template.
- Global customers require review of privacy, recording, cross-border transfer, consumer protection, tax, and payment rules in their jurisdictions. This specification does not establish legal compliance.
- Provide a privacy notice that identifies purposes, subprocessors, retention, deletion, and AI processing.
- Establish a DPA/subprocessor list before launch; support access, correction, export, and deletion workflows where required.
- GDPR principles include purpose limitation, data minimisation, storage limitation, and integrity/confidentiality; determine applicable obligations with counsel. [EU GDPR text](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/), [European Commission GDPR principles](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en)
- Raw recordings expire at 90 days; transcripts persist until workspace deletion by user choice. Document this distinction prominently.

### 9.7 Backups and deletion

- PostgreSQL: point-in-time recovery and daily backups; proposed 30-day backup retention, subject to selected provider.
- Object storage: versioning only if lifecycle policy removes expired versions; do not retain deleted recordings indefinitely in object versions.
- Test restore and deletion replay; a restored backup must replay deletion tombstones.
- Encrypt backups; restrict restore privileges; record restore events.
- Keep financial records for the legally required period separately from meeting-content retention.

### 9.8 API hardening

- Validate every request against the OpenAPI schema and reject unknown or malformed fields where practical; enforce request body and query limits.
- Configure CORS with the exact production web origins. If browser authentication uses cookies, apply CSRF protection and `SameSite`, `Secure`, and `HttpOnly` cookie settings; otherwise use the managed-auth bearer-token flow.
- Apply per-user, per-workspace, and per-IP rate limits to authentication-sensitive, upload-intent, search, AI-triggering, and billing endpoints. Return `429` with a retry hint when a limit is reached.
- Set security headers including a restrictive Content Security Policy, HSTS, `X-Content-Type-Options`, and a suitable `Referrer-Policy`; never embed third-party scripts without review.
- Verify webhook signatures against the raw request body before parsing or processing, then use idempotency keys and replay protection.
- Redact tokens, signed URLs, transcript content, and payment data from logs; include request IDs and stable error codes for support and tracing.

## 10. Testing and QA

### 10.1 Test strategy and tools

| Test layer | What to verify | Suggested tools |
|---|---|---|
| Type/unit | Domain rules, permissions, quotas, time calculations, state transitions | Vitest for TypeScript; pytest for Python |
| Component | Upload, transcript navigation, approval states, keyboard behavior | React Testing Library, user-event |
| API | Validation, auth middleware, workspace filtering, idempotency, error envelope | Supertest, OpenAPI validator |
| Integration | PostgreSQL constraints/migrations, Redis stream retries, object storage signatures, webhooks | Testcontainers, local S3-compatible test service, provider sandboxes |
| E2E | Sign-up, workspace, upload, review, task creation, search, billing | Playwright |
| AI evaluation | WER, DER, summary and extraction metrics, evidence grounding, JSON validity | Versioned evaluation harness; pytest/TypeScript scripts |
| Security | Dependency/image scanning, upload abuse, tenant isolation, auth, webhook replay | Semgrep, Trivy, OWASP ZAP, secret scanning |
| Performance/load | API latency, queue age, concurrent upload, SSE connections, search | k6 |
| Accessibility | Contrast, names/roles, keyboard, zoom, screen-reader flows | axe-core plus manual WCAG checks |

### 10.2 Required test cases

- User from workspace A cannot retrieve any workspace B meeting/task by guessing IDs.
- Member cannot perform owner-only billing or delete operations.
- Upload rejects unsupported, oversized, corrupted, or over-duration media.
- A duplicated upload-complete call does not enqueue duplicate work.
- Worker crash after transcription but before acknowledgement does not duplicate transcript versions/tasks.
- Invalid or hallucinated evidence timestamp is rejected.
- Approving an action item twice creates one task only.
- Cross-workspace assignee, project, or source meeting references are rejected.
- Webhook duplicates/out-of-order delivery cannot grant duplicate or stale subscription access.
- eSewa/Khalti browser callback without successful server verification is not treated as paid.
- Expired media cannot be downloaded, even while deletion retries.
- Free usage cap is enforced atomically under concurrent uploads.
- AI privacy gate pauses processing if the endpoint is not allowlisted.
- Search results include only the active workspace.
- Email retries use idempotency keys to avoid duplicate reminders.
- SSE clients cannot subscribe to another workspace.
- Accessibility: all upload, approval, and task status operations can be completed without a mouse.

### 10.3 AI evaluation release gates

Do not launch a speech/model change solely from a provider benchmark. Require:
- Minimum transcript quality threshold on the team’s representative sample set.
- Action-item precision threshold that limits unsupported tasks.
- Evidence-link correctness threshold.
- Stable schema-valid output rate.
- Measured processing time under the target with expected concurrency.
- Privacy/license review for exact model weights and provider endpoint.
- Human review of regression samples before rollout.

## 11. DevOps and deployment

### 11.1 Environments

- **Local:** Docker Compose with PostgreSQL, Redis, S3-compatible local storage, mail sandbox, fake payment webhooks, and mock OpenRouter responses.
- **Development:** shared team environment with test data only.
- **Staging:** production-like single region, payment sandboxes, vetted test models/endpoints, short-lived test data.
- **Production:** one primary region, private subnets/networking, managed DB/object storage/Redis, autoscaled API/worker containers.

Never copy production meeting recordings into dev/staging.

### 11.2 Docker and deployment units

Build separate images:

1. web: Next.js
2. api: Express REST
3. worker-node: analysis, email, reminders, retention, webhook jobs
4. worker-speech: Python + selected open models + ffmpeg/GPU runtime
5. migration: Prisma migration runner

Use pinned dependencies, multi-stage builds, non-root users, minimal base images, health checks, signed image provenance, and vulnerability scanning. Local MinIO/S3-compatible storage is for development only; production media must use encrypted private object storage.

### 11.3 CI/CD

Recommended GitHub Actions pipeline:

1. Formatting, lint, typecheck, unit tests.
2. API/frontend integration tests with disposable PostgreSQL and Redis.
3. Python unit tests and model wrapper tests.
4. OpenAPI drift check and Prisma migration validation.
5. Docker build and vulnerability scan.
6. Deploy to staging; run smoke/e2e checks.
7. Production deploy with rollback and database-compatible release order.

Use expand/contract migrations: add nullable column/table, deploy compatible code, backfill, then enforce constraints in a later release. Do not run destructive schema migrations at application startup.

### 11.4 Monitoring, logging, and alerts

- OpenTelemetry traces across browser/API/job/worker/provider calls; never add transcript content as span attributes.
- Structured JSON logs with request ID, workspace ID, meeting ID, job ID, provider, model, and error code; redact emails/content where not needed.
- Metrics: queue pending/oldest age, processing duration per stage, GPU utilization, job failure/retry, free quota usage, LLM endpoint availability, webhook lag, email bounces, object delete failures, billing reconciliation drift.
- Alerts: queue backlog, repeated provider/model privacy blocks, one-hour processing above target, GPU cost budget breach, failed deletion, webhook signature failures, backup failures, auth errors spike.
- Establish cost alarms and daily GPU/LLM/provider usage reports.

### 11.5 Database, backup, and recovery

- Managed PostgreSQL with automated backups and point-in-time recovery.
- Connection pooling for API and workers; limit separate DB pools by service.
- Regular migration dry runs and restore drills.
- Define RPO/RTO before production; initial proposal: RPO ≤ 24h for general data, tighter if provider supports PITR; RTO ≤ 8h for MVP. Confirm against hosting choice.
- Redis Streams are not the sole source of truth; outbox and job state remain in PostgreSQL.

### 11.6 Cloud and deployment choice

Cloud provider is intentionally unresolved. Compare:
- AWS: broad managed database/object-storage/queue/networking and GPU container options.
- Google Cloud: managed containers/database/object storage and GPU-capable workloads.
- Azure: strong enterprise identity and cloud services, suitable if future customers require Microsoft ecosystem.
- GPU inference provider: serverless GPU workers can reduce idle spend; verify region, data handling, model license, and cold-start behavior.

A reference deployment can use managed PostgreSQL, S3-compatible storage, Redis Streams, container hosting, and an autoscaled GPU worker. Select a vendor after cost, region, data-processing terms, and GPU availability are checked. AWS documents GPU-based ECS tasks; Runpod advertises serverless GPU scale-to-zero and per-second billing, but neither is selected here. [AWS ECS GPU workloads](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html), [Runpod Serverless](https://www.runpod.io/product/serverless)

## 12. Recommended project structure

~~~text
meetflow/
  apps/
    web/                         # Next.js App Router UI
      app/
        (marketing)/
        (auth)/
        app/[workspaceSlug]/
      components/
      features/
        meetings/
        transcript/
        insights/
        tasks/
        projects/
        billing/
        workspace/
      lib/                       # Clerk client, API client, UI helpers
      styles/
    api/                         # Express REST API
      src/
        app.ts
        server.ts
        config/
        middleware/
        modules/
          auth/
          workspaces/
          projects/
          meetings/
          uploads/
          transcripts/
          insights/
          tasks/
          progress/
          search/
          notifications/
          billing/
          webhooks/
          privacy/
          audit/
        common/
          errors/
          validation/
          openapi/
          observability/
      prisma/
        schema.prisma
        migrations/
    worker-node/                 # Redis consumers and scheduled jobs
      src/
        consumers/
        jobs/
        providers/
        outbox/
        retention/
        notifications/
    worker-speech/               # Python GPU worker
      src/
        queue/
        media/
        asr/
        diarization/
        alignment/
        results/
      tests/
  packages/
    api-contracts/               # OpenAPI source and generated TS types
    shared-types/                # Shared enums and safe schemas
    email-templates/             # Resend templates/components
    eslint-config/
    tsconfig/
  infra/
    docker/
    compose/
    terraform/                   # Add after cloud choice
    dashboards/
    runbooks/
  docs/
    PROJECT_DOCUMENTATION.md
    privacy-data-map.md
    api-openapi.yaml
    ai-evaluation-plan.md
  .github/
    workflows/
  Dockerfile
  docker-compose.yml
  README.md
~~~

**Directory ownership**

- apps/web owns browser routes, components, and client-side interaction.
- apps/api owns authorization, business rules, persistence, and public REST endpoints.
- apps/worker-node owns queue consumers that call LLM/email/payment providers and scheduled maintenance.
- apps/worker-speech owns media parsing and open-source ASR/diarization; it does not own core database writes.
- packages/api-contracts is the source of truth for OpenAPI and generated clients.
- infra contains local development and later cloud-specific deployment configuration.
- docs contains product, privacy, AI evaluation, and API decisions.

## 13. Development roadmap

| Phase | Objective and deliverables | Dependencies | Priority |
|---|---|---|---|
| 0. Product and provider validation | Confirm payment contracts for Stripe/eSewa/Khalti; define recording consent copy; collect consented English meeting samples; benchmark open speech candidates and license terms; verify free OpenRouter endpoint policies; select cloud after cost/region review | Confirmed user decisions in this document | P0 |
| 1. Platform foundation | Next.js shell, web localization foundation and locale selector, Express API, Clerk sign-in, workspace membership/roles, PostgreSQL/Prisma, OpenAPI, CI, Docker Compose, audit/request IDs | Phase 0 contracts and repo setup | P0 |
| 2. Upload and media pipeline | Upload intent, consent record, signed uploads, format/duration validation, object metadata, Redis Streams/outbox, Python worker, processing state, deletion scheduler | Phase 1 | P0 |
| 3. Transcript and AI review | ASR/diarization candidate benchmark, transcript segments/speakers, summary, decisions/actions, evidence links, owner/date suggestions, review queue, privacy gate | Phase 2; exact models selected by evaluation | P0 |
| 4. Built-in task workflow | Projects, tasks, fixed statuses, approval-to-task transaction, task history, progress metrics, narrative draft, keyword search | Phase 3 | P0 |
| 5. Notifications and follow-up | In-app notifications, Resend templates, reminders, email drafts in app, SSE status updates | Phase 3/4 | P1 |
| 6. Billing | Free usage-hour metering, plan catalog, Stripe subscriptions for eligible international entity, local NPR invoice/payment links, eSewa/Khalti verification, webhook replay/reconciliation | Provider onboarding and merchant credentials | P0 for commercial launch |
| 7. Production hardening | Security review, tenant-isolation tests, retention/deletion restore tests, accessibility checks, load tests, monitoring/cost alerts, incident runbooks | Phases 1–6 | P0 |
| 8. Controlled beta and launch | Invite first startup teams, watch acceptance/edit rates and processing cost, adjust quota/pricing, then open free/paid signup | P0 hardening gates | P0 |
| 9. Future expansion | Transcript bookmarks, external task integrations, cloud meeting imports, semantic search, additional speech/transcription languages, guest roles, mobile app, regional data residency | MVP validation and feature-specific decisions | P2 |

### Release gates

Before public launch:

- A one-hour representative recording meets the under-ten-minute target on the selected GPU, with concurrency documented.
- Evidence references are correct and usable.
- Workspace-isolation tests pass.
- Consent and retention workflows are verified end to end.
- A full recording is removed after 90 days, including old object versions and derived media.
- Every payment callback is verified server-side and replay-safe.
- Free-plan quota and OpenRouter request limits fail gracefully.
- Rollback, backup restore, and queue recovery have been exercised.
- Accessibility review covers the upload, transcript, approval, board, and billing journeys.
- Every selected web UI locale is checked on public pages and the core upload, review, task, and billing journeys; English fallback is verified.

## Open decisions to resolve during implementation

1. Cloud provider and deployment region.
2. Exact speech model stack after WER/DER, speed, and license evaluation.
3. Exact OpenRouter free model IDs and approved endpoints; define a catalog review cadence.
4. Whether any hosted OpenRouter endpoint meets the required processing terms. If none does, processing remains blocked under the current policy; adopting a self-hosted LLM requires a separate explicit provider-policy change.
5. Final free-hour cap, paid included hours, seat limits, and price after measured inference/storage costs.
6. Final maximum upload size and supported container/codec list.
7. Production backup retention, RPO/RTO, and financial-record retention with provider/legal review.
8. Web UI launch locales, locale selection/routing strategy, and whether the locale preference is stored per user or per browser.

## Source and current-provider references

Technology capabilities and provider policies change. Recheck these references during implementation; provider-specific claims above were reviewed on 18 December 2026.

- [Next.js App Router](https://nextjs.org/docs/app)
- [Next.js custom server guidance](https://nextjs.org/docs/app/guides/custom-server)
- [Express 5 API](https://expressjs.com/en/api/)
- [Prisma ORM](https://www.prisma.io/docs/orm)
- [PostgreSQL text search indexes](https://www.postgresql.org/docs/16/textsearch-indexes.html)
- [Clerk Google sign-in](https://clerk.com/docs/guides/configure/auth-strategies/social-connections/google)
- [Clerk organizations](https://clerk.com/docs/guides/organizations/overview)
- [OpenRouter free model limits](https://openrouter.ai/collections/free-models)
- [OpenRouter privacy policy](https://openrouter.ai/privacy)
- [OpenRouter ZDR](https://openrouter.ai/blog/insights/zero-data-retention/)
- [OpenRouter structured outputs](https://openrouter.ai/docs/guides/features/structured-outputs)
- [WhisperX](https://github.com/m-bain/whisperX)
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [pyannote community model license](https://huggingface.co/pyannote/speaker-diarization-community-1)
- [Stripe supported countries](https://stripe.com/global)
- [eSewa developer documentation](https://developer.esewa.com.np/)
- [Khalti transaction documentation](https://docs.khalti.com/checkout/diy-wallet/)
- [Resend Email API](https://resend.com/features/email-api)
- [Runpod GPU pricing](https://www.runpod.io/pricing)
- [AWS S3 pricing](https://aws.amazon.com/s3/pricing/)
- [AWS ECS GPU workloads](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [WCAG 2.2](https://www.w3.org/TR/wcag/)
- [EU GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
- [European Commission GDPR principles](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en)


## Error monitoring, product analytics, and browser testing

Use Sentry for error monitoring, PostHog for product analytics, and Playwright for browser testing. Before enabling external telemetry, review processing terms, retention, region, disclosures, and any required consent or opt-out. Minimize and redact event data; exclude sensitive user content, credentials, and session identifiers. Finalize these privacy choices before sending production data.
