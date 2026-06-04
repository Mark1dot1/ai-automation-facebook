# Facebook AI Agent SaaS — Architecture Plan

---

## 1. Context

You're building a multi-tenant SaaS that lets businesses run AI-powered Facebook outreach on their **own real Facebook account**, integrated with Go High Level (GHL) as the downstream CRM. The repo is currently a blank slate (only [CLAUDE.md](CLAUDE.md) and [Facebook_AI_Agent_SaaS_Platform.md](Facebook_AI_Agent_SaaS_Platform.md) exist).

The plan is shaped by five design decisions made during planning:

| Decision | Choice |
|---|---|
| Stack split | **Hybrid**: Next.js + NestJS for the SaaS shell; Python WAT runtime for automation internals (per [CLAUDE.md](CLAUDE.md)) |
| FB integration mechanism | **Playwright** (browser automation) — not Graph API |
| Browser runtime | **Self-hosted Browserless Docker** as the production browser runtime (Playwright connects via CDP WebSocket); `LocalPlaywrightSession` available for local dev fallback |
| Account model | **Client's real FB account** as unit of operation — not manufactured personas |
| Operator mode | **Two-mode**: Assist (AI drafts, client approves) is default; Autopilot is opt-in per workflow after 30-day trust period |

Risk math under this model (3-year horizon): ~5–15% per-account restriction rate in Assist mode (skewing toward the upper end in 2026 due to Meta's enforcement acceleration — see Risk #9), ~1–4% chance of Meta C&D, <1% GHL termination, ~90–95% chance the SaaS is still operating in 3 years. To stay at the top of that range, the business operates in the "stay small and quiet" pattern (closed-channel distribution, shell LLC, no public scale-boasting, no VC funding).

**Legal-context note (Meta v. Bright Data, 2024):** The court ruled Meta's ToS applies only to *logged-in* sessions. Scraping public data while logged out → ToS doesn't apply. **This does NOT help our agent** — our entire design operates with the client's logged-in session cookies attached, so every action is fully governed by Meta's ToS. The "logged-out public scraping" defense is unavailable to us. Documented here so future-us doesn't mistakenly invoke it.

---

## 2. Product in one paragraph

The product is **niche-agnostic** — the AI assistant is trained on intentional samples the client provides during onboarding, not on passive scraping of their account history. This avoids voice contamination from personal posts (chats with relatives, casual replies to old friends, "lol" reactions) bleeding into professional outreach.

A client connects their real Facebook account via a one-time browser session-capture flow (cookies stored, no passwords). Onboarding is **low-friction (~20–25 min total)** and uses four complementary techniques: (1) a **questionnaire** describing niche, audience, voice rules, topic boundaries, hard-no list, and pitch triggers; (2) **client-curated source import** — the client points at content that's already them at their professional best (FB Business Page, hand-picked timeline posts, blog/LinkedIn/newsletter URLs, opt-in DM threads) and the AI ingests *only what the client flagged*; (3) **AI-drafted starter samples** generated from the questionnaire across the 3 critical scenarios (cold comment, DM opener, friend-request note) — the client *edits* these to match their voice rather than typing from scratch (cognitive load drops sharply; edits are higher-signal than raw input); (4) **engagement pool curation** where the client tags business-relevant friends and/or manually adds external contacts. The other 6 scenarios get collected **just-in-time** the first time they're needed (workflow can't draft a scheduling message until 2–3 scheduling samples are collected — quality enforced per-scenario, never globally). And the **approval loop itself is continuous calibration**: every time the client edits an AI draft, the diff is captured as a high-signal voice update. The engagement pool is a curated, finite list the client controls — personal contacts (relatives, friends, neighbors) are never in scope. In Assist mode the AI works only within the pool, drafts individualized messages, and queues them in an Approval Inbox. The client reviews, edits, approves; the action executes via Playwright at human cadence under the client's home-region IP. Booked leads sync to the client's GHL sub-account where their existing nurture workflows take over. After 30 days of high approval rates, low-stakes workflows can be promoted to Autopilot; high-stakes actions (first DM, booking, ambiguous responses) always require approval.

---

## 3. Operating Model

### Two modes, toggleable per workflow

| Mode | Behavior | Default for | Risk |
|---|---|---|---|
| **Assist** | AI drafts every action; client reviews + approves in dashboard inbox; client's click sends. | All new clients (first 30 days mandatory); high-stakes workflows permanently (first DM, booking, escalations). | Lowest — FB sees genuine human clicks at human cadence. |
| **Autopilot** | AI executes autonomously after calibration; only flagged items route to approval (low voice-confidence, high-stakes, escalations). | Opt-in per workflow after 30 days of consistent approvals. | Moderate — bounded by guardrails and the client's existing baseline. |

### The eighteen runtime-enforced principles

1. **Real account, never manufactured** — no persona creation, no fake photos, no warm-up theater. The client's real 5+ year account already satisfies all "is this a real person" signals.
2. **Session cookies via browser flow, never passwords** — client logs in once through a captured browser session; encrypted cookies stored; revocable at any time by changing FB password.
3. **Curated voice signals, not bulk history scraping** — voice model is built from a hybrid of (a) intentional samples the client provides in onboarding (AI-drafted starters they *edit*, not write from scratch), (b) client-curated source imports the client explicitly flags as "professionally me" (FB Business Page, hand-picked timeline posts, external content URLs, opt-in DM threads), (c) just-in-time samples collected the first time a new scenario is encountered, and (d) approval-loop edit diffs — every time the client edits an AI draft, the diff is captured as a voice signal. The AI never bulk-scrapes the client's full personal history for voice modeling because that contaminates professional voice with casual personal patterns. Account history is referenced *only* for non-voice signals (timezone, activity hours, weekend rhythm).
4. **Voice-mismatch detection with source-weighted samples** — every AI draft scored against the available samples for that scenario type. Sources are weighted by signal quality: approval-edit-diffs (highest), client-edited starters (high), client-curated existing posts (high), imported external content (medium), AI-drafted starters not heavily edited (lowest, flagged for review). Below confidence threshold → routes to approval, never auto-sends. Client can add or import more samples anytime to refine.
5. **Account preservation > lead volume** — explicit in SLA. Defaults: **1–3 friend requests per WEEK per client** (not per day) in Assist mode. Autopilot raises this only after trust period.
6. **Curated engagement pool, not full graph** — AI never targets the client's full friend list. Pool is explicitly composed of: (a) existing friends the client tags as "business contacts" during onboarding, (b) external names/profiles the client manually adds (by name, FB URL, or search-and-confirm), (c) optionally, AI-surfaced warm-path *suggestions* (mutual friends of pool members, members of niche groups the client tagged business-relevant) which the client approves into the pool one-by-one before any outreach. Personal contacts (relatives, friends, neighbors, anyone not explicitly added) are out-of-scope.
7. **80/20 organic-to-outreach behavior mix** — sessions interleave organic feed scrolling, reactions on friends' posts, and comments on non-target content with outreach in 80/20 ratio.
8. **Conversation quality over volume** — multi-week relationship building (2–4 weeks). Value first (relevant article, thoughtful comment, curious question). Pitches only after lead-side signals indicate openness.
9. **No bulk operations ever** — every action individualized per lead using the client's voice model. No templates.
10. **Activity windows match the client's real rhythm** — timezone, work hours, weekend patterns extracted from historical activity. Random "quiet days" preserved.
11. **Mobile Playwright emulation + client-region IP** — mobile viewport + touch events + mobile request patterns; logged in from a residential IP matched to the client's region (long-term: local-relay desktop app for true home-IP).
12. **Mandatory kill switch + per-message approval in first 30 days** — every outbound action routes through Approval Inbox during trust-building. After 30 days of consistent approvals, low-stakes workflows can be promoted to Autopilot.
13. **Topic + hard-no guardrails from onboarding** — every client configures their own prohibitions, voice rules, hours, and hard-no list (competitors, ex-relationships, journalists, anyone they explicitly never want contacted). Niche is whatever the client says it is. The guardrail filter is generic; the rules are per-client. Constitutionally blocked at generation time.
14. **Client-controlled engagement intensity (tiered, with escalating risk warnings)** — Conservative / Balanced / Aggressive tiers per workflow type (friend requests, engagement reactions, comments, DMs). Each tier change in the dashboard surfaces a graduated warning describing the additional restriction/ban risk. An **absolute hard ceiling** is enforced regardless of tier (the slider can't be cranked beyond what we'll allow). Runtime caps live in the WAT layer — UI can narrow further but never widen past the hard ceiling.
15. **Mandatory mutual-friend gating on friend requests** — friend-request actions are constitutionally restricted to prospects with ≥1 mutual friend with the client. Cold prospects (matched only via shared groups, topic interaction, or AI-suggested warm path without mutual connections) are eligible for *pool addition* via client approval but **not** eligible for AI-drafted friend requests. This reduces ban risk dramatically — Meta's behavioral detection treats requests-to-strangers as the highest-signal spam indicator. Drives outreach toward Engage → Wait-for-Reciprocity → Friend-Request rather than Friend-Request-First. Engagement actions (comments, reactions) on cold-but-relevant prospects are still allowed within their existing-public-content surface.
16. **AI-disclosure posture (client-configurable)** — per-client toggle for AI-assistance disclosure on outbound messages. **Default: off** (matches industry practice of treating AI drafts as the client's own approved messages, consistent with Pillar 2 of the liability waiver where the client is the responsible publisher). **Available: on**, in two modes: (a) subtle footer ("Sent via [client name]'s assistant — drafted with AI, approved by [client name]") appended to DM threads; (b) explicit opener at the start of a thread ("Hi! Quick note: I use an AI assistant to help manage my outreach. I read and approve every message — this one's from me. Let me know if you'd rather not message this way."). Surfaces this choice during onboarding with clear language about FTC/state-AI-disclosure rules for regulated jurisdictions (CA, NY, IL, EU). Disclosure mode is logged with the Legal Acknowledgements module so the client's choice is auditable.
17. **Adaptive Policy Compliance** — the agent's runtime limits, guardrails, and behaviors are not static config but are continuously read from a versioned **Policy Knowledge Base** maintained by the SaaS operator. Sources: Meta Transparency Center diffs, Messenger Platform / Pages / Marketing API changelogs, FB Help Center articles, FTC AI guidance, state-AI laws, EU AI Act, community detection intelligence. **Curation is hybrid**: AI agent does first-pass diff detection + summary; SaaS operator reviews + approves before publish. When a new KB entry lands with `recommended_runtime_changes`: **runtime adapts automatically in both modes** (Assist + Autopilot), with a 7-day taper for non-emergency reductions or immediate for emergency-flagged changes; **client is always informed** via Critical-severity notification (full-screen modal at next login, required acknowledgment, logged to audit trail). Three notification severity levels: `info` (dashboard inbox + weekly digest), `advisory` (banner + email, one-click acknowledge), `critical` (login modal, required acknowledgment). Per-client filtering: clients only see updates whose `affected_workflows` overlap their workflows and whose `affected_niches` include theirs.
18. **Account Signal Watcher (asymmetric Assist vs Autopilot handling)** — passive monitoring during every browser session for warning signals on the client's *own* account: friend-request blocks, action rate-limits, "removed your post" alerts, login challenges / unfamiliar-device prompts, sudden engagement drop on the client's posts (shadow-ban indicator), server-side throttling. Detection patterns trigger asymmetric responses by mode: **Assist mode** → critical notification + recommended action (e.g., "Pause friend requests for 14 days?") + client decides; **Autopilot mode** → immediate intensity tier reduction (50% for 14 days) + notification *after*. Multiple clustered warnings → flip account to manual-only mode in any mode, require client review before resuming. All signal events logged to Account Health UI; trends visible to client.

### Intensity tier defaults (per workflow type)

| Tier | Friend requests/wk | Engagement actions/day | Comments/day | New DM threads/wk | Warning shown when selecting |
|---|---|---|---|---|---|
| **Conservative** (default) | 1–3 | 5–10 | 1–3 | 1–2 | None |
| **Balanced** | 3–7 | 10–20 | 3–7 | 2–4 | "Moderate increase in restriction risk. Recommended only after a clean Conservative period." |
| **Aggressive** | 7–15 | 20–35 | 7–12 | 4–7 | "Significant increase in restriction/ban risk. Account preservation degrades. Recommended only for clients who explicitly accept account loss as a possibility." |
| **(Hard ceiling)** | 15 | 35 | 12 | 7 | Absolute — runtime rejects anything above this regardless of UI state |

Tier changes are logged in the audit trail. Switching from Conservative to Aggressive requires re-acknowledgement of the liability waiver each time.

---

## 4. Architecture Overview

### Three-layer system

```
┌──────────────────────────────────────────────────────────────────┐
│  LAYER 1 — SAAS SHELL (multi-tenant, customer-facing)            │
│                                                                  │
│  Next.js (App Router, React Flow) ←→ NestJS API ←→ Postgres+RLS  │
│         ↑                              ↓                         │
│         │                          BullMQ (Node-side jobs)       │
│         │                              ↓                         │
│         │                          Redis ─── Streams ──┐         │
│  Customer browsers                Stripe, GHL OAuth     │         │
│                                                        │         │
└────────────────────────────────────────────────────────│─────────┘
                                                        │
┌────────────────────────────────────────────────────────│─────────┐
│  LAYER 2 — WAT RUNTIME (Python automation engine)      ↓         │
│                                                                  │
│  Python consumer-group workers (workflows/ + tools/)             │
│       │           │              │              │                │
│       ↓           ↓              ↓              ↓                │
│  Voice Sample  Voice Model  Engagement    Conversation           │
│  Engine        Store        Pool Mgr       Quality Engine        │
│       │           │              │              │                │
│       └───────────┴──────────────┴──────────────┘                │
│                          ↓                                       │
│              Behavior Mixer (80/20 scheduler)                    │
│                          ↓                                       │
│        BrowserlessSession / LocalPlaywrightSession               │
│         (Playwright over CDP, mobile, stealth)                   │
│                          ↓                                       │
│        Browserless Docker (self-hosted browser fleet)            │
│                                                                  │
└────────────────────────────│─────────────────────────────────────┘
                             ↓
┌────────────────────────────│─────────────────────────────────────┐
│  LAYER 3 — EXTERNAL SURFACES                                     │
│                                                                  │
│  facebook.com  ←  Residential proxy (client-region)              │
│  OpenAI / Claude API                                             │
│  CAPTCHA solver (2Captcha / Anti-Captcha)                        │
│  GHL v2 API                                                      │
│  Stripe API                                                      │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Cross-language bridge: Redis Streams + HMAC HTTP callback

- **NestJS → Python**: Nest publishes jobs to `stream:wat:{workflow_name}` with `{tenant_id, client_id, fb_account_id, workflow, inputs, idempotency_key}`. Python `wat-workers` consumer group claims them.
- **Python → NestJS**: HTTP callback `POST /internal/jobs/:id/result` with HMAC-signed service token.
- **Why not BullMQ across the seam**: `bullmq-python` is a community polyfill. Redis Streams is a first-class protocol both runtimes speak natively. BullMQ stays in place for pure-Node work (Stripe webhooks, email, GHL sync).

### Multi-tenancy: row-level with Postgres RLS

- Every tenant-scoped table has a `tenant_id` column with RLS policies enforcing isolation.
- Middleware sets `SET LOCAL app.current_tenant = $1` per request.
- Encrypted-at-rest data (FB session cookies, GHL tokens, voice models) uses `pgcrypto` keyed by a KMS-derived per-tenant DEK.

---

## 5. Component Catalog

### Layer 1 — SaaS Shell (NestJS / Next.js)

| Component | Location | Purpose |
|---|---|---|
| **Auth & Tenancy** | `apps/api/src/modules/tenants/` | Tenant + user entities, RLS context middleware, Clerk or NextAuth integration |
| **Billing** | `apps/api/src/modules/billing/` | Stripe subscription mgmt, plan limits, usage metering |
| **Account Connector** | `apps/api/src/modules/account-connector/` | Browser-flow session capture, encrypted cookie storage, revocation, reconnect flow |
| **Approval Inbox API** | `apps/api/src/modules/approval-inbox/` | Queue of AI-drafted actions awaiting client review; approve/edit/reject endpoints; captures edit diffs and forwards to Edit-Diff Capturer as voice signals |
| **Source Import API** | `apps/api/src/modules/source-import/` | Endpoints for FB Business Page selection, timeline-post picking, external URL ingestion (blog/LinkedIn/newsletter), opt-in DM thread selection; orchestrates the Source Importer in the WAT runtime |
| **JIT Sample Collector API** | `apps/api/src/modules/jit-samples/` | Triggered when a workflow needs to draft in a scenario with insufficient samples; prompts client via dashboard notification + collects 2–3 samples inline before the draft runs |
| **Mode Manager** | `apps/api/src/modules/mode-manager/` | Per-workflow Assist/Autopilot toggle; 30-day trust scoring; opt-in gating. Distinct from Workflow Toggle Panel: Mode Manager controls *how* an enabled workflow runs (Assist vs Autopilot); Workflow Toggle controls *whether* a workflow runs at all |
| **Workflow Toggle Panel** | `apps/api/src/modules/workflow-toggles/` | Granular per-workflow enable/disable: Lead Discovery, Friend Requests, Engagement (comments + reactions), DM Outreach, Lead Qualification (scoring). Default at activation: all on. Changes take effect at next scheduled session (no in-flight disruption). State persisted per Client; runtime reads on every session start |
| **Activation Manager** | `apps/api/src/modules/activation/` | Handles the explicit `awaiting_activation` → `assist_mode` transition triggered by client click on "Activate Agent" at end of onboarding; records timestamp + acknowledgment; computes first-scheduled-session ETA based on client activity windows and surfaces it on the confirmation screen |
| **Agent Status Service** | `apps/api/src/modules/agent-status/` | Computes the live agent status from underlying state: FBAccount.state + KillSwitchState + current session activity + pending Approval Inbox items + last AccountSignalEvent + activity-window time check. Exposes a single status enum + descriptor to the frontend. Refresh via WebSocket or polling |
| **Intensity Configurator** | `apps/api/src/modules/intensity/` | Per-workflow tier setting (Conservative/Balanced/Aggressive); graduated warning copy; liability re-acknowledgement on tier escalation; audit log of changes |
| **Legal Acknowledgements** | `apps/api/src/modules/legal/` | TOS / liability waiver versioning, acceptance records (timestamped, IP, user agent), required at signup + account connect + each intensity escalation |
| **Kill Switch** | `apps/api/src/modules/kill-switch/` | One-click pause-everything per client; broadcasts pause event to WAT runtime |
| **GHL Integration** | `apps/api/src/modules/ghl/` | Marketplace App OAuth, sub-account provisioning, contact + custom-field sync, conversation transcript push |
| **WAT Bridge** | `apps/api/src/modules/wat-bridge/` | Redis Streams producer; HMAC-signed callback receiver |
| **FB Webhook Receiver** | `apps/api/src/modules/fb-events/` | Catches checkpoint/restriction events surfaced by the WAT runtime |
| **Visual Builder Backend** | `apps/api/src/modules/workflow-builder/` | CRUD on saved graphs; node registry with versioning (`node_type@v1`) |
| **Onboarding UI** | `apps/web/src/app/(dashboard)/onboarding/` | Connect-account flow + questionnaire |
| **Approval Inbox UI** | `apps/web/src/app/(dashboard)/inbox/` | Primary client surface — review/edit/approve drafts |
| **Voice Samples UI** | `apps/web/src/app/(dashboard)/voice-samples/` | Browse/edit/add samples by scenario; filter by source (edited starters, imported posts, edit diffs, etc.); show voice-model confidence per scenario; trigger re-training when samples added |
| **Source Import UI** | `apps/web/src/app/(dashboard)/source-import/` | "Use my FB Business Page" toggle; timeline-post picker with search/filter; URL paste-in for blog/LinkedIn/newsletter; opt-in DM-thread selector with explicit consent flow |
| **JIT Sample Prompt UI** | `apps/web/src/components/jit-sample-modal/` | Inline modal that surfaces when a workflow needs a scenario the AI hasn't seen yet ("Give me 2–3 quick samples of how you'd write a scheduling message — takes 2 min"); blocking until samples provided |
| **Engagement Pool UI** | `apps/web/src/app/(dashboard)/pool/` | Manage pool: tag friends, add external contacts, review/approve warm-path suggestions, pause/exclude members |
| **Account Health UI** | `apps/web/src/app/(dashboard)/account-health/` | Connection status, restriction alerts, kill switch (also in global header) |
| **Agent Status Indicator** | `apps/web/src/components/agent-status-pill/` | Always-visible header pill showing live agent status: `Active` (in session) / `Idle` (in window, no work) / `Awaiting Approval` (drafts pending) / `Outside Window` (off-hours) / `Paused` (kill switch) / `Warning` (signal detected) / `Restricted` (FB blocked actions). Click expands to detail panel showing next scheduled session, recent activity log, pending approvals count |
| **Activation Confirmation UI** | `apps/web/src/app/(dashboard)/onboarding/activate/` | Final onboarding screen. Shows summary of configured settings + first-scheduled-session ETA + a single "Activate Agent" button. Required click before state flips to `assist_mode`. Includes explicit messaging: "Your agent will start working during your active hours ([client's window]). First draft will appear in your Approval Inbox within ~24 hours." |
| **Workflow Toggle UI** | `apps/web/src/app/(dashboard)/workflows/` | Granular per-workflow on/off panel: Lead Discovery, Friend Requests, Engagement, DM Outreach, Lead Qualification. Each shows current status (running / idle / disabled) + per-workflow stats. Toggle changes apply at next session start (visible "Will take effect: [time]" copy) |
| **Intensity UI** | `apps/web/src/app/(dashboard)/intensity/` | Per-workflow tier slider with live warning copy; current limits displayed; "what changes if I move this" preview |
| **AI Disclosure UI** | `apps/web/src/app/(dashboard)/disclosure/` | Per-client toggle for AI-assistance disclosure (off / footer / explicit-opener); preview of how disclosure copy appears in real messages; surfaces legal-context note about FTC/state AI disclosure rules; change logged via Legal Acknowledgements |
| **Niche Risk Banner** | `apps/web/src/components/niche-risk-banner/` | Persistent dashboard banner shown only for clients in `heightened` or `regulated` niches: explains why their niche faces stricter defaults; links to "what guardrails apply" detail page |
| **Policy Intelligence API** | `apps/api/src/modules/policy-intel/` | Policy KB CRUD; manual review workflow for AI-drafted entries; publish/unpublish controls; effective-date scheduling. Read-side endpoint exposes current effective KB to WAT runtime |
| **Policy Briefing API** | `apps/api/src/modules/policy-briefing/` | Per-client filter logic (`affected_workflows` ∩ client workflows + `affected_niches` ∩ client niche); notification dispatch to inbox / email / login modal; acknowledgment recording |
| **Account Signal API** | `apps/api/src/modules/account-signals/` | Receives signal events from WAT runtime watcher; per-mode handler (Assist asks first, Autopilot auto-reduces); intensity-tier override broadcast |
| **Policy Updates UI** | `apps/web/src/app/(dashboard)/policy-updates/` | Inbox of all policy notifications filtered to the client; severity badges; acknowledgment flow; archive |
| **Critical Policy Modal** | `apps/web/src/components/policy-modal/` | Full-screen modal triggered at next login for `critical`-severity notifications; describes change, runtime impact, effective date; required acknowledgment before dashboard access |
| **Account Health Signals view** | `apps/web/src/app/(dashboard)/account-health/signals/` | Timeline of detected account-signal events; for Assist clients: pending recommended actions awaiting decision; for Autopilot clients: visible record of auto-reductions taken |
| **Visual Builder UI** | `apps/web/src/components/flow-canvas/` | React Flow editor; node palette; save/load per tenant |
| **Shared Workflow Schema** | `packages/workflow-schema/` | TS + JSON Schema for graph + node contracts; shared by FE and BE |

### Layer 2 — WAT Runtime (Python)

| Component | Location | Purpose |
|---|---|---|
| **Worker entry** | `services/wat-runtime/main.py` | Redis Streams consumer-group worker; dispatch by `workflow` name |
| **Voice Sample Engine** | `services/wat-runtime/voice/sample_engine.py` | Manages multi-source samples by scenario_type; supports AI-drafted starter generation (using questionnaire as input) for client editing; just-in-time sample collection per scenario before first use; incremental additions; source-weighted storage |
| **Source Importer** | `services/wat-runtime/voice/source_importer.py` | Ingests client-curated voice sources: FB Business Page posts, hand-picked timeline posts, external URLs (blog/LinkedIn/newsletter), opt-in DM threads. Tags each ingested sample with its source for weighting |
| **Edit-Diff Capturer** | `services/wat-runtime/voice/edit_diff_capturer.py` | Hooks into the Approval Inbox: when client edits an AI draft before approving, the diff is captured as a high-signal voice sample tagged `approval_edit_diff`. Feeds back into Voice Model continuously |
| **Voice Model Store** | `services/wat-runtime/voice/model_store.py` | Per-client voice fingerprint built from weighted multi-source samples (vocabulary, sentence patterns, emoji habits, scenario-specific tones); CRUD + retrieval; versioned so additions don't silently override; approval-edit-diffs override older samples on conflict |
| **Voice-Mismatch Detector** | `services/wat-runtime/voice/mismatch_detector.py` | Scores AI drafts against the scenario's source-weighted sample set; blocks generation entirely if scenario has < 2 samples (forces just-in-time collection); below threshold → route to Approval Inbox |
| **Activity Profiler** | `services/wat-runtime/profile/activity.py` | Reads account history *only* for non-voice signals — timezone, active hours, weekend rhythm. Never reads post/comment content for voice |
| **Engagement Pool Manager** | `services/wat-runtime/pool/manager.py` | Curated pool CRUD: tagged friends, manually added contacts, AI-suggested warm-path additions pending client approval. Outreach workflows can only target pool members; non-members are constitutionally excluded |
| **Warm-Path Suggester** | `services/wat-runtime/pool/warm_path_suggester.py` | Surfaces *suggestions* (mutual friends of pool members, niche-group members) for client review. Suggestions never enter outreach until client approves them into the pool. Each suggestion is tagged with `mutual_friend_count` — friend-request workflows enforce `mutual_friend_count >= 1` as a hard runtime gate (rejected actions are logged, not silently dropped) |
| **Friend-Request Gate** | `services/wat-runtime/pool/friend_request_gate.py` | Constitutional check before any `send_friend_request` workflow runs: prospect must be in pool AND have `mutual_friend_count >= 1`. Cold-but-pool members (groups, topic interest, manual add without mutual friends) can receive engagement actions (comments, reactions on their public posts) but not friend requests. Tightening of principle #15 |
| **Niche-Risk Classifier** | `services/wat-runtime/guardrails/niche_classifier.py` | At onboarding, classifies client's niche into Meta's enforcement tiers: `standard`, `heightened` (finance, crypto, investment, "make money online", MLM, weight-loss, supplements, dating, gambling-adjacent, work-from-home), `regulated` (medical claims, legal advice). Heightened/regulated niches get extra-strict default Topic Guardrails + dashboard warning surface + reduced default intensity tier ceilings |
| **AI Disclosure Manager** | `services/wat-runtime/disclosure/manager.py` | Implements principle #16 — handles the per-client disclosure setting; injects appropriate disclosure copy into outbound messages when enabled; logs disclosure state per message to the audit trail for client legal compliance |
| **Policy KB Reader** | `services/wat-runtime/policy/kb_reader.py` | Runtime policy lookup: every workflow reads current effective Policy KB entries before executing (cached, refreshed every 5 min). Returns active `recommended_runtime_changes` for the requesting workflow + client niche. Implements the read side of principle #17 |
| **Adaptive Limits Engine** | `services/wat-runtime/policy/adaptive_limits.py` | Wraps the Intensity Enforcer: effective caps = min(client UI setting, niche-tier ceiling, current Policy KB recommendation, account-signal override). Handles 7-day taper math when caps reduce, immediate cuts for emergency-flagged KB entries. All transitions emit telemetry + client notifications |
| **Policy Diff Watcher** | `services/wat-runtime/policy/diff_watcher.py` | Scheduled background worker: weekly crawl of Meta Transparency Center, Messenger Platform changelogs, FB Help articles. Diff-detects changes, AI-summarizes what changed + likely impact, drafts a Policy KB entry for SaaS-operator review. Submits draft to Policy Intelligence API |
| **Account Signal Detector** | `services/wat-runtime/account_watcher/signal_detector.py` | Passive observer wrapped around every BrowserSession: inspects page content for known warning patterns (FB warning banners, "we've removed your post" notices, friend-request blocks, action-block dialogs, login challenges). Emits typed signal events to the Account Signal Action Dispatcher |
| **Account Signal Action Dispatcher** | `services/wat-runtime/account_watcher/action_dispatcher.py` | Implements principle #18 asymmetry: routes signals based on client's mode for the affected workflow. Assist mode → notify, await decision. Autopilot mode → reduce intensity tier 50% for 14 days, then notify. Clustered warnings → flip to manual-only regardless of mode |
| **Behavior Mixer** | `services/wat-runtime/behavior/mixer.py` | 80/20 organic-vs-outreach session scheduler; sized to client baseline |
| **Intensity Enforcer** | `services/wat-runtime/limits/intensity_enforcer.py` | Runtime cap enforcement per workflow type per client; rejects actions exceeding tier limits; absolute hard ceiling regardless of UI state; emits telemetry when caps are hit |
| **Conversation Quality Engine** | `services/wat-runtime/conversation/quality_engine.py` | State machine: `relationship_building` → `value_providing` → `soft_mention` → `sales_pitch`; escalates only on lead-side signals |
| **Topic Guardrail Filter** | `services/wat-runtime/guardrails/topic_filter.py` | Per-client prohibition checks driven by the onboarding questionnaire; niche-agnostic engine, client-supplied rules; constitutionally blocks risky drafts. Pulls niche-tier classification from Niche-Risk Classifier and applies extra-strict default rule sets for `heightened` / `regulated` niches (no outcome promises, no income claims, no medical/legal/financial advice, mandatory soft-language enforcement) on top of the client's own rules |
| **Browser Session** | `services/wat-runtime/browser/session.py` | `BrowserSession` interface with two day-one implementations: `LocalPlaywrightSession` (direct, for local dev) and `BrowserlessSession` (connects via CDP WebSocket to a self-hosted Browserless Docker instance — default for staging + production). Mobile emulation enabled by default in both. Environment variable `BROWSER_SESSION_IMPL` selects which is used |
| **Browserless Runtime** | docker-compose service (`browserless/browserless:latest`) | Self-hosted Browserless Docker container providing pooled headless Chromium fleet, WebSocket connection management, session warm pools, REST API, built-in metrics. Replaces hand-rolled browser pooling. Free / BSL-licensed. Avoids the TOS-chain risk of Browserless Cloud (we're not using their hosted service, just their software) |
| **Stealth + Cadence** | `services/wat-runtime/browser/stealth.py` | `playwright-extra` + stealth plugin; human-cadence helpers (`click_human`, `type_human`, `wait_human`) |
| **Proxy Provider** | `services/wat-runtime/proxy/provider.py` | `ProxyProvider` interface + concrete impl (Bright Data / Smartproxy / IPRoyal); client-region IP matching |
| **CAPTCHA Solver** | `services/wat-runtime/captcha/solver.py` | `CaptchaSolver` interface + 2Captcha / Anti-Captcha impl |
| **Workflows** | `services/wat-runtime/workflows/*.md` | Markdown SOPs per [CLAUDE.md](CLAUDE.md) WAT framework |
| **Tools** | `services/wat-runtime/tools/*.py` | Deterministic execution (FB actions, GHL calls, AI calls, scoring) |

### Layer 3 — External surfaces

- **facebook.com** via mobile Playwright through client-region residential proxy
- **OpenAI / Anthropic API** for calibration analysis + voice modeling + draft generation + scoring
- **2Captcha / Anti-Captcha** for reCAPTCHA / hCaptcha
- **GHL v2 API** via Marketplace App OAuth
- **Stripe API** for subscription billing

---

## 6. Data Model (key entities)

```
Tenant (RLS root)
  ├── User (1..N) — dashboard users for the tenant
  ├── Subscription — Stripe customer + plan + limits
  ├── GhlConnection — agency-level OAuth tokens + sub-account info
  └── Client (1..N) — each business using the SaaS
        ├── FBAccount (1..1) — encrypted cookies, proxy assignment, state
        ├── OnboardingProfile — niche, target audience, voice rules, hard-no list, pitch trigger, niche_risk_tier ∈ {standard, heightened, regulated}, ai_disclosure_mode ∈ {off, footer, explicit_opener}
        ├── VoiceSample (0..N) — sample tagged by scenario_type + source ∈ {edited_starter, curated_business_page, curated_timeline_post, imported_external_url, opt_in_dm_thread, jit_collected, approval_edit_diff} + weight (derived from source)
        ├── VoiceModel — fingerprint built from source-weighted VoiceSamples; versioned; approval-edit-diffs override older samples on conflict
        ├── ActivityProfile — timezone, active hours, weekend rhythm (history-derived, non-voice)
        ├── EngagementPool — the curated outreach scope
        │     └── PoolMember (0..N) — person record with source ∈ {friend_tagged, manually_added, suggestion_approved}, status ∈ {active, paused, excluded}
        ├── WarmPathSuggestion (0..N) — AI-surfaced suggestions awaiting client approval into pool
        ├── WorkflowGraph (0..N) — saved React Flow graphs
        ├── ModeConfig — per-workflow Assist/Autopilot toggle + trust score
        ├── WorkflowToggle (1..N, one per workflow_type) — workflow_type ∈ {lead_discovery, friend_requests, engagement, dm_outreach, lead_qualification}, enabled (bool), last_changed_at, last_changed_by
        ├── ActivationRecord — activated_at, activated_by_user, settings_snapshot_at_activation (for audit)
        ├── Prospect (0..N) — pool member currently in an outreach cycle
        │     └── Engagement (0..N) — interactions logged
        ├── ApprovalQueueItem (0..N) — AI drafts awaiting client review
        ├── ConversationThread (0..N) — Messenger transcripts
        ├── PolicyNotification (0..N) — KB entries filtered to this client; severity ∈ {info, advisory, critical}, delivered_at, ack_at
        ├── AccountSignalEvent (0..N) — detected warning signals from FB; type, severity, mode_at_time, response_taken ∈ {notify, auto_reduce_50pct_14d, flip_to_manual}, client_decision
        └── KillSwitchState — paused / active timestamp

Tenant-shared (not per-client):
  PolicyKBEntry — versioned policy knowledge entries; source_url, effective_date, affected_workflows[], affected_niches[], severity, recommended_runtime_changes (JSON), ai_draft_summary, operator_approved_by, published_at, emergency_flag
```

FBAccount.state machine: `unconnected` → `onboarding` (questionnaire + sample collection + pool curation) → **`awaiting_activation`** (onboarding complete; client has NOT yet clicked "Activate Agent") → `assist_mode` (client clicked Activate; agent now scheduling sessions per activity windows) → `autopilot_eligible` (per workflow, after 30 days) → `paused` (kill switch) → `disconnected`. Restriction/checkpoint states branch off any active state. **Reactivation from `paused` requires re-acknowledging current settings** (settings may have changed via Adaptive Policy Compliance during pause).

---

## 7. MVP Phasing

Each phase is gated. Don't start the next until the prior demos end-to-end.

### Phase 1 — Foundation *(no FB / GHL / proxy credentials required)*
- Monorepo (Turborepo): `apps/web`, `apps/api`, `services/wat-runtime`, `packages/workflow-schema`, `packages/ui`.
- Postgres + Prisma with RLS policies; baseline `tenant`, `user`, `audit_log`, `subscription` tables.
- Redis (BullMQ + Streams), Stripe test mode, auth (Clerk or NextAuth), Dockerfile per service.
- **`docker-compose.yml` includes**: Postgres, Redis, NestJS api, Python WAT runtime, **Browserless self-hosted Docker** (`browserless/browserless:latest` exposing WebSocket on port 3000) — so the production browser runtime is identical to local dev from day one.
- Skeleton dashboard with the spec's control surface stubbed: start/stop, daily limits, engagement frequency, message templates, AI tone, target niche.

**Gate**: `docker compose up` brings everything online including Browserless. Tenant signup → dashboard → Stripe test subscription works. RLS verified by failed cross-tenant query. Browserless health endpoint responds.

### Phase 2 — WAT bridge
- Redis Streams contract (`stream:wat:*`, callback API, idempotency keys).
- Python consumer-group worker scaffold.
- One example workflow (`echo`) proving the round trip.
- HMAC service-token auth on the callback endpoint.

**Gate**: NestJS triggers `echo` with `{message:"hello"}` → Python receives over Streams → callback → result `{echoed:"hello"}` lands in Postgres under correct tenant.

### Phase 3 — Visual builder shell
- React Flow canvas, node palette, save/load per tenant.
- Graph JSON schema in `packages/workflow-schema`; node registry with versioning.
- No execution wired yet.

**Gate**: Tenant builds, saves, reloads multi-node graph. Cross-tenant isolation verified.

### Phase 4 — Account connection + low-friction hybrid onboarding *(needs 1 test FB account)*
Target onboarding time: **~20–25 minutes** (vs ~60 min for a samples-from-scratch approach).

- Account Connector browser-flow session capture; encrypted cookie storage; reconnect flow.
- **Four-part onboarding UI + API**:
  1. **Questionnaire** (~5–7 min) — niche, target audience, voice rules, topic boundaries, hard-no list, pitch triggers.
  2. **Source import** (~5 min) — client-curated only:
     - "Use my FB Business Page" one-click ingest (if client has one).
     - Timeline-post picker — client browses own posts, picks 5–10 that "represent how I want to sound professionally."
     - External URL paste — blog, LinkedIn About, newsletter archive, podcast notes, sales page (whatever the client has).
     - Opt-in DM thread selector — client picks 2–3 historical professional threads with explicit consent.
     - All ingested samples are tagged with their `source` for downstream weighting.
  3. **Critical-scenario samples** (~8–10 min) — for the 3 scenarios that gate Assist-mode activation (cold comment on prospect's post, DM opener, friend-request note):
     - AI generates 3 starter drafts per scenario using the questionnaire as input.
     - Client *edits* each draft to match their voice.
     - Edited starters are stored as `source = edited_starter`.
     - Other 6 scenarios are NOT collected here — they're deferred to JIT collection.
  4. **Engagement pool curation** (~3–5 min) — tag business-relevant friends (with bulk-select + search), manually add external contacts by name / FB URL / search-and-confirm, tag business-relevant groups for later warm-path suggestions.
  5. **Activation confirmation** (~1 min) — summary screen reviewing all configured settings (niche, voice rules, intensity tier, engagement pool size, workflow toggles all-on by default, AI disclosure mode, activity windows extracted from history); first-scheduled-session ETA shown; required click on "Activate Agent" button transitions FBAccount.state from `awaiting_activation` → `assist_mode`. The click is logged as an ActivationRecord with a snapshot of settings at activation (audit trail).
- **Voice Sample Engine** stores all sources with `source` + `weight` tags; **Voice Model Store** builds the fingerprint from weighted multi-source data.
- **Source Importer** handles the various ingestion paths.
- **Activity Profiler** reads account history *only* for non-voice signals (timezone, hours, weekend rhythm).
- **Engagement Pool Manager** initializes the pool from the curation step.
- **JIT Sample Collector** scaffolded — wired in Phase 5 when workflows actually need new scenarios.
- **Edit-Diff Capturer** scaffolded — wired in Phase 5 with the Approval Inbox.
- **`BrowserlessSession`** wired against the docker-compose Browserless instance (production default). `LocalPlaywrightSession` available as fallback for local debugging. Both use mobile emulation + stealth + client-region residential proxy.
- FBAccount state machine wired; Kill Switch operational.

**Gate**: Connect test FB account via session capture (no password stored). Complete the 5-part onboarding (questionnaire + source import + edited starters + pool curation + activation confirmation) in under 25 min on the test account. Voice Model is initialized with samples from at least 3 source types. Engagement Pool initialized. Account moves `unconnected` → `onboarding` → `awaiting_activation`. Click on "Activate Agent" transitions to `assist_mode` with ActivationRecord logged. Agent Status Indicator shows live status. Workflow Toggle Panel shows all 5 workflow types enabled by default. Kill switch verifiably halts all activity and returns Status Indicator to `Paused`.

### Phase 5 — Pool-scoped outreach in Assist mode + continuous voice refinement
- WAT workflows: `surface_warm_path_suggestions` (suggests new pool members for client review), `draft_friend_request_note`, `draft_engagement_action`, `draft_dm_opener`, `draft_dm_followup`.
- Engagement Pool Manager enforces: every outreach action targets a pool member; non-pool people are constitutionally rejected.
- Warm-Path Suggester surfaces *suggestions* (mutual friends of pool members, members of business-tagged groups) — these go to a "Suggested Additions" queue, NOT directly into outreach. Client approves into pool first.
- Voice Sample Engine + Voice Model + Voice-Mismatch Detector + Topic Guardrail Filter all wired into drafting.
- **JIT Sample Collector activated**: when a workflow needs to draft in a scenario with < 2 samples (e.g., scheduling message, objection response), the inline JIT modal blocks the workflow, prompts the client for 2–3 quick samples, then proceeds. Sample is tagged `source = jit_collected`.
- **Edit-Diff Capturer wired into Approval Inbox**: every client edit on an AI draft is captured as a `source = approval_edit_diff` sample with high weight, fed back into the Voice Model continuously.
- All drafts route to Approval Inbox. Runtime cap: 1–3 friend requests/week.
- Approval Inbox UI (primary client surface) — review/edit/approve drafts; also handles "approve suggestion → add to pool" actions; edits flow back into voice refinement automatically.
- CAPTCHA solver tested end-to-end.

**Gate**: Visual builder runs "surface warm-path suggestions → client approves into pool → draft outreach to approved pool members." Suggestions never bypass the client. Drafts sound like the test client's samples for that scenario. When a workflow hits a scenario without samples (e.g., scheduling), JIT modal triggers and collects samples inline before drafting. Client edits in the Approval Inbox visibly improve the next draft for the same scenario (Edit-Diff Capturer working). Approved actions execute via Playwright at human cadence.

### Phase 6 — Multi-week engagement + Mode Manager + GHL sync
- Stretched engagement workflow (2–4 weeks): drafted reactions + individualized comments scheduled across weeks, randomized within client's activity rhythm.
- Conversation Quality Engine — state machine progresses on lead-side signals only.
- Mode Manager — tracks 30-day approval rate; surfaces Autopilot opt-in for low-stakes workflows after threshold.
- GHL: Marketplace App OAuth, sub-account provisioning, contact + custom-field sync, conversation transcript push, pipeline advancement on milestones.
- Booked-lead handoff: GHL appointment created → client takes over in GHL.

**Gate**: End-to-end on test account: warm prospect found → request note drafted + approved + sent → acceptance polled → 2–4 week engagement scheduled with all drafts going to inbox → DM thread initiated after lead signal → booking confirmed → lead + full transcript in tenant's GHL sub-account with pipeline advanced.

---

## 8. Risks & Mitigations

| # | Risk | Mitigation |
|---|---|---|
| 1 | **FB Platform ToS violation is permanent baseline** | Mitigate via business posture (shell LLC, closed-channel distribution, no public scale-boasting, no VC), not architecture |
| 2 | **Per-incident stakes are HIGH (real account)** | "Account preservation > lead volume" written into SLA; conservative defaults; explicit onboarding language about restriction risk |
| 3 | **Cookie store breach = session compromise** | Envelope encryption with per-tenant DEKs from KMS; strict access logging; cookies rotate every session; auto-revoke on suspicious activity; never store passwords |
| 4 | **Voice mismatch / contamination from personal patterns** | Voice model trained only on client-provided intentional samples (NOT on passive history that mixes personal + professional). Voice-Mismatch Detector scores drafts against scenario-matched samples. Client can add/edit samples anytime to refine. 30-day mandatory approval period. Topic Guardrail Filter blocks niche-risky claims |
| 4b | **Personal contacts surfaced as prospects** | Engagement Pool is curated and finite — only contacts the client explicitly tagged or added. Full friend list is never the targeting surface. Warm-path expansion produces suggestions, never auto-targets |
| 5 | **Client-side regulatory exposure + Meta's "Unacceptable Business Practices" enforcement varies by niche** — health, finance, legal advice, crypto, MLM, weight-loss, "make money online", work-from-home, dating, gambling-adjacent all face heightened scrutiny and are now the #1 trigger for account restrictions in 2025. Meta's enforcement applies not just to ads but to URLs and Facebook profile content itself | Niche-Risk Classifier (see §5) classifies client at onboarding into `standard` / `heightened` / `regulated` tiers. Heightened/regulated niches get extra-strict default Topic Guardrail rules (no outcome promises, no income claims, no medical/legal/financial advice), reduced default intensity tier ceilings, and a prominent dashboard warning that their niche is in a heightened-enforcement category. Client cannot disable the niche-tier defaults; they can only narrow them further |
| 6 | **CAPTCHA solvers don't handle FB security checkpoints** | Checkpoint → flip account to `checkpoint` state → pause workflows → dashboard alert → frictionless Reconnect flow |
| 7 | **Datacenter IPs flag instantly** | Always client-region residential proxy; long-term: optional local-relay desktop app for true home-IP |
| 8 | **AI cost runaway per tenant** | Token metering at gateway; monthly caps per plan; usage surfaced in dashboard |
| 9 | **Stealth-stack public, FB ML adapts — and Meta's 2026 enforcement is materially harsher than 2024's** | Meta scaled AI-powered detection across 2025–2026: removed 159M scam ads in 2025; 47 new ad-policy rules in 2026; advertiser verification expanding to 90% by end of 2026; "Unacceptable Business Practices" is now the #1 reason for account restrictions. Mitigation: **quarterly stealth-stack reviews** during first 18 months (not annual); track Meta Transparency Center enforcement reports; budget for accelerated detection arms race; expect per-account ban rates at the *upper* end of the 5–15% range in 2026 vs the original 2024 estimate |
| 10 | **Visual builder ↔ runtime drift** | Versioned node registry (`node_type@v1`); store version in each saved graph node |
| 11 | **Safety bypass via UI** | All caps + mode restrictions + guardrails enforced in WAT runtime, never UI. UI can narrow further, never widen |
| 12 | **GHL agency suspension** | Conservative behavior profile minimizes upstream complaints; TOS chain documented; data export contingency |
| 13 | **Liability for AI-sent messages + account loss** | See §10 (Legal Posture & Liability Waiver): explicit liability waiver required at signup + account connect + every intensity tier escalation; TOS makes the client the responsible publisher; provider liability capped at fees paid in preceding 3 months; indemnification by client for downstream claims; counsel-drafted before launch |
| 14 | **Stale policy assumptions — runtime config drifts away from current Meta rules** | Adaptive Policy Compliance (principle #17): versioned Policy Knowledge Base maintained by SaaS operator with hybrid AI-first-pass + human-review curation; runtime reads current effective KB before every workflow; auto-adapts limits + guardrails in both Assist and Autopilot modes (with 7-day taper for non-emergency); clients always notified at appropriate severity. Policy Diff Watcher monitors Meta Transparency Center weekly. Mitigates the #1 long-term risk of any static-config compliance system |
| 15 | **Client unaware their account is approaching restriction** | Account Signal Watcher (principle #18): passive observation during every browser session; detects FB warning banners, action blocks, login challenges, shadow-ban indicators; asymmetric mode handling (Assist asks first, Autopilot auto-reduces 50% for 14 days then notifies); clustered warnings flip account to manual-only review regardless of mode; all events visible in Account Health Signals view |

---

## 9. Business Posture

To bias the 3-year survival math toward the top of the 90–95% range:

- **Shell LLC** separate from any other business identity; no founder name in public-facing materials.
- **Closed-channel distribution** — agency referrals, paid masterminds, private Slack/Discord. No public SEO, no press, no LinkedIn boasting.
- **No VC funding** — investor-driven growth forces visibility that triggers enforcement.
- **Exit plan from day one** — customer data export, GHL-side migration, TOS language warning about restrictions.
- **GHL is the durable asset** — if the FB side dies, GHL still holds the leads. Build with the assumption that's where the value compounds.
- **Annual stealth-stack refresh** budgeted as a line item.

---

## 10. Legal Posture & Liability Waiver

The product operates against a platform whose Terms of Service prohibit automated access. The client is the one accepting that risk; the SaaS provides tooling and explicit informed-consent surfaces. The legal posture has three pillars:

### Pillar 1 — Informed consent at every escalation gate

Acceptance of the liability waiver is required at three moments, each producing a timestamped + IP-stamped + user-agent-stamped audit record stored by the Legal Acknowledgements module:

1. **Signup** — initial TOS acceptance, includes the full liability waiver.
2. **Account Connect** — re-acknowledged at the moment the client connects their FB account (so they cannot claim they did not understand the specific account they were putting at risk).
3. **Intensity tier escalation** — re-acknowledged each time the client moves a workflow tier upward (Conservative → Balanced, or Balanced → Aggressive). The acknowledgment text mirrors the current-tier risk profile.

### Pillar 2 — Liability waiver core provisions (to be drafted with counsel)

The TOS must state explicitly, in plain language the client cannot miss:

- **No guarantees about account safety.** Facebook may restrict, suspend, or permanently ban the client's account at any time, for any reason, including reasons related to this Service. The Provider makes no warranty that account restriction will not occur.
- **The Client is responsible for content sent under their name.** The AI is a tool the Client directs; the messages, comments, and engagement executed via the Service are the Client's own actions, sent under the Client's identity, with the Client's knowledge and consent. The Provider is not the publisher or author.
- **The Client acknowledges the Service involves automation of their Facebook account in ways that may violate Facebook's Platform Terms.** The Client accepts this risk knowingly and voluntarily.
- **No liability for account loss, data loss, lost revenue, lost relationships, or reputational harm.** To the maximum extent permitted by law, the Provider's total liability is limited to fees paid by the Client in the preceding three months.
- **No professional advice.** The Service does not provide legal, medical, financial, or regulatory advice. The Client is solely responsible for compliance with laws applicable to their niche, claims, and target audience.
- **Indemnification.** The Client indemnifies the Provider against claims arising from the Client's use of the Service, including but not limited to claims from third parties contacted via the Service, regulatory actions related to the Client's niche, and any actions by Facebook against the Client's account.
- **Service may terminate at any time.** The Provider may discontinue the Service, in whole or in part, with reasonable notice. The Client's data export and migration path to GHL is the durable asset.
- **Arbitration / venue / governing law.** To be set per the Provider's jurisdiction by counsel.

### Pillar 3 — Operational transparency

- Account restriction risk warnings surface in-product at every escalation point, not buried in TOS.
- The Intensity Configurator UI shows the tier's risk level in plain language before the client clicks.
- The Account Health dashboard shows real-time risk indicators (restriction signals, recent caps hit, voice-mismatch flags) so the client is never surprised.
- Data export is one click; the client owns everything; on termination, GHL retains the durable lead data.

**Important caveat**: liability waivers are not absolute — courts in some jurisdictions limit what can be waived (e.g., gross negligence, willful misconduct, certain consumer-protection statutes). **The waiver language above is a planning sketch, not legal counsel.** Before launch, engage a SaaS-experienced attorney in your jurisdiction to draft the actual TOS, with specific attention to: enforceability of automation-related risk acknowledgments, indemnification scope, and arbitration clauses. Plan to budget $3–8k for proper TOS + Privacy Policy drafting.

---

## 11. First Punch List (when credentials land)

1. **Engage SaaS-experienced legal counsel** to draft the TOS, Privacy Policy, and Liability Waiver based on §10's planning sketch. Budget $3–8k. This is a launch blocker — the Account Connector flow requires the waiver to exist.
2. Use one of **your own real FB accounts** as test subject — eyes open, this account is the guinea pig.
3. Acquire **OpenAI or Anthropic API key** for calibration + voice modeling + drafting.
4. Acquire **GHL agency account + Marketplace App credentials**.
5. Acquire **residential proxy in your region** (Bright Data / Smartproxy / IPRoyal trial) for client-region IP matching tests.
6. Implement Account Connector browser session-capture flow; log in once, capture cookies, encrypt + store.
7. Walk through the 4-part low-friction onboarding on the test account (target ~25 min): questionnaire → source import (FB Business Page + 5–10 picked timeline posts + external URLs + opt-in DM threads) → AI-drafted starters for 3 critical scenarios + client edits → tag business-relevant friends + add external contacts to engagement pool.
8. Build first real workflow (`surface_warm_path_suggestions` → client approves into pool → `draft_friend_request_note`); verify drafts land in Approval Inbox sounding like the test client's sample style for that scenario. Trigger a scenario without samples (e.g., scheduling) to verify JIT Sample Collector blocks + collects inline. Edit a draft in the Approval Inbox and verify Edit-Diff Capturer logs the diff as a high-weight voice sample.
9. Run a single approved friend request → engagement cycle → DM end-to-end in Assist mode at Conservative tier; verify intensity caps enforced; verify pool-scope enforced (action rejected if target not in pool); verify zero unintended actions; verify transcript syncs to GHL.

---

## 12. Verification (per-phase gates summarized)

| Phase | Gate |
|---|---|
| 1 | `docker compose up` works; tenant signup + Stripe test subscription; RLS verified |
| 2 | `echo` workflow round-trips NestJS → Python → callback → Postgres |
| 3 | Tenant builds + saves + reloads multi-node React Flow graph; cross-tenant isolation verified |
| 4 | Test FB account connected via session capture; 4-part low-friction onboarding completed in under 25 min (questionnaire + source import + AI-drafted-starter editing for 3 critical scenarios + pool curation); Voice Model built from multi-source weighted samples; Engagement Pool initialized; kill switch verifiably halts activity |
| 5 | Warm-path suggestions surface for client review (not auto-targeted); approved pool members get drafts that sound like the test client's samples for the right scenario; JIT modal triggers on first use of an unseen scenario and blocks until samples are provided; Edit-Diff Capturer logs Approval-Inbox edits as voice signals visible in next draft; approved actions execute at human cadence |
| 6 | Full prospect-to-booking cycle on test account; transcripts in GHL sub-account; pipeline advanced |

---

## 13. Critical Files (representative)

Pattern repeats per workflow / per UI surface — listing one of each layer:

- [apps/api/src/modules/tenants/tenants.module.ts](apps/api/src/modules/tenants/tenants.module.ts)
- [apps/api/src/modules/account-connector/account-connector.service.ts](apps/api/src/modules/account-connector/account-connector.service.ts)
- [apps/api/src/modules/approval-inbox/approval-inbox.controller.ts](apps/api/src/modules/approval-inbox/approval-inbox.controller.ts)
- [apps/api/src/modules/mode-manager/mode-manager.service.ts](apps/api/src/modules/mode-manager/mode-manager.service.ts)
- [apps/api/src/modules/ghl/ghl.service.ts](apps/api/src/modules/ghl/ghl.service.ts)
- [apps/api/src/modules/wat-bridge/wat-bridge.service.ts](apps/api/src/modules/wat-bridge/wat-bridge.service.ts)
- [apps/web/src/app/(dashboard)/inbox/page.tsx](apps/web/src/app/(dashboard)/inbox/page.tsx)
- [apps/web/src/app/(dashboard)/onboarding/page.tsx](apps/web/src/app/(dashboard)/onboarding/page.tsx)
- [apps/web/src/app/(dashboard)/onboarding/activate/page.tsx](apps/web/src/app/(dashboard)/onboarding/activate/page.tsx)
- [apps/web/src/app/(dashboard)/workflows/page.tsx](apps/web/src/app/(dashboard)/workflows/page.tsx)
- [apps/web/src/components/agent-status-pill/index.tsx](apps/web/src/components/agent-status-pill/index.tsx)
- [apps/api/src/modules/activation/activation.service.ts](apps/api/src/modules/activation/activation.service.ts)
- [apps/api/src/modules/workflow-toggles/workflow-toggles.service.ts](apps/api/src/modules/workflow-toggles/workflow-toggles.service.ts)
- [apps/api/src/modules/agent-status/agent-status.service.ts](apps/api/src/modules/agent-status/agent-status.service.ts)
- [apps/web/src/components/flow-canvas/index.tsx](apps/web/src/components/flow-canvas/index.tsx)
- [services/wat-runtime/main.py](services/wat-runtime/main.py)
- [services/wat-runtime/voice/sample_engine.py](services/wat-runtime/voice/sample_engine.py)
- [services/wat-runtime/voice/source_importer.py](services/wat-runtime/voice/source_importer.py)
- [services/wat-runtime/voice/edit_diff_capturer.py](services/wat-runtime/voice/edit_diff_capturer.py)
- [services/wat-runtime/voice/mismatch_detector.py](services/wat-runtime/voice/mismatch_detector.py)
- [services/wat-runtime/pool/manager.py](services/wat-runtime/pool/manager.py)
- [services/wat-runtime/pool/warm_path_suggester.py](services/wat-runtime/pool/warm_path_suggester.py)
- [services/wat-runtime/pool/friend_request_gate.py](services/wat-runtime/pool/friend_request_gate.py)
- [services/wat-runtime/conversation/quality_engine.py](services/wat-runtime/conversation/quality_engine.py)
- [services/wat-runtime/guardrails/topic_filter.py](services/wat-runtime/guardrails/topic_filter.py)
- [services/wat-runtime/guardrails/niche_classifier.py](services/wat-runtime/guardrails/niche_classifier.py)
- [services/wat-runtime/disclosure/manager.py](services/wat-runtime/disclosure/manager.py)
- [services/wat-runtime/policy/kb_reader.py](services/wat-runtime/policy/kb_reader.py)
- [services/wat-runtime/policy/adaptive_limits.py](services/wat-runtime/policy/adaptive_limits.py)
- [services/wat-runtime/policy/diff_watcher.py](services/wat-runtime/policy/diff_watcher.py)
- [services/wat-runtime/account_watcher/signal_detector.py](services/wat-runtime/account_watcher/signal_detector.py)
- [services/wat-runtime/account_watcher/action_dispatcher.py](services/wat-runtime/account_watcher/action_dispatcher.py)
- [services/wat-runtime/browser/session.py](services/wat-runtime/browser/session.py)
- [services/wat-runtime/tools/](services/wat-runtime/tools/) — per-workflow Python tools
- [services/wat-runtime/workflows/](services/wat-runtime/workflows/) — markdown SOPs
- [packages/workflow-schema/src/index.ts](packages/workflow-schema/src/index.ts)
- [prisma/schema.prisma](prisma/schema.prisma)
- [docker-compose.yml](docker-compose.yml)

---

## 14. Trial & Pricing Economics *(placeholder — design TBD)*

A 7-day free trial is the intended go-to-market motion. The full trial architecture is deliberately deferred; this section captures the cost economics and the open design decisions to resolve before implementation.

### Cost per trial user (7-day window, Conservative tier defaults)

| Cost component | Per-trial cost (7 days) | Notes |
|---|---|---|
| LLM (Claude / OpenAI) | $2.00 – $5.00 | Onboarding calibration + ~30–50 drafted messages + voice-mismatch + topic-guardrail checks |
| Residential proxy (sticky IP for 7 days) | $2.50 – $3.50 | Biggest variable cost; allocated as a chunk for the period |
| Browser runtime (Browserless Docker) | $0.10 – $0.30 | Self-hosted compute on shared VM |
| CAPTCHA solver | ~$0 – $0.01 | Negligible at trial volume |
| GHL sub-account | $0 if mocked / $1–5 if real | **Recommendation: mock the GHL panel during trial, provision real sub-account only on conversion** — saves $1–5/trial and preserves GHL agency quota |
| Infrastructure (Postgres, Redis, NestJS) | $0.10 – $0.50 | Amortized fixed costs |
| Email / notifications | $0.05 | Welcome, sample-collection prompts, approval-inbox alerts |
| **Total per trial (whole 7 days)** | **$5 – $10 lean / $6 – $14 full features** | **~$0.71 – $2.00 / day equivalent** |

**Cost-scaling notes:** Proxy is a fixed chunk regardless of in-period activity. LLM front-loads in days 1–2 (onboarding + initial drafting), then tapers. Browser / CAPTCHA / infrastructure are mostly fixed per user. Extending trial 7 → 14 days raises total cost ~40–60%, not 2x.

### Illustrative unit economics

| Metric | Conservative | Optimistic |
|---|---|---|
| Trial signups / month | 100 | 200 |
| Trial cost (avg $8/trial) | $800 | $1,600 |
| Trial-to-paid conversion | 15% | 25% |
| Avg subscription | $147/mo | $297/mo |
| Net month-1 after trial costs | +$1,405 | +$13,250 |
| Effective CAC from trial | ~$53 | ~$32 |

Healthy unit economics even at conservative end — CAC is low for B2B SaaS at this price tier.

### Open design decisions (resolve before implementation)

1. **Card-on-file at signup?** Recommended — industry-standard, reduces trial abuse 3–5x.
2. **Trial usage caps** — what hard ceilings on friend requests / engagement reactions / drafted DMs / total AI drafts?
3. **GHL during trial** — mocked panel (recommended) vs real sub-account.
4. **Expectation-setting** — Conservative tier funnel is multi-week; 7 days won't yield booked appointments. Need a demo mode showing canned prospect drafts? Auto-extension on active engagement? Or just explicit messaging that "trial shows the system working, not the outcomes"?
5. **Runtime enforcement** — trial caps must live in the WAT layer (same pattern as Intensity Enforcer), not just UI.
6. **Conversion flow** — at trial end: auto-charge if card on file? Active upgrade prompt? Grace period?

### Components likely to add when finalized

- **Trial Manager** (`apps/api/src/modules/trial/`) — trial state, usage tracking, conversion handling
- **Trial Enforcer** (`services/wat-runtime/limits/trial_enforcer.py`) — runtime cap enforcement for trial accounts
- Mocked GHL panel UI variant — same dashboard, marked "Will sync on upgrade"
- Updates to **Billing**, **Account Connector** (gate FB connect on card-on-file), and **Onboarding UI**
