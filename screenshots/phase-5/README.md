# Phase 5: Policy enforcement point and OIDC integration (Pomerium)

Pomerium v0.34.1 deployed on both Docker networks as the identity-aware proxy, locally trusted TLS from a local CA for the `*.zt.test` hostnames, OIDC integration with Keycloak, and end-to-end authentication tests: both employees sign in through Pomerium and Keycloak with password + OTP (Figures I-K). Group enforcement was not yet active in this phase.

## Evidence screenshots

- [01-pomerium-tls-certificates.png](01-pomerium-tls-certificates.png)
- [02-windows-local-ca-trusted.png](02-windows-local-ca-trusted.png)
- [03-pomerium-configuration.png](03-pomerium-configuration.png)
- [04-three-service-compose-validation.png](04-three-service-compose-validation.png)
- [05-pomerium-container-running-figure-i.png](05-pomerium-container-running-figure-i.png)
- [06-keycloak-login-through-pomerium-figure-j.png](06-keycloak-login-through-pomerium-figure-j.png)
- [07-pomerium-protected-gitea-figure-k.png](07-pomerium-protected-gitea-figure-k.png)

Full detail, configuration, verification steps and checklist: [technical report](../../documentation/REPORT.md).
