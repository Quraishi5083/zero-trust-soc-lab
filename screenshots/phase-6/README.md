# Phase 6: Group-based access enforcement

The temporary allow-any-authenticated-user rule was replaced with a group policy: only `/gitea-users` members reach Gitea. employee1 is served Gitea (Figure L), employee2 is authenticated but receives HTTP 403 from Pomerium (Figure M), and Gitea's direct host port 3000 was removed so the proxy cannot be bypassed (Figure N).

## Evidence screenshots

- [01-employee1-allowed-figure-l.png](01-employee1-allowed-figure-l.png)
- [02-employee2-denied-403-figure-m.png](02-employee2-denied-403-figure-m.png)
- [03-direct-access-blocked-figure-n.png](03-direct-access-blocked-figure-n.png)

Full detail, configuration, verification steps and checklist: [technical report](../../documentation/REPORT.md).
