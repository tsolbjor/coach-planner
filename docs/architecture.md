# Architecture

_Last updated: 2026-11-29_

## Overview

A single-page React app with no backend. All state lives in the browser (localStorage); plans are shared by encoding them into a URL.

| Concern | Choice |
| --- | --- |
| UI | React 19, Tailwind CSS 4 |
| Routing | `react-router-dom` hash router |
| State | Zustand with `persist` middleware |
| Build | Vite 6, TypeScript, `vite-plugin-pwa` |
| Tests | Vitest |
| Sharing | `lz-string` compressed URL |

## Layout

```
src/
  main.tsx, App.tsx     Entry point and routes (/, /import, /plan/:id)
  pages/                Route-level screens: Home, Plan, Import, Help (modal)
  components/
    common/             Shared UI primitives (AppShell, Button, Card, ...)
    plan-modals/        Setup and players modals
    plan-view/          Timeline, SegmentEditor, PrintLayout (print-only view)
    roster/, setup/     Player rows/badges, substitution settings
  constants/            Sport presets (sizes, lineups, defaults)
  scheduler/            Pure rotation-planning logic (no React)
  store/                Zustand store of saved plans
  types/                Domain types: sport, player, match
  utils/                Share URLs, plan file export/import, slot intervals/transitions, pitch time
public/                 PWA icons
```

## Domain model (`src/types`)

- `SportConfig`: field size, position types, lineup slots, periods.
- `Player`: id, name, level, playable positions.
- `MatchPlan` / `TournamentPlan` (`SavedItem`): roster, config, user `pins`, `lockedSlots`, and the generated `slots`.
- `TimeSlot`: one interval; `gkId`, `fieldIds`, `benchIds`, absent ids, and a derived `positions` overlay (slot id to player id).

## Scheduler (`src/scheduler`)

`generatePlan(input)` in `index.ts` is the single entry point and is pure and deterministic. Pipeline:

1. `segmentBuilder`: split matches/periods into intervals from the bench stint length.
2. Input validation: invalid input returns a warning rather than throwing, keeping locked history.
3. `feasibility`: pre-checks that produce warnings.
4. `rotationSolver`: chooses keeper, field and bench per interval, balancing pitch time and honouring pins and bench/substitution limits.
5. `positionOverlay`: assigns players to specific lineup slots using `maxMatch` (bipartite matching).
6. Assemble `TimeSlot[]`; locked slots are copied through unchanged; warnings are de-duplicated.

## Store (`src/store`)

`savedPlansStore` holds saved items, persisted under the localStorage key `coach-saved-plans`. Any edit to a plan's inputs calls `regenSlots`, which re-runs `generatePlan`. Loaded data passes through `normalizeSavedItem` to migrate older shapes.

## Sharing

`utils/shareUrl.ts` serialises a plan to JSON, compresses it, and puts it in `#/import?plan=...`. `ImportPage` decodes and saves it as a new item.

## Export and import of plan files

`utils/planFile.ts` builds a JSON file (`format: coach-planner-plans`, `version`, `exportedAt`, `items`) from chosen saved plans, and `parsePlanFile` validates one on import, rejecting non-exports, newer versions, empty or corrupted files. The Home page offers "Export plans" and "Import plans" for moving plans between devices.

## Printing

The plan page has a Print button calling `window.print()`. `PrintLayout` is rendered in a `print-only` container, and the interactive UI is wrapped in `no-print`. Warnings are included in the printout.

## Offline / PWA

`vite-plugin-pwa` precaches the build and auto-updates. `VITE_BASE` sets the base path for subpath hosting.

## Proposal: authentication, user management and persisted plans

**Status: proposed, not implemented.** This section answers [issue #55](https://github.com/tsolbjor/coach-planner/issues/55). The architecture above remains the current implementation. Before implementation, record the chosen approach in a new ADR superseding the relevant parts of [0001](adr/0001-client-only-pwa.md) and [0003](adr/0003-zustand-localstorage.md); do not rewrite those accepted decisions.

### Scope and recommendation

Deliver optional accounts and private, cross-device plan persistence first. Keep anonymous local planning, offline use, JSON export/import, and snapshot URL sharing working. Authenticated sharing and live updates are later phases, not prerequisites for personal cloud storage.

Recommended starting point: managed authentication and PostgreSQL (for example, Supabase), with a small TypeScript API boundary for validation, authorization and transactional writes. A managed service avoids building password storage, recovery, email delivery and database operations from scratch. Use its realtime facilities later if they meet the authorization requirements below.

| Approach | Benefits | Costs / constraints |
| --- | --- | --- |
| Managed auth + PostgreSQL + small API (recommended) | Relational permissions, JSON plan storage, less infrastructure to operate | Provider configuration, recurring costs, quotas and vendor-specific auth/realtime integration |
| Self-hosted TypeScript API + PostgreSQL + an established OIDC identity provider | More deployment and identity-provider control | Team owns patching, backups, availability, session integration and monitoring |
| Custom passwords and bespoke collaboration engine | Maximum control | Disproportionate security and maintenance burden; not recommended |

Provider, hosting region, budget, sign-in method, and retention policy need owner agreement. No new runtime dependencies or services are introduced by this proposal.

### Components and integration points

```text
React screens -> Zustand editing state -> plan repository / durable sync queue
                                                |
                                     authenticated HTTPS API
                                                |
                                  PostgreSQL + managed identity
                                                |
                               authorized change notifications (later)
```

- Keep `src/scheduler` pure and client-side. Authentication and persistence do not require server-side scheduling.
- Introduce a repository/sync layer alongside `src/store/savedPlansStore.ts`, rather than embedding network requests in every store action. Store edits stay immediate; cloud writes are queued, serialized per plan, and coalesced when safe. Applying a fetched snapshot must not enqueue it again.
- Keep `SavedItem` as the domain payload and add a separate cloud envelope for ownership, revisions and schema metadata. Both match and tournament plans must round-trip, including pins and locked history. Persist generated slots as well as inputs initially to preserve the saved snapshot; track the payload/scheduler version so incompatible clients cannot silently rewrite it.
- Reuse normalization for supported legacy data, but do not treat `normalizeSavedItem` or the lightweight file-import checks as server validation. Validate the complete nested payload, references, finite numeric ranges, and resource limits at the API boundary.
- Add account/session UI to the app shell, local/cloud status and plan listing to Home, and per-plan save/conflict status to the plan screen. Keep the existing hash routes and `VITE_BASE` behavior.

### Identity, sessions and user lifecycle

Use a managed sign-in flow (verified email link or OIDC initially), including sign-out, session expiry/recovery and account deletion. Maintain a minimal application profile linked to the provider's immutable subject; email addresses are not ownership identifiers.

Prefer a same-origin API with server-managed sessions in `Secure`, `HttpOnly`, `SameSite` cookies. Protect mutations against CSRF and validate request origins; use established OIDC state/nonce/PKCE handling. The auth callback must be a real server URL, not a hash route. If the frontend and API are hosted separately, explicitly configure trusted origins, cookie behavior and redirect allowlists.

Never persist session credentials in the plan store, export files or share URLs. Derive the current user from the verified session on every request, never from a submitted owner id. Rate-limit authentication and writes; keep provider admin keys and database credentials server-side (never in `VITE_*` variables).

Account deletion needs a documented retention window and transactional cleanup of owned plans, memberships and outstanding invitations, plus identity-provider cleanup with retry handling. Warn before deleting shared owned plans; offer export first. Ownership transfer and an administrator UI are not required for the initial release.

### Storage model

Use migrations, foreign keys and database constraints. Store one complete `SavedItem` JSONB document per plan initially; splitting every player and slot into tables is unnecessary for whole-plan persistence.

| Record | Key fields / invariant |
| --- | --- |
| `profiles` | Internal user id, unique provider subject, optional display name, server timestamps |
| `plans` | Server-generated id, owner id, payload, payload schema version, scheduler version, integer revision, server creation/update timestamps, optional deletion tombstone |
| `plan_members` (sharing phase) | Unique `(plan_id, user_id)`, role `viewer` or `editor`; ownership remains on `plans` |
| `plan_invitations` (sharing phase) | Plan, intended verified recipient, role, hashed single-use token, expiry and acceptance/revocation state |
| Mutation receipts | Unique `(user_id, mutation_id)`, request identity and committed result, so retries do not create duplicates or apply a write twice |

Treat the database plan id as cloud identity; preserve existing domain ids in the payload. Maintain a local-to-cloud id mapping rather than assuming imported/local ids are globally unique. Server revision and timestamps live in the envelope, not `MatchPlan.updatedAt` (which is client-controlled and absent from `TournamentPlan`).

Initially only the owner can read, update or delete a plan. Later, viewers can read, editors can read/update, and only owners can invite, change roles, revoke access or delete. Enforce these rules for lists, individual reads, writes and subscriptions. Database row-level policies can provide defense in depth; privileged API connections must still perform authorization explicitly.

### API and concurrent saves

Suggested contract, independent of provider:

| Endpoint | Behavior |
| --- | --- |
| `GET /api/me` | Return minimal current-user profile or `401` |
| `GET /api/plans` | Paginated metadata for plans accessible to the current user |
| `POST /api/plans` | Validate a snapshot, assign cloud id/owner and revision 1; accept an idempotency key |
| `GET /api/plans/:id` | Return payload and metadata with a revision ETag |
| `PUT /api/plans/:id` | Require `If-Match` with the base revision and an idempotency key; atomically authorize, compare revision, replace payload and increment revision |
| `DELETE /api/plans/:id` | Require owner permission and matching revision; record deletion for syncing clients |
| Membership/invitation endpoints (later) | Owner-only grants/revocation; recipient-bound, authenticated invitation acceptance |

Use `401` for an expired/missing session, a consistent non-disclosing response for inaccessible plans, `412` for a stale revision, and a clear validation/unsupported-schema response. A missing write precondition must not become an unconditional overwrite. Authorization and revision checks must be in the same transaction as the write, including protection against concurrent membership revocation.

Two devices saving revision 4 must not both succeed: one creates revision 5, the other receives a conflict. Preserve the rejected local draft, fetch the latest server snapshot, and let the user keep the server version or save their draft as a separate plan. Do not silently use last-write-wins or automatically merge whole snapshots. Client timestamps are not a conflict-resolution mechanism.

### Offline behavior and existing-plan migration

1. Keep `coach-saved-plans` as the anonymous local workspace. On first sign-in, offer an explicit selection of local plans to upload; do not silently claim, delete or upload all browser data.
2. Normalize and validate selected items, upload with persistent mutation ids, and record the local-to-cloud mapping only after acknowledgment. Interrupted migration can resume without duplication. Retain the originals until the user chooses to remove them; exports remain a backup and escape hatch.
3. Cache cloud snapshots and pending writes durably, partitioned by account. IndexedDB is preferable for an atomic snapshot/outbox transaction and larger plans; Zustand remains the editing state. Each queued edit carries its base server revision. Update the queue safely after acknowledgments even when newer local edits exist.
4. Show `local only`, `saving`, `saved`, `offline/pending`, `conflict` and failure states. “Saved” means acknowledged by the server, not merely written to a browser cache. Retry transient failures with bounded backoff; pause on expired sessions and preserve drafts on validation errors.
5. Reconcile on sign-in, startup, reconnect and focus, with periodic refresh while online before realtime exists. Fetch all pages of accessible metadata and changed snapshots; never replace dirty local drafts with remote state. Reconcile deletions and lost access as well as updates. Deleted plans must not be resurrected by queued updates; a user can explicitly save a draft as a new private copy.
6. On sign-out/account switch, stop subscriptions and in-flight synchronization, clear private in-memory state and that account's cache, and prevent late responses from populating the next account. Warn about pending edits and offer export before discarding them. Do not upload one account's queue under another session. Keep the unrelated anonymous workspace separate.

Offline cached data cannot be remotely revoked while a device is disconnected. Explain this limitation, provide a shared-device cache policy, and never service-worker-cache authenticated API responses as public assets. A lost permission must stop synchronization and clear the cached remote copy on reconnect.

### Sharing and live editing

Keep today's compressed URL and JSON exports explicitly labeled as **independent copies**: they contain plan data, do not grant membership, and cannot be revoked after distribution. A future shared-plan link identifies a server plan and requires authorized sign-in; knowledge of its id is never sufficient access.

Add owner-controlled viewer/editor invitations and revocation before enabling realtime. Invitations expire, bind acceptance to the intended verified recipient, and never expose the full roster in an unauthenticated preview.

For initial live updates, publish only plan id and committed revision after a successful transaction. Authorized WebSocket/SSE subscribers refetch the snapshot. Ignore duplicate/older events and refetch on reconnect; missed events must not lose changes. A clean editor can apply the new snapshot; a dirty editor retains its draft and enters the conflict flow. Revocation must stop subsequent reads, writes and notifications on existing connections.

This gives shared live updates with explicit conflicts, not seamless simultaneous editing. True concurrent editing needs a later operation-based protocol (or CRDT/OT evaluation), stable identities and merge rules for roster changes, pins and structural edits. Whole-document CRDT merging is not automatically safe: changing interval structure affects pin indices, and regeneration must preserve locked history. Agree on those invariants and scheduler-version compatibility before adopting a collaboration library. Presence indicators and edit locks are optional UX, not correctness guarantees.

### Delivery plan and acceptance checks

The following are implementation gates, not tests that exist today. Use the existing Vitest suite for pure sync/validation logic; add database/API integration tests and multi-session browser coverage when those components are introduced.

| Phase | Deliverable | Acceptance gate |
| --- | --- | --- |
| 0 — Decisions and foundation | Agree provider/region/auth method, ADR, schema migrations, environments and API contract | Review threat model, validate hosting/callback setup, demonstrate backup restoration in staging |
| 1 — Private cloud plans | Sign-in/out, owner-only API, repository integration and explicit local migration | Sign in on two devices and see the same match/tournament; edits/deletes propagate; anonymous use and existing exports still work; one user cannot list/read/write another's plans by guessing ids |
| 2 — Reliable multi-device/offline use | Durable outbox, retry/idempotency, conditional saves, account isolation and conflict UI | Two saves with the same revision yield one success; offline reload/reconnect retains drafts; retries and interrupted migration create no duplicates; delete-vs-edit, expired sessions, account switches and late responses cannot lose drafts or leak data |
| 3 — Sharing | Invitations, viewer/editor roles, owner management and revocation | Viewer writes fail server-side; editors cannot grant access/delete; expired/replayed/wrong-recipient invites fail; revocation takes effect on connected clients |
| 4 — Live collaboration | Authorized revision notifications and reconnect recovery | Two authorized sessions see committed changes without reload; dirty drafts survive remote updates; out-of-order/missed events recover; simultaneous edits surface conflicts rather than silently overwriting |

Phases 1–2 are the usable cross-device MVP. Treat this as a multi-week feature, not a storage-adapter swap: authentication UI, migration, offline recovery and operational readiness are substantial work. Estimate phases separately after phase 0; seamless concurrent editing is a separate project.

Deploy the API behind HTTPS (ideally a reverse proxy on the app's origin), with separate development/staging/production identity and database settings. Preserve the static PWA asset deployment and configure migrations, secret storage, authenticated-response cache controls, payload/rate limits, monitoring and tested backups. Do not log tokens, invitation links or roster payloads; plans may contain children's names. Decide data residency, privacy notice, deletion/backup retention and expected hosting/email/realtime costs before launch.

Roll out cloud functionality behind an opt-in feature flag, without forcing existing users to register. A backend outage or rollback must leave local editing and export usable, preserve pending drafts, and never mark unsent changes as synchronized. Retain existing scheduler/store/import tests unchanged and rerun `npm test` and `npm run build` when implementation begins.
