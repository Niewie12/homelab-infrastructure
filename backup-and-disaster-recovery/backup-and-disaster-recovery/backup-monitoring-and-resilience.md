# Backup Monitoring and Resilience

**Implementation date:** December 29, 2026  
**Status:** Implemented and functionally validated

## Overview

This phase extends the existing automated Portainer backup infrastructure with centralized monitoring, backup freshness detection, failure isolation, and operational validation of automatic retry and recovery behavior.

## Objectives

- Automatically recover from temporary backup destination unavailability.
- Detect when a successful backup has not been reported within 24 hours.
- Integrate with existing Uptime Kuma and Discord notification infrastructure.
- Prevent monitoring failures from triggering unnecessary backup operations.
- Protect monitoring credentials from unauthorized access.

## Architecture

```mermaid
flowchart TD
    A[Daily systemd Timer] --> B[Backup Service]
    B --> C[Validate SMB Destination]
    C --> D[Create Local Archive]
    D --> E[Transfer and Verify Remote Archive]
    E --> F[Retention and Cleanup]
    F --> G{Successful Script Exit?}
    G -->|Yes| H[ExecStartPost Heartbeat]
    G -->|No| I[Systemd Retry Policy]
    C -->|Unavailable| I
    I -->|Retry Permitted| B
    I -->|Rate Limit Reached| J[Stop Retry Attempts]
    H --> K[Uptime Kuma]
    K --> L{Heartbeat Overdue?}
    L -->|Yes| M[Discord Alert]
    L -->|No| N[Healthy Monitor]
```

## Production Retry and Recovery Validation

Production journal entries confirmed that the backup service automatically retried failed operations when the remote SMB destination was unavailable.

An earlier backup cycle demonstrated that systemd enforced the configured start rate limit after four execution attempts.

A subsequent scheduled backup cycle demonstrated successful recovery:

| Time | Event |
|---|---|
| 19:00 | Scheduled backup failed due to destination unavailability |
| 19:15 | First automatic retry failed |
| Before 19:30 | SMB destination restored |
| 19:30 | Second automatic retry succeeded |

The successful retry completed archive creation, local validation, remote checksum verification, retention processing, and filesystem disconnection without manually restarting the backup service.

## Monitoring Configuration

A dedicated Push monitor was configured in Uptime Kuma.

| Setting | Configuration |
|---|---|
| Monitor name | Portainer Backup Freshness |
| Monitor type | Push |
| Heartbeat interval | 86400 seconds |
| Retries | 0 |
| Notifications | Discord |

The heartbeat interval aligns with the project's 24-hour recovery point objective.

Unlike conventional polling monitors, this monitor depends on receiving a heartbeat from the backup service following successful execution.

## Secure Credential Management

The generated Push URL contains an authentication token and is stored in a restricted configuration file.

File location:

```text
/etc/homelab/backup-heartbeat.conf
```

Ownership and permissions:

```text
root root 600
```

Sanitized configuration:

```ini
url = "REDACTED_PUSH_URL"
fail
silent
show-error
max-time = 10
output = "/dev/null"
```

The credential is excluded from public documentation and service command-line arguments.

A ten-second request timeout prevents a stalled monitoring request from indefinitely delaying service completion.

## Systemd Integration

A separate systemd drop-in configuration was created:

```text
/etc/systemd/system/homelab-backup.service.d/monitoring.conf
```

Configuration:

```ini
[Service]
ExecStartPost=-/usr/bin/curl --config /etc/homelab/backup-heartbeat.conf
```

For the oneshot backup service, ExecStartPost executes after successful completion of the primary backup script.

The leading hyphen instructs systemd to tolerate a nonzero exit status from the monitoring command.

This separates backup execution status from monitoring delivery status and prevents unnecessary backup retries when the monitoring endpoint is unavailable.

## Functional Testing

### Production Integration

A manual execution of the production backup service successfully completed the backup workflow and delivered a heartbeat to Uptime Kuma.

### Missed Heartbeat Detection

An isolated Push monitor was configured with a 30-second heartbeat interval.

Testing confirmed:

- Missing heartbeats triggered Discord outage notifications.
- A simulated successful heartbeat restored monitor health.
- Discord delivered a recovery notification.
- Subsequent heartbeat expiration generated another outage notification.

### Failure Isolation

A transient systemd service was used to simulate a successful primary operation followed by a failed secondary operation.

```bash
sudo systemd-run --wait \
  --unit=homelab-monitor-isolation-test \
  --property=Type=oneshot \
  --property='ExecStartPost=-/usr/bin/false' \
  /usr/bin/true
```

The service reported successful completion with a main process exit status of zero.

This validated systemd's failure-isolation behavior without disrupting production infrastructure.

## Validation Summary

| Validation | Result |
|---|---|
| Production retry execution | Passed |
| Production start rate limit enforcement | Passed |
| Automatic recovery after destination unavailability | Passed |
| Credential ownership and permissions | Passed |
| Systemd configuration validation | Passed |
| Production heartbeat delivery | Passed |
| Missed heartbeat notification | Passed — isolated test |
| Recovery notification | Passed — isolated test |
| Secondary command failure isolation | Passed — isolated test |
| Post-implementation container health | Passed |
| Backup timer operational status | Passed |
| Remote filesystem cleanup | Passed |

## Known Limitations

- Monitoring and backup execution share the same physical host. Complete host failure prevents local monitoring from delivering alerts.
- The remote backup destination must become available within the retry window for automatic recovery.
- Systemd start rate limiting applies within a configured time window rather than implementing a strict per-job retry counter.
- A successful backup with a failed heartbeat request may generate an overdue alert.
- The full 24-hour production heartbeat expiration has not yet been observed.
- The recovery point objective has previously been exceeded due to prolonged destination unavailability.
- Monitoring confirms reported backup completion, not continuous archive integrity or recoverability.

## Future Improvements

- Extend automated backup coverage to Pi-hole and Uptime Kuma.
- Implement independent external infrastructure monitoring.
- Improve backup destination availability.
- Evaluate offline backup storage.
- Conduct periodic restore validation.
- Perform a comprehensive infrastructure security assessment.

## Technical Competencies Demonstrated

- Linux systems administration
- Systemd service and timer management
- Automated failure recovery
- Operational monitoring and alerting
- Secure credential management
- HTTP-based service integration
- Failure isolation and fault injection
- Production troubleshooting
- Backup integrity verification
- Technical documentation
