# Automated Backup Scheduling and Service Management

## Project Overview

This project extends an existing Docker backup and disaster recovery solution by integrating it with native Linux service management, scheduling and automatic failure recovery capabilities.

The objective is to reduce manual intervention while maintaining data integrity, service availability, predictable retention and operational visibility.

**Implementation date:** December 2026  
**Last updated:** December 27, 2026  
**Status:** Implemented and operationally tested; retry mechanism validated in isolation; backup freshness monitoring pending.

## Technologies Used

- Linux Mint
- Bash
- Docker
- systemd
- systemd timers
- Systemd configuration overrides
- journald
- SMB/CIFS
- Windows PowerShell
- SHA-256
- GitHub

## System Architecture

```mermaid
flowchart TD
    A[Systemd Daily Timer] --> B[Systemd Backup Service]
    B --> C[Bash Backup Script]
    C --> D[Docker Volume]
    D --> E[Local Backup Archive]
    E --> F[Remote SMB Storage]
    F --> G[Checksum Verification]
    G --> H[Retention Management]
    H --> I[Filesystem Cleanup]
    I --> K[Execution Status]
    K --> L{Successful?}
    L -->|Yes| M[Execution Complete]
    L -->|No| N{Start Limit Permits Retry?}
    N -->|Yes| O[15 Minute Retry Delay]
    O --> B
    N -->|No| P[Failed Service State]
    B --> J[System Journal]
    Q[Systemd Retry Override] -.-> B
```

The architecture separates scheduling, service execution, failure recovery and backup processing into independently manageable components.

## Backup Workflow

1. Acquire an exclusive execution lock.
2. Connect to and validate the remote SMB filesystem.
3. Identify the Docker volume and original container state.
4. Stop the container to create an application-consistent archive.
5. Restart the container.
6. Validate the local archive.
7. Calculate its SHA-256 checksum.
8. Transfer the archive to remote storage using a temporary filename.
9. Verify the remote checksum and finalize the archive.
10. Revalidate the remote filesystem.
11. Apply retention policies.
12. Disconnect the remote filesystem if mounted by the script.
13. Return an appropriate execution status.
14. Allow systemd to evaluate retry eligibility following an execution failure.

## Systemd Service Configuration

File: `/etc/systemd/system/homelab-backup.service`

```ini
[Unit]
Description=Homelab Portainer Backup
Wants=network-online.target
After=network-online.target docker.service
Requires=docker.service

[Service]
Type=oneshot
User=root
ExecStart=/usr/local/sbin/homelab-backup.sh
```

### Design Considerations

- A oneshot service is appropriate for a finite backup operation.
- Docker is declared as a required dependency.
- Network startup ordering is established before execution.
- Elevated privileges are required for filesystem mounting and Docker volume access.
- Standard output and standard error are captured by journald.
- Successful execution returns the service to an inactive state.

Network readiness does not guarantee availability of the remote backup destination.

## Systemd Timer Configuration

File: `/etc/systemd/system/homelab-backup.timer`

```ini
[Unit]
Description=Daily Homelab Backup Schedule

[Timer]
OnCalendar=*-*-* 19:00:00
Persistent=true
AccuracySec=1s
Unit=homelab-backup.service

[Install]
WantedBy=timers.target
```

The timer is configured to initiate backups daily at 7 PM local system time.

Persistent scheduling allows missed calendar activations to be processed when the timer becomes available again. It does not independently retry failed backup executions.

## Automatic Retry Configuration

File: `/etc/systemd/system/homelab-backup.service.d/override.conf`

```ini
[Unit]
StartLimitIntervalSec=2h
StartLimitBurst=4

[Service]
Restart=on-failure
RestartSec=15min
```

Automatic retries are implemented through a systemd drop-in configuration rather than modification of the original service definition.

### Design Considerations

- Failed service executions are eligible for automatic restart.
- Successful executions do not initiate additional retries.
- A 15-minute delay provides time for temporary infrastructure issues to resolve.
- Start-rate limiting prevents continuous restart attempts within the configured window.
- Separating retry configuration from the original service simplifies troubleshooting, configuration management and rollback.

Under normal conditions, the configuration allows an initial execution followed by three retries within the two-hour rate-limit window.

The start limit applies to all service starts within that window, including manual executions. It is not a dedicated per-backup retry counter.

## Deployment and Validation

Service and timer configurations were validated before deployment.

```bash
sudo systemd-analyze verify /etc/systemd/system/homelab-backup.service

sudo systemd-analyze verify /etc/systemd/system/homelab-backup.timer

systemd-analyze calendar '*-*-* 19:00:00'

sudo systemctl daemon-reload

sudo systemctl enable --now homelab-backup.timer
```

Timer activation and startup configuration were independently verified.

```bash
systemctl is-enabled homelab-backup.timer

systemctl is-active homelab-backup.timer

systemctl list-timers --all --no-pager
```

### Retry Configuration Deployment

The initial attempt to create the retry override using `systemctl edit` did not produce the expected configuration file.

Inspection of the effective service properties identified that the default restart settings remained active and no drop-in configuration had been loaded.

Filesystem inspection confirmed that the expected override directory did not exist.

The directory and configuration file were subsequently created manually.

```bash
sudo mkdir -p /etc/systemd/system/homelab-backup.service.d

sudo nano /etc/systemd/system/homelab-backup.service.d/override.conf

sudo systemd-analyze verify homelab-backup.service

sudo systemctl daemon-reload
```

The effective configuration was then independently verified.

```bash
systemctl show homelab-backup.service \
  -p Restart \
  -p RestartUSec \
  -p StartLimitIntervalUSec \
  -p StartLimitBurst \
  -p DropInPaths
```

This validation confirmed that the intended retry settings were loaded by systemd rather than merely present on the filesystem.

## Production Incident and Root Cause Analysis

### Incident 1: Duplicate Execution Logic

During the initial production execution with active retention management, the backup script returned an error after successfully transferring and verifying the remote archive.

#### Root Cause

Review of the execution logs and script identified duplicated instructions introduced during a previous configuration change.

The script attempted to rename a temporary archive that had already been finalized.

#### Corrective Action

- Removed duplicated execution logic.
- Consolidated retention operations.
- Added remote filesystem revalidation before retention.
- Independently verified the remote archive using Windows PowerShell.
- Confirmed expected retention results and filesystem cleanup.
- Re-executed the corrected script and verified exit code 0.

#### Lessons Learned

Syntax validation alone does not establish operational correctness. Execution testing, independent verification and comparison against expected outcomes are necessary to validate infrastructure changes.

### Incident 2: Remote Backup Destination Unavailability

An operational review conducted on December 27 identified three consecutive failed scheduled backup executions.

| Date | Scheduled Execution | Result |
|---|---|---|
| December 24, 2026 | 19:00 | Failed |
| December 25, 2026 | 19:00 | Failed |
| December 26, 2026 | 19:00 | Failed |

#### Root Cause

The Windows laptop hosting the remote SMB backup destination had not been brought online during the affected period.

Execution logs confirmed that each backup failed during the remote filesystem connection stage.

The systemd timer operated as intended, initiating each scheduled execution at the configured time.

The backup script terminated before stopping the production container, preventing unnecessary service disruption.

#### Corrective Action

- Restored availability of the remote backup destination.
- Verified TCP connectivity to the SMB service on port 445.
- Manually initiated the production backup service.
- Verified successful archive creation and remote checksum validation.
- Confirmed retention processing and filesystem cleanup.
- Implemented and validated a bounded automatic retry mechanism in isolation.

A successful recovery backup was completed on December 27 at 16:08.

Five regular backup archives were retained at both the local and remote storage locations.

#### Lessons Learned

Successful scheduling does not guarantee successful backup execution.

Infrastructure dependencies must be evaluated independently from the automation responsible for initiating an operation.

The incident also demonstrated that automatic retries alone cannot guarantee compliance with a recovery point objective when a required dependency remains unavailable for an extended period.

Backup freshness monitoring and proactive notifications are necessary to improve operational reliability.

## Scheduled Execution Testing

A transient systemd timer was created to validate scheduled execution without modifying the permanent production schedule.

```bash
sudo systemd-run \
  --unit=homelab-backup-test \
  --on-active=60s \
  --timer-property=AccuracySec=1s \
  /usr/bin/systemctl start homelab-backup.service
```

The temporary timer successfully initiated the production backup service.

This approach isolated the scheduling test from the permanent timer configuration while still exercising the production backup workflow.

### Permanent Timer Validation

Following a system reboot on December 24, the permanent backup timer was confirmed to be enabled, active and scheduled for its next execution.

Subsequent journal review confirmed unattended execution at the configured time on three consecutive days.

Although the backup operations failed due to destination unavailability, the scheduling mechanism operated correctly.

## Controlled Retry and Failure Testing

An isolated transient systemd service was created to validate automatic restart behavior and start-rate limiting without affecting production containers or backup archives.

The test used `/usr/bin/false`, which intentionally returns a nonzero exit status.

```bash
sudo systemd-run \
  --unit=homelab-retry-test \
  --property=Type=oneshot \
  --property=Restart=on-failure \
  --property=RestartSec=2s \
  --property=StartLimitIntervalSec=1min \
  --property=StartLimitBurst=4 \
  /usr/bin/false
```

Accelerated retry intervals allowed the underlying mechanism to be tested within seconds rather than waiting through the production retry window.

### Test Results

| Time | Execution | Result |
|---|---|---|
| 16:09:07 | Initial execution | Exit code 1 |
| 16:09:10 | First retry | Exit code 1 |
| 16:09:12 | Second retry | Exit code 1 |
| 16:09:14 | Third retry | Exit code 1 |
| 16:09:16 | Additional restart request | Rejected by rate limiter |

The system journal confirmed the following rate-limit message:

```text
Start request repeated too quickly.
```

Four executions occurred before systemd prevented an additional restart.

The test successfully demonstrated automatic retry behavior and enforcement of the configured start limit.

The following command clears the temporary service's failed state and rate-limit counters after testing.

```bash
sudo systemctl reset-failed homelab-retry-test.service
```

This test validated the underlying systemd mechanism in isolation. Automatic recovery of the production backup service following restoration of SMB availability remains untested.

## Operational Logging

Execution logs are available through the system journal.

```bash
sudo journalctl -u homelab-backup.service \
  --since today --no-pager
```

Logs from multiple units can be correlated to investigate scheduled execution.

```bash
sudo journalctl \
  -u homelab-backup-test.service \
  -u homelab-backup.service \
  --since today --no-pager
```

Historical execution logs can be reviewed to identify unattended failures.

```bash
sudo journalctl -u homelab-backup.service \
  --since "2026-12-24 00:00:00" \
  --no-pager
```

Isolated retry test logs can be inspected independently.

```bash
sudo journalctl -u homelab-retry-test.service --no-pager
```

Descriptive logging throughout the backup script provides visibility into individual execution stages and supports targeted troubleshooting.

## Validation Results

| Test | Result |
|---|---|
| Bash syntax validation | Passed |
| Systemd service configuration | Passed |
| Systemd timer configuration | Passed |
| Manual production backup | Passed |
| Independent remote checksum verification | Passed |
| Production retention management | Passed |
| Minimum retained archive preservation | Passed |
| Unrelated archive preservation | Passed |
| Filesystem cleanup following execution error | Passed |
| Manual systemd service execution | Passed |
| Centralized execution logging | Passed |
| Transient timer-triggered backup | Passed |
| Permanent timer activation | Passed |
| Post-backup container availability | Passed |
| Portainer API availability | Passed |
| Permanent daily timer execution | Passed |
| Automatic timer activation after reboot | Passed |
| Unavailable destination handling | Passed |
| Historical failure identification | Passed |
| Manual recovery following destination outage | Passed |
| Effective retry configuration | Passed |
| Isolated automatic retry execution | Passed |
| Isolated start-rate limit enforcement | Passed |
| Production automatic retry recovery | Pending |
| Successful unattended backup operation | Pending |
| Backup freshness monitoring | Pending |
| Sustained 24-hour RPO compliance | Not achieved |

## Security and Reliability Considerations

- Remote storage access uses a dedicated backup account.
- Credentials are stored in a restricted local configuration file.
- Backup archives are excluded from the public repository.
- Retention is performed only after remote archive verification.
- Concurrent script execution is prevented using file locking.
- The original container running state is preserved during normal execution and handled by cleanup logic.
- Administrative operations require elevated privileges.
- Retry configuration is separated from the primary service definition.
- Start-rate limiting reduces the risk of uncontrolled restart attempts.
- Remote destination validation prevents unnecessary container interruption when backup storage is unavailable.
- Isolated failure testing reduces the risk of production service disruption.

## Known Limitations and Future Improvements

- Remote storage availability depends on a Windows laptop being online.
- Automatic retry behavior has been validated in isolation but not through an end-to-end production recovery test.
- Start-rate limiting is time-window based rather than a dedicated per-job retry counter.
- Backup failure notifications and freshness monitoring are not yet implemented.
- Extended destination unavailability can cause the proposed 24-hour recovery point objective to be exceeded.
- Current automated backup coverage is limited to Portainer.
- Complete host failure cannot be detected by monitoring running exclusively on that host.
- Recovery to replacement physical hardware has not been tested.

### Planned Improvements

1. Implement backup freshness monitoring.
2. Integrate backup failure notifications with the existing Discord alerting infrastructure.
3. Validate automatic production recovery following temporary destination unavailability.
4. Improve remote storage availability.
5. Expand automated backup coverage to additional Docker services.
6. Conduct additional disaster recovery validation.

## Competencies Demonstrated

- Linux systems administration
- Infrastructure automation
- Service lifecycle management
- Dependency management
- Scheduled task administration
- Configuration management
- Automatic failure recovery
- Restart rate limiting
- Controlled fault injection
- Centralized logging
- Operational monitoring
- Incident troubleshooting
- Root cause analysis
- Change management
- Backup retention and data integrity
- Recovery point objective assessment
- Operational validation
- Technical documentation
