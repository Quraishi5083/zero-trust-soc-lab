# Phase 4: Deployment of the protected application (Gitea)

Gitea deployed as the protected internal application alongside Keycloak, closed-by-default initial installation (no self-registration, nothing visible without signing in), a private test repository, and persistent storage verified on the `zt_gitea_data` volume.

## Evidence screenshots

- [01-gitea-and-keycloak-running-figure-a.png](01-gitea-and-keycloak-running-figure-a.png)
- [02-gitea-initial-installation.png](02-gitea-initial-installation.png)
- [03-gitea-test-repository.png](03-gitea-test-repository.png)
- [04-gitea-persistent-storage.png](04-gitea-persistent-storage.png)

Full detail, configuration, verification steps and checklist: [technical report](../../documentation/REPORT.md).
