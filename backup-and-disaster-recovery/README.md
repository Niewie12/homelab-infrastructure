# Backup and Disaster Recovery

## Project Overview

Design and implement an automated backup and recovery solution for a Linux-based Docker homelab using a separate Windows machine as a network storage destination.

The project focuses on data protection, cross-platform interoperability, secure access, infrastructure automation, operational resilience, and disaster recovery planning.

**Status:** Core backup automation, automatic recovery, and centralized monitoring implemented and validated — sustained unattended reliability and expanded application coverage ongoing.

**Last updated:** December 29, 2026

## Project Documentation

- [Restore Validation](restore-validation.md)
- [Scheduled Backup Automation](scheduled-backup-automation.md)
- [Backup Monitoring and Resilience](backup-monitoring-and-resilience.md)

## Project Objectives

- [x] Identify persistent Docker application data requiring protection.
- [x] Establish backup storage on a separate physical device.
- [x] Implement automated Portainer volume backups.
- [x] Implement backup integrity verification.
- [x] Implement automated retention management.
- [x] Validate recovery through controlled restoration testing.
- [x] Configure daily backup scheduling.
- [x] Establish centralized execution logging.
- [x] Validate permanent timer execution and activation following reboot.
- [x] Implement and validate automatic retries.
- [x] Demonstrate automatic recovery following temporary destination unavailability.
- [x] Implement backup freshness monitoring and notifications.
- [x] Validate monitoring failure isolation.
- [ ] Validate sustained unattended backup reliability.
- [ ] Expand backup coverage to remaining Docker applications.
- [ ] Evaluate additional offline backup storage.

## Infrastructure

| Component | Technology |
|---|---|
| Primary host | Linux Mint |
| Application infrastructure | Docker |
| Backup destination | Windows 10 Pro |
| File-sharing protocol | SMB 3.1.1 / CIFS |
| Transport | TCP 445 |
| Network | Private wireless LAN |
| Authentication | Dedicated local service account |
| Administration | PowerShell and Bash |
| Network addressing | DHCP reservations |
| Automation | Bash |
| Scheduling | systemd timers |
| Service management | systemd |
| Operational logging | journald |
| Integrity verification | SHA-256 |
| Retry management | systemd restart policy and start rate limiting |
| Monitoring | Uptime Kuma |
| Notifications | Discord |
| Monitoring integration | HTTP Push heartbeat using curl |
| Credential management | Restricted root-owned configuration files |

## Recovery Objectives

| Objective | Target |
|---|---|
| Recovery Point Objective (RPO) | 24 hours |
| Recovery Time Objective (RTO) | 4 hours |
| Backup frequency | Daily at 7 PM |
| Retry interval | 15 minutes |
| Retry policy | Four permitted starts within a two-hour rate limit window |
| Backup freshness threshold | 24 hours |
| Retention | Seven days, minimum three archives |
| Backup locations | Local and separate physical device |

Application recovery has been successfully demonstrated through an isolated Portainer restoration test.

Automatic backup recovery has also been demonstrated following temporary remote destination unavailability.

The RPO and RTO remain design targets. The RPO has previously been exceeded due to prolonged destination unavailability, and complete physical host recovery has not been tested.

## Architecture

```mermaid
flowchart TD
    A[Systemd Daily Timer] --> B[Systemd Backup Service]
    B --> C[Bash Backup Automation]
    D[Docker Persistent Volume] --> C
    C --> E[Local Backup Archive]
    E --> F[SMB TCP 445]
    F --> G[Restricted Windows Firewall]
    G --> H[Authenticated SMB Share]
    H --> I[Windows Backup Storage]
    E --> J[SHA-256 Verification]
    I --> J
    J --> K[Retention Management and Cleanup]
    K --> M{Successful Script Exit?}
    B --> L[System Journal]
    M -->|Yes| N[ExecStartPost Heartbeat]
    M -->|No| O[Systemd Retry Policy]
    C -->|Execution Failure| O
    O -->|Start Permitted| B
    O -->|Rate Limit Reached| P[Stop Retry Attempts]
    N --> Q[Uptime Kuma Push Monitor]
    Q --> R{Heartbeat Overdue?}
    R -->|Yes| S[Discord Alert]
    R -->|No| T[Healthy Monitor]
    N -->|Request Failure| L
```

## Implementation

### Phase 1: Recovery Planning

- Identified persistent Docker volumes requiring protection.
- Evaluated recovery objectives and retention requirements.
- Selected a physically separate Windows device as the backup destination.
- Evaluated Windows sleep states and scheduled task execution.
- Validated scheduled task execution with the laptop lid closed while connected to AC power.

### Phase 2: Secure Backup Destination

- Created a dedicated, non-administrative Windows account.
- Configured NTFS Modify permissions.
- Configured SMB Change permissions.
- Changed the trusted home network profile from Public to Private.
- Created a dedicated inbound firewall rule restricting TCP 445 access to the Linux host.
- Configured DHCP reservations for both devices.
- Avoided internet-facing port forwarding.

### Phase 3: Linux Connectivity

Installed the necessary SMB client and filesystem utilities:

```bash
sudo apt install smbclient cifs-utils
```

Validated TCP connectivity:

```bash
nc -vz -w 5 <BACKUP_HOST_IP> 445
```

Established an authenticated SMB session:

```bash
smbclient //<BACKUP_HOST_IP>/HomelabBackups -U <BACKUP_ACCOUNT>
```

Successfully validated directory listing, creation, deletion, and file upload.

### Phase 4: Filesystem Integration

- Configured restricted, root-owned SMB credential storage.
- Established a dedicated Linux mount point.
- Validated SMB 3.1.1 filesystem mounting.
- Applied filesystem mount security options.
- Implemented automated mount and unmount operations.
- Implemented filesystem validation to prevent backups from being written to an unintended local directory.

The remote filesystem is mounted on demand rather than remaining permanently connected.

### Phase 5: Backup Automation

Developed a Bash script to automate Portainer volume backups.

The script performs the following operations:

1. Acquires an exclusive execution lock.
2. Connects to and validates remote storage.
3. Identifies the Docker volume and original container state.
4. Stops the container to create a cold backup.
5. Creates a compressed local archive.
6. Restarts the container.
7. Validates the archive and calculates its SHA-256 checksum.
8. Transfers the archive to remote storage.
9. Verifies remote archive integrity.
10. Applies retention policies.
11. Performs filesystem cleanup.
12. Returns an appropriate execution status.

Additional safeguards include temporary archive filenames, strict Bash error handling, container recovery logic, and protection against concurrent execution.

### Phase 6: Retention Management

Implemented automated retention management for both local and remote backup storage.

The retention policy:

- Removes regular backup archives at least seven full days old.
- Preserves a minimum of three regular backup archives.
- Removes eligible archives in chronological order, oldest first.
- Excludes unrelated files and manually created recovery archives.
- Executes only after successful remote archive verification.

Retention behavior was validated using isolated test files and subsequent production execution.

The minimum recovery point requirement is based on archive count, not distinct backup dates.

### Phase 7: Disaster Recovery Validation

Performed a controlled Portainer restoration using an existing remote backup archive.

The recovery process included:

- Retrieving an archive from remote storage.
- Verifying archive integrity.
- Creating an isolated Docker volume.
- Restoring archived application data.
- Deploying a separate Portainer container using the restored volume.
- Validating application startup and API availability.
- Validating authenticated API access following an isolated credential reset.
- Removing temporary recovery resources without modifying production data.

Production infrastructure remained unaffected during the recovery test.

See [Restore Validation](restore-validation.md) for detailed documentation.

### Phase 8: Scheduling and Service Management

Integrated the backup script with native Linux service management.

- Created a dedicated systemd oneshot service.
- Configured Docker and network startup dependencies.
- Configured a persistent daily systemd timer.
- Enabled timer activation during system startup.
- Established centralized execution logging through journald.
- Validated manual service execution.
- Validated scheduled execution using a transient systemd timer.
- Validated permanent daily timer execution.
- Validated automatic timer activation following a system reboot.
- Confirmed production application availability following backup execution.

The permanent timer is configured to initiate backups daily at 7 PM local system time.

The persistent timer allows missed scheduled activations to be processed following system startup. Failed backup execution is handled separately through the systemd restart policy.

See [Scheduled Backup Automation](scheduled-backup-automation.md) for configuration details and production validation results.

### Phase 9: Backup Monitoring and Resilience

**Status:** Implemented and validated — December 29, 2026

Extended the automated backup infrastructure with automatic failure recovery, centralized backup freshness monitoring, and secure heartbeat reporting.

#### Automatic Retry Management

Implemented a systemd service drop-in configuration to retry failed backup operations.

```ini
[Unit]
StartLimitIntervalSec=2h
StartLimitBurst=4

[Service]
Restart=on-failure
RestartSec=15min
```

This configuration permits automatic retries at 15-minute intervals while limiting service starts within a two-hour window.

The start rate limit prevents indefinite retry execution when the backup destination remains unavailable.

The policy was initially validated through an isolated transient systemd service and subsequently confirmed through production journal entries.

#### Automatic Production Recovery

On December 29, 2026, the production backup service successfully recovered from temporary SMB destination unavailability.

| Time | Event |
|---|---|
| 19:00 | Scheduled backup failed |
| 19:15 | First automatic retry failed |
| Before 19:30 | Remote destination restored |
| 19:30 | Second automatic retry succeeded |

The successful retry completed archive creation, integrity verification, remote transfer, retention management, and filesystem cleanup.

No manual restart of the backup service was required.

#### Backup Freshness Monitoring

Integrated the backup service with the existing Uptime Kuma monitoring infrastructure.

| Setting | Configuration |
|---|---|
| Monitor name | Portainer Backup Freshness |
| Monitor type | Push |
| Heartbeat interval | 86400 seconds |
| Retries | 0 |
| Notification platform | Discord |

The monitoring system expects a successful heartbeat within a 24-hour interval, aligning with the project's recovery point objective.

Unlike conventional polling monitors, the Push monitor depends on the backup service reporting successful completion.

This monitoring pattern is commonly referred to as dead man's switch monitoring.

#### Secure Monitoring Integration

The monitoring endpoint and authentication token are stored in a restricted configuration file:

```text
/etc/homelab/backup-heartbeat.conf
```

The configuration file is owned by root with permissions of `600`.

A separate systemd drop-in configuration integrates the heartbeat request with the existing backup service:

```ini
[Service]
ExecStartPost=-/usr/bin/curl --config /etc/homelab/backup-heartbeat.conf
```

The heartbeat executes only after successful completion of the oneshot backup script, including its cleanup operations.

The monitoring request has a maximum execution time of ten seconds.

The leading hyphen prevents a failed monitoring request from causing the overall backup service to report failure.

This provides failure isolation between backup execution and monitoring delivery.

#### Monitoring Validation

- Validated successful heartbeat delivery following production backup execution.
- Validated missed-heartbeat detection using an isolated Push monitor.
- Confirmed Discord outage notifications.
- Confirmed Discord recovery notifications.
- Validated secondary command failure isolation using a transient systemd service.
- Confirmed production container availability following implementation.
- Confirmed continued backup timer operation and filesystem cleanup.

See [Backup Monitoring and Resilience](backup-monitoring-and-resilience.md) for detailed implementation and validation documentation.

## Incident Troubleshooting

### Incident 1: SMB Share Connection Failure

**Observed error:**

```text
NT_STATUS_BAD_NETWORK_NAME
```

#### Investigation

1. Confirmed successful TCP connectivity to port 445.
2. Identified that the SMB server was responding.
3. Inspected registered SMB shares using PowerShell.
4. Discovered that the intended backup share was not registered.
5. Attempted share creation and encountered Windows System Error 2.
6. Investigated the filesystem and identified an incorrect assumed directory path.
7. Located and validated the actual backup directory using `Test-Path`.
8. Created the SMB share using the verified directory path.
9. Retested the original Linux connection successfully.

#### Resolution

Created the SMB share through PowerShell:

```powershell
New-SmbShare -Name "HomelabBackups" `
-Path "<VERIFIED_BACKUP_DIRECTORY>" `
-ChangeAccess "$env:COMPUTERNAME\<BACKUP_ACCOUNT>"
```

Validated the registered share:

```powershell
Get-SmbShare | Format-Table Name, Path
```

The issue was resolved through server-side configuration changes without modifying the Linux client.

### Incident 2: Duplicate Backup Execution Logic

During production backup execution, the script returned an error after successfully transferring and verifying the remote archive.

Investigation identified duplicated script instructions that attempted to rename an already finalized temporary archive.

Corrective actions included:

- Removing duplicated execution logic.
- Consolidating retention operations.
- Adding remote filesystem revalidation.
- Independently verifying the remote archive using Windows PowerShell.
- Confirming expected retention behavior.
- Successfully re-executing the corrected script.
- Verifying application availability and filesystem cleanup.

### Incident 3: Remote Backup Destination Unavailability

Following deployment of the permanent backup timer, multiple scheduled backup executions failed because the Windows backup destination was unavailable.

Observed errors included:

```text
Network is unreachable
No route to host
Operation now in progress
```

#### Investigation

- Reviewed scheduled backup execution history through journald.
- Confirmed that the permanent systemd timer was activating as configured.
- Identified that failures occurred during remote filesystem mounting.
- Confirmed that the backup script exited before stopping the production container.
- Restored remote destination availability.
- Validated TCP connectivity and successful backup execution.

#### Resolution

Implemented automatic retries through the systemd restart policy and configured start rate limiting to prevent indefinite execution attempts.

Production testing subsequently confirmed:

- Automatic retry execution following failed backup attempts.
- Enforcement of the configured start rate limit.
- Continued operation of future scheduled backup cycles.
- Successful automatic recovery after remote destination availability was restored.

Backup freshness monitoring was also implemented to provide notification when successful backup execution has not been reported within the configured interval.

These improvements reduce the operational impact of temporary destination outages but do not eliminate the underlying availability dependency.

### Lessons Learned

- Validate resource paths before executing configuration changes.
- Interpret protocol-specific errors before modifying unrelated infrastructure.
- Distinguish network connectivity, authentication, and authorization.
- SMB share names are independent of underlying filesystem paths.
- Validate each infrastructure layer before proceeding with automation.
- Syntax validation does not guarantee operational correctness.
- Independently verify critical data protection operations.
- Minimize production configuration changes during testing.
- Distinguish scheduled execution from successful execution.
- Design retry policies with appropriate intervals and execution limits.
- Validate automatic recovery without manually restarting the affected automation.
- Report verified outcomes rather than merely reporting process execution.
- Separate monitoring failures from primary operational failures.
- Use isolated fault injection to validate failure-handling mechanisms.
- Evaluate shared infrastructure failure domains when designing monitoring solutions.

## Validation Results

| Test | Result |
|---|---|
| Windows scheduled task execution on AC power | Passed |
| TCP 445 connectivity | Passed |
| SMB authentication | Passed |
| Directory listing | Passed |
| Directory creation | Passed |
| Directory deletion | Passed |
| Linux-to-Windows file upload | Passed |
| File content verification | Passed |
| On-demand SMB filesystem mounting | Passed |
| Automated Portainer backup execution | Passed |
| Local archive validation | Passed |
| Remote SHA-256 verification | Passed |
| Independent Windows checksum verification | Passed |
| Retention automation | Passed |
| Minimum archive preservation | Passed |
| Concurrent execution protection | Passed |
| Container recovery following simulated script failure | Passed |
| Isolated Portainer restoration | Passed |
| Systemd service execution | Passed |
| Centralized execution logging | Passed |
| Transient timer-triggered execution | Passed |
| Permanent timer configuration and activation | Passed |
| Post-backup application availability | Passed |
| Permanent daily timer execution | Passed |
| Automatic timer activation after reboot | Passed |
| Automatic retry execution | Passed |
| Production start rate limit enforcement | Passed |
| Automatic recovery following destination unavailability | Passed |
| Monitoring credential ownership and permissions | Passed |
| Systemd monitoring configuration validation | Passed |
| Production backup heartbeat delivery | Passed |
| Missed-heartbeat Discord notification | Passed — isolated test |
| Heartbeat recovery notification | Passed — isolated test |
| Monitoring failure isolation | Passed — isolated test |
| Post-implementation container health | Passed |
| Continued backup timer operation | Passed |
| Remote filesystem cleanup | Passed |
| Full 24-hour production heartbeat expiration | Pending |
| Sustained unattended backup reliability | Pending |
| Full physical host recovery | Pending |

## Security Considerations

- Dedicated, non-administrative backup account.
- Restricted inbound firewall access.
- Separate SMB and NTFS authorization layers.
- Private network access only.
- Root-owned SMB credential storage with restricted file permissions.
- Root-owned monitoring credential storage with restricted file permissions.
- Monitoring authentication token excluded from service command-line arguments.
- On-demand remote filesystem mounting.
- No credentials or backup archives stored in public source control.
- Separate physical backup storage.
- Execution locking to prevent overlapping backup operations.
- Archive integrity verification before retention operations.
- Start rate limiting to prevent indefinite retry execution.
- Monitoring request timeouts to prevent indefinite execution delays.
- Failure isolation between backup operations and monitoring delivery.

The backup account requires deletion permissions to support retention management. This introduces a risk if its credentials are compromised.

An additional offline backup is planned to mitigate this exposure.

Encryption at rest, SMB encryption enforcement, and a detailed permissions audit remain areas for further evaluation.

## Known Limitations

- Automated backup coverage is currently limited to Portainer.
- Backup destination availability depends on Windows power management and network connectivity.
- Scheduled execution while operating on battery power was not reliable during initial testing.
- SMB availability while the destination is sleeping has not been validated.
- Automatic recovery depends on the remote destination becoming available before retry attempts are exhausted.
- Systemd start rate limiting applies within a configured time window rather than implementing a strict per-job retry counter.
- Persistent timer configuration handles missed scheduled activations; failed executions are handled separately through the restart policy.
- Backup archives remain vulnerable to deletion by an authorized or compromised backup account.
- The 24-hour recovery point objective has previously been exceeded due to prolonged destination unavailability.
- Recovery objectives remain unverified through sustained unattended operation.
- Complete recovery to replacement physical hardware has not been tested.
- Monitoring hosted exclusively on the primary host cannot independently detect complete host failure.
- A successful backup with an unsuccessful heartbeat request may generate an overdue alert.
- A successful backup occurring slightly later than the previous day's backup may generate a temporary freshness alert.
- The full 24-hour production heartbeat expiration has not yet been observed.
- Backup freshness monitoring confirms reported successful execution, not continuous archive integrity or recoverability.
- Cleanup logic cannot guarantee container recovery following abrupt physical power loss or forced process termination.

## Next Steps

1. Validate sustained unattended backup reliability.
2. Observe production backup freshness monitoring over multiple scheduled backup cycles.
3. Improve remote backup destination availability.
4. Expand backup coverage to Pi-hole and Uptime Kuma.
5. Perform application-specific restoration testing.
6. Evaluate offline backup storage.
7. Evaluate independent external infrastructure monitoring.
8. Conduct a comprehensive security and permissions assessment.
9. Validate recovery objectives through additional operational testing.
10. Establish periodic backup integrity and restoration validation procedures.

## Technical Competencies Demonstrated

- Windows and Linux systems administration
- PowerShell and Bash scripting
- TCP/IP networking
- DHCP management
- Firewall configuration
- SMB and CIFS filesystem integration
- Identity and access management
- Secure credential management
- Docker container and volume administration
- Backup automation
- Archive integrity verification
- Automated retention management
- Disaster recovery planning
- Application restoration testing
- Systemd service and timer management
- Centralized operational logging
- Automatic retry and recovery management
- Infrastructure monitoring and alerting
- HTTP-based service integration
- Failure isolation
- Fault injection and controlled testing
- Production incident investigation
- Root cause analysis
- Infrastructure resilience planning
- Technical documentation
