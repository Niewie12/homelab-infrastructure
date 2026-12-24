# Homelab Infrastructure & IT Operations

## Overview

An ongoing hands-on infrastructure project focused on developing practical skills in systems administration, networking, containerization, automation, information security, and IT service management.

The environment is designed to simulate common enterprise IT responsibilities using repurposed consumer hardware, open-source software, and industry-standard technologies.

The project emphasizes infrastructure design, operational reliability, systematic troubleshooting, controlled change management, and technical documentation.

**Last updated:** December 23, 2026

## Project Objectives

- Build and maintain a functional Linux-based infrastructure environment.
- Deploy and administer containerized applications.
- Implement service monitoring and automated incident notifications.
- Apply network security and DNS filtering principles.
- Develop automated backup and disaster recovery processes.
- Validate infrastructure reliability through controlled testing.
- Practice systematic troubleshooting and root cause analysis.
- Maintain technical documentation and version-controlled configurations.

## Infrastructure

| Component | Specifications | Role |
|---|---|---|
| MacBook Pro (2015) | Intel Core i7, 16 GB RAM, 256 GB SSD | Primary infrastructure host |
| Microsoft Surface Book 2 | Windows 10 Pro | Remote backup storage and Windows administration |
| Wireless LAN | Private home network | Infrastructure connectivity |

## Technology Stack

| Category | Technology |
|---|---|
| Operating Systems | Linux Mint 22.3, Windows 10 Pro |
| Containerization | Docker, Docker Compose |
| Container Management | Portainer |
| Monitoring | Uptime Kuma |
| DNS Filtering | Pi-hole |
| Alerting | Discord Webhooks |
| Linux Automation | Bash |
| Linux Service Management | systemd |
| Linux Scheduling | systemd timers |
| Operational Logging | journald |
| Windows Automation | PowerShell, Task Scheduler |
| Version Control and Documentation | GitHub |
| Network File Sharing | SMB 3.1.1 / CIFS |
| Data Integrity Verification | SHA-256 |
| Backup Storage | Compressed Docker volume archives |

## Infrastructure Architecture

```mermaid
flowchart TD
    Internet[Internet] --> Router[Home Router]
    Router --> Linux[Linux Mint Host]
    Router --> Windows[Windows Backup Host]
    Router --> Client[Mobile Client]

    Linux --> Docker[Docker Engine]
    Docker --> Portainer[Portainer]
    Docker --> Kuma[Uptime Kuma]
    Docker --> Pihole[Pi-hole]

    Client -->|DNS Queries| Pihole
    Kuma -->|DNS Monitoring| Pihole
    Kuma -->|HTTPS Monitoring| Website[External Website]
    Kuma -->|Incident Notifications| Discord[Discord]

    Linux --> Timer[Systemd Daily Timer]
    Timer --> Service[Backup Service]
    Service --> Script[Bash Backup Automation]

    Portainer --> Volume[Persistent Application Volume]
    Volume --> Script

    Script --> Local[Local Backup Storage]
    Local -->|Authenticated SMB TCP 445| Windows
    Script --> Integrity[SHA-256 Verification]
    Script --> Retention[Retention Management]
    Service --> Journal[System Journal]

    Script -. Planned Backup Alerts .-> Discord
```

## Project Status

| Project | Status |
|---|---|
| Linux installation and administration | Operational |
| Kernel and storage troubleshooting | Mitigation implemented |
| Bluetooth recovery automation | Implemented; boot validation pending |
| Docker infrastructure | Operational |
| Container management | Operational |
| Service monitoring and alerting | Tested and operational |
| DNS filtering | Tested and operational |
| Secure network backup storage | Tested and operational |
| Portainer backup automation | Tested and operational |
| Backup integrity and retention management | Tested and operational |
| Isolated application recovery | Successfully validated |
| Scheduled backup automation | Implemented; transient timer tested |
| Unattended backup reliability | Validation and enhancements pending |
| Expanded application backup coverage | Planned |
| Infrastructure security assessment | Planned |

## Implemented Projects

### Linux Administration and Troubleshooting

- Installed and configured Linux Mint on repurposed Apple hardware.
- Investigated intermittent storage I/O errors using kernel logs, filesystem diagnostics, and SMART testing.
- Implemented a kernel rollback as a mitigation and monitored system stability.
- Developed a systemd service to recover an intermittently unavailable Bluetooth controller.
- Configured power management for continuous infrastructure availability.
- Applied Linux service management, dependency configuration, and centralized logging.

### Containerized Infrastructure

- Installed and configured Docker Engine and Docker Compose.
- Deployed Portainer for centralized container management.
- Configured persistent Docker volumes.
- Implemented container restart policies.
- Restricted administrative interfaces to localhost.
- Performed controlled container lifecycle operations and application recovery testing.

### Monitoring and Incident Alerting

- Deployed Uptime Kuma for infrastructure and application availability monitoring.
- Configured HTTPS and DNS service monitoring.
- Implemented retry thresholds to reduce unnecessary alerts.
- Integrated Discord webhooks for outage and recovery notifications.
- Validated alerting through controlled service interruption and recovery testing.
- Identified limitations associated with shared infrastructure failure domains.

### DNS Filtering

- Deployed Pi-hole as a containerized DNS filtering service.
- Configured a DHCP reservation for consistent network addressing.
- Validated DNS resolution and domain blocking using dig.
- Implemented a limited client deployment to minimize the impact of configuration changes.
- Tested service availability and recovery through controlled container outages.

### Backup and Disaster Recovery

Designed and implemented a cross-platform backup and recovery solution using Linux, Docker, Bash, and Windows-based network storage.

Key accomplishments include:

- Configured a dedicated backup account, restricted firewall access, and authenticated SMB storage.
- Implemented secure credential storage and on-demand network filesystem mounting.
- Developed automated cold backups of persistent Portainer application data.
- Implemented local and remote archive storage.
- Implemented SHA-256 integrity verification.
- Established seven-day retention with a minimum of three backup archives.
- Implemented execution locking, error handling, and cleanup safeguards.
- Successfully restored Portainer application data in an isolated recovery environment.
- Integrated backup execution with systemd services and daily timers.
- Established centralized backup execution logging through journald.
- Validated timer-triggered execution without modifying the permanent production schedule.
- Investigated and resolved production backup script errors through root cause analysis and independent data verification.

Proposed recovery objectives:

| Objective | Target |
|---|---|
| Recovery Point Objective (RPO) | 24 hours |
| Recovery Time Objective (RTO) | 4 hours |
| Backup frequency | Daily |
| Retention | Seven days, minimum three archives |

These remain design targets pending sustained unattended operation and complete physical host recovery testing.

**Detailed project documentation:**

- [Backup and Disaster Recovery](backup-and-disaster-recovery/README.md)
- [Isolated Restore Validation](backup-and-disaster-recovery/restore-validation.md)
- [Scheduled Backup Automation](backup-and-disaster-recovery/scheduled-backup-automation.md)

## Technical Competencies

- Linux and Windows systems administration
- Container deployment and lifecycle management
- Docker persistent storage administration
- TCP/IP networking and DNS
- Network service configuration
- SMB/CIFS filesystem integration
- Firewall configuration and access control
- Bash and PowerShell automation
- Linux service and dependency management
- Scheduled task administration
- Infrastructure monitoring and incident management
- Centralized logging and systematic troubleshooting
- Data integrity verification
- Backup automation and retention management
- Business continuity and disaster recovery planning
- Application restoration and operational validation
- Root cause analysis and production change management
- Technical documentation and version control

## Security and Operational Considerations

- Administrative interfaces are restricted where practical.
- DNS filtering is deployed incrementally to limit disruption.
- Credentials, authentication tokens, webhook URLs, and private network identifiers are excluded from public documentation.
- Backup storage uses a dedicated, non-administrative account.
- Remote backup access is restricted through host firewall rules and filesystem permissions.
- Persistent application storage is distinguished from independent backups.
- Backup integrity is verified before retention operations.
- Shared infrastructure failure domains are documented.
- Changes are validated through controlled testing before broader deployment.
- Implemented controls are distinguished from planned or unverified controls.

## Current Development Roadmap

### Backup Reliability

- Validate permanent daily timer execution and activation following a reboot.
- Implement automatic retries for unavailable backup storage.
- Implement backup failure and stale-backup notifications.
- Expand backup coverage to Pi-hole and Uptime Kuma.
- Evaluate additional offline backup storage.

### Infrastructure Security

- Perform a structured infrastructure security assessment.
- Review identity, access, and filesystem permissions.
- Evaluate network segmentation and service exposure.
- Review operating system and container hardening.
- Evaluate encryption and additional backup protection.

### Operational Maturity

- Expand application-specific recovery testing.
- Validate recovery objectives through operational testing.
- Develop repeatable maintenance and incident response procedures.
- Continue documenting infrastructure changes and troubleshooting activities.

## Documentation

Individual project documentation, configuration examples, troubleshooting records, and implementation scripts will be maintained within this repository as the environment develops.

Documentation emphasizes implementation decisions, validation results, known limitations, and lessons learned.

## Disclaimer

This is a personal learning and technical development environment. Configurations are intended for educational purposes and should be evaluated against organizational security, availability, and compliance requirements before enterprise deployment.
