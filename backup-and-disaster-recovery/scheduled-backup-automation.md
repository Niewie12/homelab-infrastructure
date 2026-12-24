# Automated Backup Scheduling and Service Management

## Project Overview

This project extends an existing Docker backup and disaster recovery solution by integrating it with native Linux service management and scheduling capabilities.

The objective is to reduce manual intervention while maintaining data integrity, service availability, predictable retention and operational visibility.

**Implementation date:** December 2026  
**Status:** Implemented and tested; unattended reliability improvements pending.

## Technologies Used

- Linux Mint
- Bash
- Docker
- systemd
- systemd timers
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
    B --> J[System Journal]
```

The architecture separates scheduling, service execution and backup processing into independently manageable components.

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

Persistent scheduling allows missed calendar activations to be processed when the timer becomes available again. It does not automatically retry failed backup executions.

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

## Production Incident and Root Cause Analysis

### Incident

During the initial production execution with active retention management, the backup script returned an error after successfully transferring and verifying the remote archive.

### Root Cause

Review of the execution logs and script identified duplicated instructions introduced during a previous configuration change.

The script attempted to rename a temporary archive that had already been finalized.

### Corrective Action

- Removed duplicated execution logic.
- Consolidated retention operations.
- Added remote filesystem revalidation before retention.
- Independently verified the remote archive using Windows PowerShell.
- Confirmed expected retention results and filesystem cleanup.
- Re-executed the corrected script and verified exit code 0.

### Lessons Learned

Syntax validation alone does not establish operational correctness. Execution testing, independent verification and comparison against expected outcomes are necessary to validate infrastructure changes.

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
| Minimum recovery point preservation | Passed |
| Unrelated archive preservation | Passed |
| Filesystem cleanup following execution error | Passed |
| Manual systemd service execution | Passed |
| Centralized execution logging | Passed |
| Transient timer-triggered backup | Passed |
| Permanent timer activation | Passed |
| Post-backup container availability | Passed |
| Portainer API availability | Passed |
| Permanent daily timer execution | Pending |
| Automatic timer activation after reboot | Pending |

## Security and Reliability Considerations

- Remote storage access uses a dedicated backup account.
- Credentials are stored in a restricted local configuration file.
- Backup archives are excluded from the public repository.
- Retention is performed only after remote archive verification.
- Concurrent script execution is prevented using file locking.
- The original container running state is preserved during normal execution and handled by cleanup logic.
- Administrative operations require elevated privileges.

## Known Limitations and Future Improvements

- Remote storage availability depends on a Windows laptop being online.
- Automatic retries and failure notifications are not yet implemented.
- The proposed 24-hour recovery point objective has not been demonstrated through sustained unattended operation.
- Current automated backup coverage is limited to Portainer.
- Complete host failure cannot be detected by monitoring running exclusively on that host.
- Recovery to replacement physical hardware has not been tested.

Future improvements include expanding backup coverage, implementing availability-aware retries, monitoring backup age and introducing additional recovery validation.

## Competencies Demonstrated

- Linux systems administration
- Infrastructure automation
- Service lifecycle management
- Dependency management
- Scheduled task administration
- Centralized logging
- Incident troubleshooting
- Root cause analysis
- Change management
- Backup retention and data integrity
- Operational validation
- Technical documentation
