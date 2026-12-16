# Zero Trust SOC Lab

A reproducible, single-host Zero Trust Architecture (ZTA) laboratory built and evidenced phase by phase. Identity-based access decisions replace network-location trust: every request to the protected application is authenticated, authorised against group policy, and logged for SOC monitoring.

**Author:** Waqar Ahmad — SOC Analyst (in training), Pakistan
**Status:** Phases 1–7 complete (December 2026) · Detection engineering and fail-closed/revocation testing in progress

## Architecture

![Zero Trust SOC Lab architecture overview](architecture/zero-trust-soc-lab-overview.png)

```
Employee browser
      │  HTTPS (locally trusted TLS)
      ▼
┌─────────────┐   OIDC + MFA    ┌─────────────┐
│  Pomerium   │ ──────────────► │  Keycloak   │
│  (identity- │                 │  (identity  │
│   aware     │                 │   provider) │
│   proxy /   │                 └─────────────┘
│   PEP)      │
└──────┬──────┘
       │  group policy: /gitea-users only
       ▼
┌─────────────┐        logs         ┌──────────────────┐
│    Gitea    │ ──────────────────► │ Splunk Enterprise │
│ (protected  │   via syslog +      │  index: zt_lab    │
│  resource)  │   Universal         └──────────────────┘
└─────────────┘   Forwarder
```

Keycloak and Gitea sit on isolated Docker networks. Pomerium is the only component that bridges both, and Gitea publishes **no direct host port** — the proxy is the only entry point.

## Verified results (Phases 1–7)

- **Identity:** Keycloak realm `zero-trust-lab` with two MFA-enrolled (TOTP) test users, a confidential OIDC client for Pomerium, and a Group Membership protocol mapper issuing the group claim.
- **Authentication:** Both test employees authenticate through Pomerium → Keycloak OIDC with password + OTP over locally trusted TLS.
- **Authorisation:** Group-based enforcement is live — `employee1` (in `/gitea-users`) is served Gitea; `employee2` (authenticated, not in the group) receives **HTTP 403** from Pomerium.
- **No bypass:** Gitea's direct host port (3000) was removed; `docker port` confirms no public port is published for the Gitea container.
- **Monitoring:** Ubuntu syslog, Keycloak authentication events (`LOGIN` / `LOGIN_ERROR` via the `jboss-logging` listener) and Pomerium access logs (HTTP 200 `via_upstream`, HTTP 403 `ext_authz_denied`) are ingested into Splunk index `zt_lab` through the Universal Forwarder.

Every claim above is evidenced by screenshots and transcribed terminal output in the full technical report. Planned tests (fail-closed behaviour, session revocation, detection rules) are labelled as planned — not reported as results.

## Stack (pinned versions)

| Component | Version | Role |
|---|---|---|
| Ubuntu Server | 24.04 LTS (VirtualBox VM) | Lab host |
| Keycloak | 26.8.2 | Identity provider, MFA, OIDC |
| Pomerium | v0.34.1 | Identity-aware proxy / policy enforcement point |
| Gitea | 28.4.0 | Protected application |
| Splunk Universal Forwarder | 10.6.1.1 | Log forwarding to Splunk Enterprise (`zt_lab`) |
| Docker Engine + Compose | pinned images | Container runtime |

## Phases

| Phase | What was built | Evidence |
|---|---|---|
| 1 | Infrastructure and network configuration | [phase-1](screenshots/phase-1/README.md) |
| 2 | Container networking, storage and project foundation | [phase-2](screenshots/phase-2/README.md) |
| 3 | Identity provider, MFA and OIDC client (Keycloak) | [phase-3](screenshots/phase-3/README.md) |
| 4 | Protected application (Gitea) | [phase-4](screenshots/phase-4/README.md) |
| 5 | Policy enforcement point and OIDC integration (Pomerium) | [phase-5](screenshots/phase-5/README.md) |
| 6 | Group-based access enforcement | [phase-6](screenshots/phase-6/README.md) |
| 7 | Log integration with Splunk | [phase-7](screenshots/phase-7/README.md) |

## Repository layout

```
zero-trust-soc-lab/
├── README.md
├── .gitignore
├── architecture/     overview diagram plus architecture diagrams after Phases 1, 4, 5, 6 and 7
├── documentation/    full technical report (Markdown, PDF and DOCX)
└── screenshots/      phase-by-phase evidence, phase-1 to phase-7
    ├── phase-1/      infrastructure and network configuration
    ├── phase-2/      container networking, storage and project foundation
    ├── phase-3/      identity provider, MFA and OIDC client
    ├── phase-4/      protected application (Gitea)
    ├── phase-5/      policy enforcement point and OIDC integration
    ├── phase-6/      group-based access enforcement
    └── phase-7/      log integration with Splunk
```

All 53 figures from the technical report are included: 48 evidence screenshots across Phases 2-7 (Phase 1 evidence is transcribed in the report) and 5 architecture diagrams. Service configuration files and secrets are not published; the report documents the configuration with secret values kept private.

## Security notes

- Secrets live only in local `.env` files, excluded from version control. Publish `.env.example` placeholders only — never passwords, client secrets, tokens, private keys, QR codes or OTP seeds.
- TLS uses a local certificate authority for the lab hostnames (`*.zt.test`); this is a lab trust model, not a production PKI.
- Known limitations are documented in the report: single-host deployment, no device-posture/MDM signals, Gitea local accounts not yet federated to Keycloak identity headers, and detection rules not yet implemented.

## Full report

The complete technical report (67 pages, 53 figures) documents each phase: design decisions, configuration, verification steps, evidence, issues and lessons learned, security analysis, evaluation plan, and limitations. Read it as [Markdown](documentation/REPORT.md), [PDF](documentation/Zero_Trust_SOC_Lab_Technical_Report.pdf) or [DOCX](documentation/Zero_Trust_SOC_Lab_Technical_Report.docx).

## References

- Rose, S. et al. (2020). *Zero Trust Architecture*. NIST SP 800-207.
- CISA (2023). *Zero Trust Maturity Model*, Version 2.
- Sakimura, N. et al. (2014). *OpenID Connect Core 1.0*. OpenID Foundation.
- Hardt, D. (ed.) (2012). *The OAuth 2.0 Authorization Framework*. RFC 6749.
- M'Raihi, D. et al. (2011). *TOTP: Time-Based One-Time Password Algorithm*. RFC 6238.

## License

For portfolio and learning use. Please credit the author when referencing this work.
