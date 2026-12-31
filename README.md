# A+ Master Practical Lab

## Project Overview

The A+ Master Practical Lab is an ongoing, hands-on technical
training project designed to strengthen foundational IT Support,
Help Desk, Desktop Support, and Field Technician skills.

The project combines CompTIA A+ aligned concepts with practical
Windows administration, hardware diagnostics, PowerShell,
system maintenance, and simulated help desk scenarios.

All completed practical exercises include technical documentation,
verification results, commands, lessons learned, and supporting
evidence where applicable.

---

## Project Objectives

- Strengthen computer hardware identification and troubleshooting.
- Develop practical Windows diagnostic and recovery skills.
- Improve PowerShell administration capabilities.
- Practice systematic IT troubleshooting methodologies.
- Develop professional help desk ticket documentation.
- Reinforce user data protection and escalation procedures.
- Demonstrate job-ready technical support skills.

---

## Lab Environment

| Component | Specification |
|---|---|
| Workstation | HOST01 |
| Manufacturer | Dell |
| Model | Dell Tower ECT1250 |
| Host Operating System | Windows 11 Home |
| Processor | Intel Core Ultra 7 265 |
| Memory | 64 GB DDR5 |
| Storage | 2 TB NVMe SSD |
| Firmware | UEFI |
| Administration Tools | Windows GUI, CMD and PowerShell |
| Virtualization Platform | VMware Workstation |
| Virtual Workstations | WIN01 and ADMINPC01 |
| Guest Operating System | Windows 11 Pro |
| Enterprise Services | Active Directory and DNS |

---

## Project Roadmap

| Module | Title | Status |
|---|---|---|
| 01 | Hardware and Firmware | Completed |
| 02 | Hardware Diagnostics | Completed |
| 03 | Windows Startup and System Recovery | Completed |
| 04 | Drivers and Devices | Completed |
| 05 | Printers and Peripherals | Completed |
| 06 | Workstation Deployment | Planned |
| 07 | Microsoft 365 Support | Planned |
| 08 | System Performance | Planned |
| 09 | Endpoint Networking | Planned |
| 10 | Help Desk Simulations | Planned |
| 11 | PowerShell Scripts | Planned |
| 12 | Final Project Report | Planned |

Interview preparation and career-readiness activities
will complement the practical exercises throughout
the project.

---

## Completed Modules

### Module 01 — Hardware and Firmware

Practical activities:

- Computer hardware inventory and identification
- CPU and memory identification
- Motherboard and firmware identification
- BIOS and UEFI verification
- Secure Boot verification
- Device Manager inspection
- Peripheral device identification
- PowerShell hardware inventory

[View Module 01 Documentation](./Module-01-Hardware-and-Firmware/)

### Module 02 — Hardware Diagnostics

Practical activities:

- Memory configuration verification
- Windows Memory Diagnostic
- Event Viewer diagnostic verification
- PowerShell memory diagnostic verification
- Storage device identification
- Disk performance monitoring
- Storage capacity verification
- Physical disk health assessment
- NTFS file system diagnostics
- SSD optimization and TRIM verification

Simulated troubleshooting tickets:

| Ticket ID | Description |
|---|---|
| STORAGE-001 | Slow workstation performance |
| STORAGE-002 | Insufficient disk space |
| STORAGE-003 | Suspected storage device failure |

[View Module 02 Documentation](./Module-02-Hardware-Diagnostics/)

### Module 03 — Windows Startup and System Recovery

**Status:** Completed — 9/9 practical tasks

Practical activities:

- Windows Recovery Environment (WinRE)
- Windows Safe Mode
- System Restore and Restore Points
- Windows Startup Repair
- System File Repair using SFC and DISM
- Disk Error Checking using CHKDSK
- Windows Update Recovery
- Reset This PC and Recovery Options
- Windows Recovery Support Ticket

Troubleshooting activities:

- System recovery diagnostics
- Windows startup troubleshooting
- Windows system file integrity verification
- Active Directory secure channel repair

Practical achievement:

Identified and resolved a broken Active Directory secure channel
on a domain-joined Windows 11 workstation using Event Viewer,
PowerShell, domain controller discovery, and targeted repair.

Successful secure channel operation was independently verified
following a system restart. Startup NETLOGON events were also
reviewed, with continued monitoring recommended.

[View Module 03 Documentation](./Module-03-Windows-Startup-and-System-Recovery/)

### Module 04 — Drivers and Devices

**Status:** Completed — 9/9 practical tasks

Practical activities:

- Device Manager and hardware identification
- Driver properties and hardware ID inspection
- Manufacturer driver and firmware verification
- Driver uninstallation and reinstallation
- Hardware device enablement and disablement
- Windows Driver Store inspection and driver backup
- Device error identification and resolution
- Driver inventory using PowerShell and CMD
- Driver and device troubleshooting support ticket

Troubleshooting activities:

- Device Manager Code 22 identification and recovery
- Audio device troubleshooting
- Network adapter disablement and recovery
- Driver package inspection and backup
- Driver compatibility assessment
- Digital signature and SHA-256 integrity verification concepts
- PowerShell CIM queries and object filtering
- CSV diagnostic reporting
- Redirected folder path troubleshooting
- Windows audio service diagnostics and recovery

Practical achievements:

Successfully diagnosed and recovered deliberately disabled
hardware devices using Device Manager and PowerShell.

Inspected the Windows Driver Store and exported third-party
driver packages using PnPUtil.

Restored a disabled network adapter and validated link status,
IP configuration, and network connectivity.

Generated a structured driver inventory containing 192 records
and successfully exported the information to CSV.

Diagnosed a directory path error caused by Desktop folder
redirection and resolved the issue by identifying the actual
configured Desktop location.

Investigated a simulated audio failure in which Device Manager
and PowerShell continued to report a normal audio device status.

Identified the stopped Windows Audio service as the root cause
and restored audio functionality without reinstalling the
driver or restarting the workstation.

Both technical recovery and audible playback were verified.

[View Module 04 Documentation](./Module-04-Drivers-and-Devices/)

---

## Technologies and Tools

- Windows 11
- Windows PowerShell
- Command Prompt
- Task Manager
- Device Manager
- System Information
- Event Viewer
- Windows Memory Diagnostic
- File Explorer
- CHKDSK
- FSUTIL
- Disk Cleanup
- Storage Sense
- Optimize Drives
- VMware Workstation
- Windows Recovery Environment (WinRE)
- System Restore
- Windows Startup Repair
- System File Checker (SFC)
- Deployment Image Servicing and Management (DISM)
- Windows Update
- Active Directory
- NETLOGON
- CIM and WMI
- Dell Support
- Windows Driver Store
- PnPUtil
- DriverQuery
- Windows Service Management
- Windows Sound Control Panel
- CSV diagnostic reporting

---

## Technical Skills Demonstrated

### Hardware and System Diagnostics

- Computer hardware identification
- Windows endpoint diagnostics
- Hardware and firmware verification
- Memory and storage troubleshooting
- System performance monitoring
- File system diagnostics
- Storage maintenance

### Windows Startup and System Recovery

- Windows startup troubleshooting
- Windows Recovery Environment (WinRE)
- System Restore and recovery points
- Windows system file integrity verification
- Windows Update troubleshooting and recovery
- Active Directory secure channel troubleshooting
- Windows event log analysis
- Post-repair system validation

### Drivers and Device Administration

- Hardware ID interpretation
- Driver compatibility assessment
- Driver version and provider verification
- Device Manager error code troubleshooting
- Driver uninstallation and reinstallation
- Hardware device enablement and disablement
- Windows Driver Store inspection
- Driver package backup
- Network adapter diagnostics and recovery
- Windows audio service troubleshooting

### PowerShell Administration

- PowerShell-based system and hardware inventory
- CIM queries
- Object filtering and property selection
- PowerShell pipeline operations
- Variable and path management
- CSV export and import
- Diagnostic report validation
- Windows service inspection and recovery

### Professional IT Support

- User data protection
- Technical escalation
- Help desk troubleshooting
- Root cause analysis
- Least-disruptive corrective action
- Functional verification
- Technical documentation
- Professional support-ticket management

---

## Troubleshooting Methodology

1. Identify the reported problem.
2. Establish a diagnostic baseline.
3. Identify probable causes.
4. Select appropriate diagnostic tools.
5. Protect user data when necessary.
6. Implement appropriate corrective actions.
7. Verify system functionality.
8. Document findings and resolutions.

---

## Documentation Standards

Each completed module may include:

- Practical reports
- Commands and parameter explanations
- Lessons learned
- Troubleshooting tickets
- Verification screenshots

Documentation and screenshots are maintained separately.
Screenshots are organized by individual tasks to provide
traceable technical evidence without cluttering the
practical reports.

Actual diagnostic results are distinguished from simulated
troubleshooting scenarios.

Sensitive information is excluded from public documentation.

---

## Project Status

**Status:** In Progress

**Started:** December 2026

**Completed Modules:** 01, 02, 03, and 04

**Overall Progress:** 4 of 12 modules (33.3%)

**Latest Milestone:** Module 04 — Drivers and Devices

**Next Module:** Module 05 — Printers and Peripherals

This repository will be updated progressively as additional
practical modules are completed.

---

## Author

**Benvindo Kiazayamoko**

CompTIA Security+ Certified

Cybersecurity | IT Support | Windows Administration

GitHub: https://github.com/Ben03-Lab

---

## Disclaimer

This project is an independent, CompTIA A+ aligned practical
training initiative conducted in a personal lab environment.

It is not an official CompTIA training course or a claim
of CompTIA A+ certification.