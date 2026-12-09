# Backup Automation and Disaster Recovery Validation

**Last updated:** December 8, 2026  
**Status:** Portainer backup and isolated recovery validated; automated scheduling pending.

## Project Overview

This phase focused on developing a reliable backup workflow for containerized applications, implementing safeguards against data loss, and validating the ability to recover an application from off-host storage.

Portainer was selected as the initial application before expanding the backup process to other containerized services.

## Backup Architecture

The backup workflow was developed using Bash, Docker, SMB/CIFS, and a separate Windows storage host.

The workflow:

1. Acquires an exclusive execution lock.
2. Connects to and validates the remote filesystem.
3. Identifies the Docker volume and original container state.
4. Stops the container to support application-consistent backups.
5. Creates a compressed local archive.
6. Restarts the production container.
7. Validates the archive and calculates its SHA-256 checksum.
8. Transfers the archive to remote storage using a temporary filename.
9. Verifies remote file integrity before finalizing the backup.
10. Applies backup retention policies.
11. Disconnects script-managed mounts and performs cleanup.

## Reliability and Safety Controls

| Control | Purpose |
|---|---|
| Exclusive file locking | Prevent overlapping backup executions |
| Mount validation | Prevent accidental writes to local storage |
| Container state tracking | Preserve the original application state |
| Exit trap | Attempt service recovery and cleanup following script failure |
| Temporary archive extensions | Distinguish incomplete backups from completed backups |
| SHA-256 verification | Detect corruption or changes during transfer |
| Restricted credential permissions | Limit access to SMB credentials |
| Filename validation | Prevent retention logic from targeting unrelated files |
| Minimum recovery points | Preserve at least three completed archives during retention |

## Backup Retention Policy

The retention policy targets completed backups that are at least seven full days old while maintaining a minimum of three recovery points per application.

Expired backups are processed from oldest to newest.

Retention was tested using isolated directories and synthetic files representing different backup ages.

Testing confirmed that:

- Expired backups were selected correctly.
- A minimum of three recovery points was preserved.
- Incomplete archives were excluded.
- Unrelated files were preserved.
- Actual deletion behaved as expected in an isolated test directory.

Production retention logic has been enabled and syntax-checked. Full production execution with the updated retention logic remains pending.

## Disaster Recovery Exercise

### Objective

Demonstrate that a Portainer backup stored on a separate physical device can be retrieved and used to initialize a functional recovery instance without disrupting production services.

### Recovery Procedure

1. Retrieved a completed backup from the Windows SMB share.
2. Compared SHA-256 checksums between the remote archive and the retrieved copy.
3. Created a dedicated Docker recovery volume.
4. Extracted the archive while preserving file ownership and permissions.
5. Created a recovery container using the same image as production.
6. Disabled external container networking.
7. Excluded the production Docker socket from the recovery container.
8. Started the recovered application.
9. Reviewed application initialization logs.
10. Validated HTTPS API responsiveness using the container's network namespace.
11. Confirmed the presence of an administrator account.
12. Used the Portainer password recovery utility against the isolated database.
13. Successfully authenticated against the recovered application.
14. Removed the temporary container, volume, and retrieved archive.

## Recovery Test Results

| Validation | Result |
|---|---|
| Off-host backup retrieval | PASS |
| SHA-256 checksum comparison | PASS |
| Archive extraction | PASS |
| Recovered database initialization | PASS |
| Isolated container startup | PASS |
| HTTPS API responsiveness | PASS |
| Administrator account detection | PASS |
| Administrative password recovery | PASS |
| Authenticated API access | PASS |
| Production service continuity | PASS |
| Recovery environment cleanup | PASS |

## Security Considerations

The recovery instance was intentionally isolated from production infrastructure.

Network isolation and exclusion of the Docker socket reduced the potential impact of the recovery exercise on existing services.

Credentials, private network identifiers, and sensitive backup contents are excluded from public documentation.

## Limitations and Outstanding Work

- Original administrator password preservation was not verified because the original credentials were unavailable.
- Full Docker management functionality was intentionally excluded from the isolated recovery exercise.
- Recovery onto replacement physical hardware has not been tested.
- Automated backup scheduling and missed-backup notifications remain pending.
- Backup coverage must be expanded to Pi-hole and Uptime Kuma.
- Production administrative credential recovery remains outstanding.
- Proposed RPO of 24 hours and RTO of four hours have not yet been formally validated.
- Backup encryption at rest and offline backup storage require further evaluation.

## Technical Competencies Demonstrated

- Linux systems administration
- Bash scripting and error handling
- Docker container and volume management
- SMB/CIFS network storage
- File locking and concurrency control
- Backup lifecycle management
- Data integrity verification
- Network namespace isolation
- REST API authentication
- Disaster recovery testing
- Least-privilege security
- Controlled change management
- Technical documentation

## Lessons Learned

Creating a backup does not establish recoverability. Recovery must be tested independently to demonstrate that archived application data can be used to initialize a functional service.

Isolation, incremental validation, and controlled failure testing reduce operational risk while increasing confidence in infrastructure changes.
