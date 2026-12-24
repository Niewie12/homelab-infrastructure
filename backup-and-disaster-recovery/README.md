# Backup and Disaster Recovery

## Project Overview

Design and implement an automated backup and recovery solution for a Linux-based Docker homelab using a separate Windows machine as a network storage destination.

The project focuses on data protection, cross-platform interoperability, secure access, infrastructure automation, and disaster recovery planning.

**Status:** Core backup automation implemented and validated — unattended reliability improvements and expanded application coverage ongoing.

**Last updated:** December 23, 2026

## Project Documentation

- [Restore Validation](restore-validation.md)
- [Scheduled Backup Automation](scheduled-backup-automation.md)

## Project Objectives

- [x] Identify persistent Docker application data requiring protection.
- [x] Establish backup storage on a separate physical device.
- [x] Implement automated Portainer volume backups.
- [x] Implement backup integrity verification.
- [x] Implement automated retention management.
- [x] Validate recovery through controlled restoration testing.
- [x] Configure daily backup scheduling.
- [x] Establish centralized execution logging.
- [ ] Validate sustained unattended backup execution.
- [ ] Implement automatic retries and failure notifications.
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

## Recovery Objectives

| Objective | Target |
|---|---|
| Recovery Point Objective (RPO) | 24 hours |
| Recovery Time Objective (RTO) | 4 hours |
| Backup frequency | Daily at 7 PM |
| Retention | Seven days, minimum three archives |
| Backup locations | Local and separate physical device |

Application recovery has been successfully demonstrated through an isolated Portainer restoration test.

The RPO and RTO remain design targets and have not been validated through sustained unattended operation or complete physical host recovery.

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
    J --> K[Retention Management]
    B --> L[System Journal]
    C -. Planned .-> M[Failure Notifications]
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

Additional safeguards include temporary archive filenames, strict Bash error handling, container recovery logic and protection against concurrent execution.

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
- Confirmed production application availability following backup execution.

The permanent timer is configured to initiate backups daily at 7 PM local system time.

See [Scheduled Backup Automation](scheduled-backup-automation.md) for configuration details and production validation results.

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

### Lessons Learned

- Validate resource paths before executing configuration changes.
- Interpret protocol-specific errors before modifying unrelated infrastructure.
- Distinguish network connectivity, authentication, and authorization.
- SMB share names are independent of underlying filesystem paths.
- Validate each infrastructure layer before proceeding with automation.
- Syntax validation does not guarantee operational correctness.
- Independently verify critical data protection operations.
- Minimize production configuration changes during testing.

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
| Permanent daily timer execution | Pending |
| Automatic timer activation after reboot | Pending |
| Automatic retries | Pending |
| Backup failure notifications | Pending |
| Full physical host recovery | Pending |

## Security Considerations

- Dedicated, non-administrative backup account.
- Restricted inbound firewall access.
- Separate SMB and NTFS authorization layers.
- Private network access only.
- Root-owned credential storage with restricted file permissions.
- On-demand remote filesystem mounting.
- No credentials or backup archives stored in public source control.
- Separate physical backup storage.
- Execution locking to prevent overlapping backup operations.
- Archive integrity verification before retention operations.

The backup account requires deletion permissions to support retention management. This introduces a risk if its credentials are compromised.

An additional offline backup is planned to mitigate this exposure. Encryption at rest, SMB encryption enforcement and a detailed permissions audit remain areas for further evaluation.

## Known Limitations

- Automated backup coverage is currently limited to Portainer.
- Backup destination availability depends on Windows power management and network connectivity.
- Scheduled execution while operating on battery power was not reliable during initial testing.
- SMB availability while the destination is sleeping has not been validated.
- Automatic retries and backup failure notifications have not been implemented.
- Persistent timer configuration handles missed scheduled activations but does not retry failed backups.
- Backup archives remain vulnerable to deletion by an authorized or compromised backup account.
- Recovery objectives remain unverified through sustained unattended operation.
- Complete recovery to replacement physical hardware has not been tested.
- Monitoring hosted exclusively on the primary host cannot independently detect complete host failure.

## Next Steps

1. Validate permanent daily timer execution.
2. Validate automatic timer activation following a reboot.
3. Implement availability-aware backup retries.
4. Configure backup failure and stale-backup notifications.
5. Expand backup coverage to Pi-hole and Uptime Kuma.
6. Perform application-specific restoration testing.
7. Evaluate offline backup storage.
8. Conduct a security and permissions assessment.
9. Validate recovery objectives through additional operational testing.

## Technical Competencies Demonstrated

- Windows and Linux systems administration
- PowerShell and Bash scripting
- TCP/IP networking
- DHCP management
- Firewall configuration
- SMB and
