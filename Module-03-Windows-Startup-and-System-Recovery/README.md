# Module 03 — Windows Startup and System Recovery

## Module Overview

This module is part of the A+ Master Practical Lab, an
independent, hands-on technical training project designed
to strengthen IT Support, Help Desk, Desktop Support,
and Field Technician skills.

The module focuses on Windows startup troubleshooting,
system recovery, operating system diagnostics, system
file integrity, and structured corrective actions.

---

## Module Status

- Status: Completed
- Completion Date: December 21, 2026
- Practical Tasks Completed: 9 of 9
- Operating System: Windows 11 Pro
- Environment: Personal Enterprise Homelab

---

## Lab Environment

| Component | Specification |
|---|---|
| Virtualization Platform | VMware Workstation |
| Workstation | WIN01 |
| Operating System | Windows 11 Pro |
| Domain Environment | Active Directory |
| Domain Controller | DC01 |
| Administration Tools | Windows GUI and PowerShell |

---

## Learning Objectives

- Understand Windows startup and recovery mechanisms.
- Navigate the Windows Recovery Environment.
- Troubleshoot Windows startup and operating system issues.
- Understand System Restore and recovery options.
- Verify Windows system file integrity.
- Perform file system diagnostics.
- Investigate Windows system events.
- Apply appropriate corrective actions.
- Validate system functionality following repairs.
- Document technical findings and troubleshooting procedures.

---

## Completed Practical Tasks

| Task | Description | Status |
|---|---|---|
| 01 | Windows Recovery Environment (WinRE) | Completed |
| 02 | Windows Safe Mode | Completed |
| 03 | System Restore and Restore Points | Completed |
| 04 | Windows Startup Repair | Completed |
| 05 | System File Repair Using SFC and DISM | Completed |
| 06 | Disk Error Checking Using CHKDSK | Completed |
| 07 | Windows Update Recovery | Completed |
| 08 | Reset This PC and Recovery Options | Completed |
| 09 | Windows Recovery Support Ticket | Completed |

---

## Technologies and Tools

- Windows 11
- Windows Recovery Environment (WinRE)
- Windows Safe Mode
- System Restore
- Windows Startup Repair
- System File Checker (SFC)
- Deployment Image Servicing and Management (DISM)
- CHKDSK
- Windows Update
- Event Viewer
- Windows PowerShell
- Common Information Model (CIM)
- Active Directory
- NETLOGON
- NLTEST
- VMware Workstation

---

## Practical Troubleshooting Achievement

During Task 09, recurring NETLOGON Event ID 5719 errors
were identified on a domain-joined Windows 11 workstation.

The investigation included:

1. Establishing a system diagnostic baseline.
2. Reviewing Windows System event logs.
3. Verifying domain membership.
4. Testing domain controller connectivity.
5. Verifying the NETLOGON service status.
6. Performing domain controller discovery.
7. Testing the Active Directory computer secure channel.
8. Repairing the broken secure channel.
9. Restarting the workstation.
10. Independently verifying secure channel functionality.

The secure channel test initially returned False,
indicating an unhealthy trust relationship.

Following targeted repair, the test returned True.
Successful operation was verified again after restarting
the workstation.

A NETLOGON Event ID 5719 was still observed during
startup, seven seconds after the recorded boot time.
The subsequent secure channel test was successful.

The underlying cause of the startup event was not
conclusively established. Continued monitoring was
recommended.

This exercise demonstrated practical troubleshooting
of an actual issue encountered in the lab environment.

---

## Technical Skills Demonstrated

- Windows endpoint troubleshooting
- Operating system recovery
- Startup diagnostics
- System file integrity verification
- File system diagnostics
- Windows event log analysis
- PowerShell administration
- Active Directory connectivity troubleshooting
- Computer secure channel repair
- Post-repair system validation
- Help desk ticket documentation
- User data protection considerations
- Technical decision-making and escalation

---

## Project Documentation

| Directory | Description |
|---|---|
| [Documentation](./Documentation/) | Practical task reports |
| [Commands](./Commands/) | Commands and parameter explanations |
| [Lessons Learned](./Lessons-Learned/) | Technical learning summaries |
| [Screenshots](./Screenshots/) | Supporting verification evidence |
| [Troubleshooting Tickets](./Troubleshooting-Tickets/) | Troubleshooting records |

---

## Troubleshooting Principles

- Establish a diagnostic baseline before making changes.
- Identify probable causes using available evidence.
- Prioritize non-destructive troubleshooting methods.
- Protect user data before disruptive recovery procedures.
- Select corrective actions appropriate to the symptoms.
- Verify functionality following corrective actions.
- Document findings, limitations, and recommendations.

Actual diagnostic results are distinguished from
simulated troubleshooting scenarios. Recovery options
reviewed for learning purposes are not represented as
completed destructive recovery procedures.

---

## Author

**Benvindo Kiazayamoko**

CompTIA Security+ Certified

Cybersecurity | IT Support | Windows Administration

GitHub: https://github.com/Ben03-Lab

---

## Disclaimer

This module is part of an independent, CompTIA A+
aligned practical training initiative conducted in
a personal homelab environment.

It is not an official CompTIA training course or a
claim of CompTIA A+ certification.