# Homelab Infrastructure & IT Operations

## Overview

An ongoing hands-on infrastructure project focused on developing practical skills in systems administration, networking, containerization, automation, information security, and IT service management.

The environment is designed to simulate common enterprise IT responsibilities using repurposed consumer hardware, open-source software, and industry-standard technologies.

## Project Objectives

- Build and maintain a functional Linux-based infrastructure environment.
- Deploy and administer containerized applications.
- Implement service monitoring and automated incident notifications.
- Apply network security and DNS filtering principles.
- Develop automated backup and disaster recovery processes.
- Practice systematic troubleshooting and root cause analysis.
- Maintain technical documentation and version-controlled configurations.

## Infrastructure

| Component | Specifications | Role |
|---|---|---|
| MacBook Pro (2015) | Intel Core i7, 16 GB RAM, 256 GB SSD | Primary infrastructure host |
| Microsoft Surface Book 2 | Windows 10 Pro | Backup destination and Windows administration |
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
| Linux Service Management | systemd |
| Windows Automation | PowerShell, Task Scheduler |
| Version Control | GitHub |
| Network File Sharing | SMB/CIFS (planned) |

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

    Linux -.->|Planned SMB Backups| Windows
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
| Backup and disaster recovery | In progress |

## Implemented Projects

### Linux Administration and Troubleshooting

- Installed and configured Linux Mint on repurposed Apple hardware.
- Investigated intermittent storage I/O errors using kernel logs, filesystem diagnostics, and SMART testing.
- Implemented a kernel rollback as a mitigation and monitored system stability.
- Developed a systemd service to recover an intermittently unavailable Bluetooth controller.
- Configured power management for continuous infrastructure availability.

### Containerized Infrastructure

- Installed and configured Docker Engine and Docker Compose.
- Deployed Portainer for centralized container management.
- Configured persistent Docker volumes.
- Implemented container restart policies.
- Restricted administrative interfaces to localhost.

### Monitoring and Incident Alerting

- Deployed Uptime Kuma for infrastructure and application availability monitoring.
- Configured HTTPS and DNS service monitoring.
- Implemented retry thresholds to reduce unnecessary alerts.
- Integrated Discord webhooks for outage and recovery notifications.
- Validated alerting through controlled service interruption and recovery testing.

### DNS Filtering

- Deployed Pi-hole as a containerized DNS filtering service.
- Configured a DHCP reservation for consistent network addressing.
- Validated DNS resolution and domain blocking using dig.
- Implemented a limited client deployment to minimize the impact of configuration changes.
- Tested service availability and recovery through controlled container outages.

### Backup and Disaster Recovery

Status: In Progress

- Inventoried persistent application data and Docker volumes.
- Established proposed recovery objectives:
  - Recovery Point Objective (RPO): 24 hours.
  - Recovery Time Objective (RTO): 4 hours, subject to hardware availability and restoration testing.
- Evaluated cross-platform network backup architecture.
- Configured and tested Windows scheduled task execution.
- Investigated task execution failures using Windows event history and return codes.
- Validated scheduled task execution with the laptop lid closed while connected to AC power.
- Identified limitations associated with battery-powered Modern Standby.

Planned implementation includes automated network backups, retention policies, failure notifications, and restoration testing.

## Technical Competencies

- Linux and Windows systems administration
- Container deployment and lifecycle management
- TCP/IP networking and DNS
- Network service configuration
- Bash and PowerShell automation
- Infrastructure monitoring and incident management
- Log analysis and systematic troubleshooting
- Access control and service exposure management
- Business continuity and disaster recovery planning
- Technical documentation and version control

## Security and Operational Considerations

- Administrative interfaces are restricted where practical.
- DNS filtering is deployed incrementally to limit disruption.
- Credentials, authentication tokens, webhook URLs, and private network identifiers are excluded from public documentation.
- Persistent application storage is distinguished from independent backups.
- Shared infrastructure failure domains are documented.
- Changes are validated through controlled testing before broader deployment.

## Documentation

Individual project documentation, configuration examples, troubleshooting records, and implementation scripts will be maintained within this repository as the environment develops.

## Disclaimer

This is a personal learning and technical development environment. Configurations are intended for educational purposes and should be evaluated against organizational security, availability, and compliance requirements before enterprise deployment.
