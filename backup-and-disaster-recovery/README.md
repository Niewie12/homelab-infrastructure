# Backup and Disaster Recovery

## Project Overview

Design and implement an automated backup and recovery solution for a Linux-based Docker homelab using a separate Windows machine as a network storage destination.

The project focuses on data protection, cross-platform interoperability, secure access, automation, and disaster recovery planning.

**Status:** In progress — backup destination and SMB connectivity validated.

## Project Objectives

- Protect persistent Docker application data.
- Store backups on a separate physical device.
- Automate daily backup execution.
- Implement a seven-day backup retention policy.
- Monitor backup execution and failures.
- Validate recovery through controlled restoration testing.

## Infrastructure

| Component | Technology |
|---|---|
| Primary host | Linux Mint |
| Backup destination | Windows 10 Pro |
| File-sharing protocol | SMB |
| Transport | TCP 445 |
| Network | Private wireless LAN |
| Authentication | Dedicated local service account |
| Administration | PowerShell and Bash |
| Network addressing | DHCP reservations |

## Proposed Recovery Objectives

| Objective | Target |
|---|---|
| Recovery Point Objective (RPO) | 24 hours |
| Recovery Time Objective (RTO) | 4 hours |
| Backup frequency | Daily |
| Retention | Seven daily backups |

These are design targets and have not yet been validated through recovery testing.

## Architecture

```mermaid
flowchart TD
    A[Linux Docker Host] --> B[Persistent Docker Volumes]
    B --> C[Planned Backup Automation]
    C --> D[SMB TCP 445]
    D --> E[Restricted Windows Firewall]
    E --> F[Authenticated SMB Share]
    F --> G[Windows Backup Storage]
    C -. Planned .-> H[Failure Notifications]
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

## Incident Troubleshooting

### Incident: SMB Share Connection Failure

**Observed error:**

```text
NT_STATUS_BAD_NETWORK_NAME
```

### Investigation

1. Confirmed successful TCP connectivity to port 445.
2. Identified that the SMB server was responding.
3. Inspected registered SMB shares using PowerShell.
4. Discovered that the intended backup share was not registered.
5. Attempted share creation and encountered Windows System Error 2.
6. Investigated the filesystem and identified an incorrect assumed directory path.
7. Located and validated the actual backup directory using `Test-Path`.
8. Created the SMB share using the verified directory path.
9. Retested the original Linux connection successfully.

### Resolution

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

### Lessons Learned

- Validate resource paths before executing configuration changes.
- Interpret protocol-specific error messages before modifying unrelated infrastructure.
- Distinguish network connectivity, authentication, and authorization.
- SMB share names are independent of underlying filesystem paths.
- Validate each infrastructure layer before proceeding with automation.

## Validation Results

| Test | Result |
|---|---|
| Scheduled task execution on AC power | Passed |
| TCP 445 connectivity | Passed |
| SMB authentication | Passed |
| Directory listing | Passed |
| Directory creation | Passed |
| Directory deletion | Passed |
| Linux-to-Windows file upload | Passed |
| File content verification | Passed |
| Persistent filesystem mount | Pending |
| Automated backup execution | Pending |
| Backup integrity verification | Pending |
| Retention automation | Pending |
| Disaster recovery testing | Pending |

## Security Considerations

- Least-privilege service account.
- Restricted inbound firewall access.
- Separate SMB and NTFS authorization layers.
- Private network access only.
- No credentials stored in public source control.
- Separate physical backup storage.

The backup account requires deletion permissions to support retention management. This introduces a risk if its credentials are compromised. An additional offline backup is planned to mitigate this exposure.

## Known Limitations

- Backup destination availability depends on Windows power management and network connectivity.
- Scheduled execution while operating on battery power was not reliable during initial testing.
- SMB availability while the destination is sleeping has not been validated.
- Recovery objectives remain unverified.
- Application-consistent backups and restoration procedures have not yet been implemented.

## Next Steps

- Configure secure SMB credential storage.
- Implement a Linux SMB mount.
- Develop application-consistent Docker volume backups.
- Implement backup integrity verification.
- Automate scheduling, retries, and retention.
- Configure backup failure notifications.
- Perform controlled restoration testing.
- Evaluate offline backup storage.

## Technical Competencies Demonstrated

- Windows and Linux administration
- PowerShell and Bash
- TCP/IP networking
- DHCP management
- Firewall configuration
- SMB and NTFS permissions
- Identity and access management
- Cross-platform interoperability
- Systematic incident troubleshooting
- Disaster recovery planning
- Technical documentation and version control
