# Phase 3: Identity provider, MFA and OIDC client

Keycloak 26.8.2 deployed with Docker Compose; `zero-trust-lab` realm created; two MFA-enrolled (TOTP) test employees; `gitea-users` group with only employee1 as a member; local `*.zt.test` hostnames; confidential OIDC client `pomerium`; Group Membership protocol mapper; OIDC discovery document and group-claim validation for both employees.

## Evidence screenshots

- [01-keycloak-container-running.png](01-keycloak-container-running.png)
- [02-keycloak-admin-console.png](02-keycloak-admin-console.png)
- [03-zero-trust-lab-realm.png](03-zero-trust-lab-realm.png)
- [04-employee-accounts-1.png](04-employee-accounts-1.png)
- [05-employee-accounts-2.png](05-employee-accounts-2.png)
- [06-employee-accounts-3.png](06-employee-accounts-3.png)
- [07-mfa-totp-setup-1.png](07-mfa-totp-setup-1.png)
- [08-mfa-totp-setup-2.png](08-mfa-totp-setup-2.png)
- [09-mfa-totp-setup-3.png](09-mfa-totp-setup-3.png)
- [10-gitea-users-group-1.png](10-gitea-users-group-1.png)
- [11-gitea-users-group-2.png](11-gitea-users-group-2.png)
- [12-local-hostnames-1.png](12-local-hostnames-1.png)
- [13-local-hostnames-2.png](13-local-hostnames-2.png)
- [14-oidc-client-pomerium-1.png](14-oidc-client-pomerium-1.png)
- [15-oidc-client-pomerium-2.png](15-oidc-client-pomerium-2.png)
- [16-oidc-client-pomerium-3.png](16-oidc-client-pomerium-3.png)
- [17-group-membership-mapper.png](17-group-membership-mapper.png)
- [18-group-claim-validation-1.png](18-group-claim-validation-1.png)
- [19-group-claim-validation-2.png](19-group-claim-validation-2.png)

Full detail, configuration, verification steps and checklist: [technical report](../../documentation/REPORT.md).
