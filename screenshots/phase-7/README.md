# Phase 7: Log integration with Splunk

Splunk Universal Forwarder on Ubuntu forwards Ubuntu syslog plus Keycloak, Gitea and Pomerium application logs (Docker syslog driver via rsyslog) to Splunk Enterprise index `zt_lab`. Keycloak `LOGIN`/`LOGIN_ERROR` events and Pomerium HTTP 200 `via_upstream` / HTTP 403 `ext_authz_denied` access logs are verified in Splunk (Figures O-W). Detection rules are not yet implemented.

## Evidence screenshots

- [01-ubuntu-forwarder-running-figure-o.png](01-ubuntu-forwarder-running-figure-o.png)
- [02-ubuntu-syslog-ingestion-figure-p.png](02-ubuntu-syslog-ingestion-figure-p.png)
- [03-application-logs-in-splunk-figure-q.png](03-application-logs-in-splunk-figure-q.png)
- [04-keycloak-event-listener-figure-r.png](04-keycloak-event-listener-figure-r.png)
- [05-keycloak-event-saving-figure-s.png](05-keycloak-event-saving-figure-s.png)
- [06-keycloak-login-error-figure-t.png](06-keycloak-login-error-figure-t.png)
- [07-keycloak-login-success-figure-u.png](07-keycloak-login-success-figure-u.png)
- [08-pomerium-upstream-200-figure-v.png](08-pomerium-upstream-200-figure-v.png)
- [09-pomerium-denied-403-figure-w.png](09-pomerium-denied-403-figure-w.png)

Full detail, configuration, verification steps and checklist: [technical report](../../documentation/REPORT.md).
