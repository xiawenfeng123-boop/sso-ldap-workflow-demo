# Design notes — SSO, directory sync, workflow

These notes describe the pattern this repository demonstrates. They are written from 15+ years of building enterprise portals, workflow platforms and identity integrations; all identifiers are generic.

## 1. Single sign-on (CAS 2.0 style)

**Flow**

1. User opens an application → no local session → redirect to `https://sso.example.com/login?service=<app-url>`.
2. SSO gateway authenticates the user (against LDAP bind, plus optional second factor) and creates a Ticket Granting Ticket (TGT) in its own session.
3. Gateway redirects back to `<app-url>?ticket=ST-xxxx`.
4. The application's `CasAuthenticationFilter` validates the ticket against `https://sso.example.com/serviceValidate`, receiving the user ID and attributes (`cn`, `mail`, `department`).
5. The application creates its own local session. Later requests never touch the SSO gateway again.

**Design decisions**

| Decision | Choice | Reason |
|---|---|---|
| Ticket validation | Server-to-server back channel | Ticket never trusted from the browser alone |
| Ticket lifetime | 10 seconds, single use | Replay protection |
| Session lifetime | Application-owned, 30 min sliding | Avoid one slow SSO dependency on every request |
| Logout | Local logout, optional back-channel logout | Best-effort across legacy apps that cannot receive callbacks |
| Attributes | `uid`, `mail`, `displayName`, `orgCode` | Minimum needed by downstream apps; no sensitive fields |

**Pitfalls worth documenting**

- Session fixation: regenerate the application session ID right after ticket validation.
- Open redirect: whitelist allowed `service` URLs by origin, not by string prefix.
- Clock skew: keep gateway and app hosts on NTP; ticket timestamps are compared with a 60 s tolerance.

## 2. LDAP / Active Directory sync

**Goal:** the directory is the source of truth; the application keeps a local read model for joins and queries.

**Incremental sync strategy**

- Poll every 5 minutes with a filter on `modifyTimestamp` (AD: `whenChanged`) greater than the last successful watermark, taking the watermark from the time the poll **started** (never from "now" after the poll), so records modified during a poll are not lost.
- Deleted entries are invisible to LDAP filters: handle deletions through `isDeleted` tombstones (AD) or a full reconcile pass once a day.
- Batch results via paged search (`PagedResultsControl`, page size 500) — never load an entire directory in one query.

**Conflict rules on update**

| Change | Rule |
|---|---|
| Mail changed | Update local record; login ID (`uid`/`sAMAccountName`) stays stable |
| Org unit moved | Update org; prior workflow instances keep the org snapshot at submission time |
| User disabled | Disable local login immediately; reassign pending approvals to their delegate |
| User deleted | Soft-delete local record, never cascade-delete historical approvals |

**Failure handling:** a failed poll never advances the watermark; retry with exponential backoff up to a bounded count, then raise an alert.

## 3. Workflow core

**Model**

- Process definition: versioned, immutable once published (new version = new definition ID).
- Instance: pinned to one definition version for its whole life.
- Task: single assignee, or a candidate group with claim semantics.
- Variables: typed form data plus system variables (submitter, org snapshot, timestamps).

**Assignee resolution**

An approval step resolves an assignee through an ordered rule chain, first match wins:

1. Form field (explicit approver chosen by submitter, validated against org scope)
2. Org-based: submitter's direct manager → skipped levels up to three
3. Role-based: a named role inside the submitter's org subtree
4. Delegate / proxy configured by an approver during absence
5. Fallback admin pool, flagged so it is visible in monitoring

Every resolution stores **why** it matched (rule ID and source data) — the question people ask most during incidents is "why did this person get it?".

**Lifecycle events:** submit, approve, reject, transfer, add-sign (countersign), withdraw, timeout action (auto-pass, auto-reject, or escalate to the next level).

**Reliability**

- State transitions are validated against an explicit transition table; invalid transitions return a business error, not a 500.
- Idempotency: a duplicate action on a task already completed returns the stored result instead of re-executing.
- Notifications are emitted after commit from an outbox table, delivered by a retrying relay — a failed mail/IM push never rolls back the approval.

## 4. Non-functional targets used in the demo

| Concern | Target |
|---|---|
| Ticket validation latency | p95 < 150 ms |
| Sync volume | 10,000 users in < 60 s incremental, < 10 min full |
| Workflow action | p95 < 300 ms, including history write |
| Audit | Every action append-only, actor + timestamp + before/after state |