# DNS Resolution Incident — Uptime Kuma

**Date:** December 30, 2026  
**Status:** Service restored; long-term validation pending  
**Affected service:** Uptime Kuma website monitoring

## Incident Summary

Uptime Kuma reported an approximately five-hour website outage with an `ENOTFOUND` error. However, the monitored website remained accessible through a web browser.

The investigation focused on isolating the DNS resolution failure rather than assuming the website itself was unavailable.

## Diagnostic Results

| Test | Result |
|---|---|
| Linux host hostname resolution | Passed |
| Router DNS query | Passed |
| systemd-resolved DNS query | Passed |
| Docker embedded DNS query | Passed |
| Direct Cloudflare DNS query | Passed |
| Container OS hostname resolution | Passed |
| Repeated Node.js IPv4 lookups | Failed 10/10 |
| Node.js HTTPS request | Failed |
| Absolute hostname with trailing period | Passed |
| Lookup with search suffix removed | Passed |
| HTTPS request with search suffix removed | HTTP 200 |

## DNS Architecture

The container's configured DNS resolution path consisted of:

1. Node.js application
2. Container operating system resolver
3. Docker embedded DNS
4. Host systemd-resolved service
5. Router DNS service

## Findings

Direct DNS queries succeeded, while Node.js system-level hostname resolution consistently failed for the affected domain.

Using an absolute hostname or overriding the DNS search list restored resolution.

These results identified DNS search-domain handling as a contributing factor. The precise underlying software defect was not established.

## Remediation

A persistent environment variable was added to the Uptime Kuma Docker Compose configuration:

```yaml
environment:
  LOCALDOMAIN: ""
```

This overrides the inherited DNS search list for the application.

Before deployment, the scheduled backup service was checked to minimize interference with dependent services.

The container was recreated without intentionally updating the application image or replacing its persistent volume.

## Validation

- Uptime Kuma returned to a healthy state.
- Website monitoring recovered.
- An independent HTTPS request from inside the recreated container succeeded.
- No host-wide or router DNS configuration changes were required.

## Rollback

Remove the `LOCALDOMAIN` environment variable from the Compose configuration and redeploy the stack.

## Remaining Considerations

- Monitor for recurrence.
- Confirm sustained monitoring availability.
- Investigate the underlying resolver behavior if the issue returns.
- Use fully qualified hostnames when monitoring internal services that previously depended on the DNS search suffix.

## Technical Competencies Demonstrated

- DNS architecture and resolution
- Linux network administration
- Docker networking
- Application-level diagnostics
- Fault isolation and hypothesis testing
- Dependency-aware change management
- Service restoration and validation
- Technical incident documentation
