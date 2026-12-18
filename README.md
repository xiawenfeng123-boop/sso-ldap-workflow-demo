# SSO + LDAP + Workflow Demo

A sanitized, self-contained demonstration of the integration pattern used in enterprise identity and approval platforms: single sign-on, directory (LDAP / Active Directory) user and org sync, and a multi-step approval workflow.

All content here is original and generic. No client code, no real hostnames, no credentials — every placeholder uses `example.com` / `demo.local`.

## Architecture

```
 Browser ──► SSO Gateway (CAS 2.0 ticket validation, or OIDC code flow)
                 │
                 ├──► LDAP / AD Directory  (users, org units, incremental sync)
                 │
                 └──► Workflow Service (Spring Boot)
                          ├── process engine (BPMN 2.0 / approval chain)
                          ├── form + permission model
                          └── notification adapter (mail / IM webhook)
```

## Repository layout

| Path | Purpose |
|---|---|
| `docs/design.md` | End-to-end design notes: SSO flow, LDAP sync strategy, workflow routing, failure handling |
| `sso-cas-demo/` | Planned: ticket validation filter, session handoff, logout (back-channel) |
| `ldap-sync-demo/` | Planned: incremental user/org sync, delta by `modifyTimestamp`, conflict rules |
| `workflow-demo/` | Planned: leave-request approval flow, assignee resolution, delegation |

## What the demo is meant to show

- One login for several legacy systems, without changing each system's session model
- Keeping the directory as the single source of truth for people and org units, with a safe, resumable sync
- A workflow core that survives restart, supports approve / reject / transfer / countersign, and can explain **why** a given person is the current assignee

## License

MIT — see [LICENSE](LICENSE).