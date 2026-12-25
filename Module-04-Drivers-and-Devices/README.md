# Module 04 — Drivers and Devices

## Overview

This module is part of the APlus Master Practical Lab,
designed to develop hands-on Windows administration,
hardware troubleshooting, and professional IT support skills.

The module focuses on identifying, inspecting, managing,
troubleshooting, and recovering Windows hardware devices,
drivers, and associated services.

## Lab Environment

- Windows 11
- HOST01 — Physical Dell workstation
- ADMINPC01 — Windows 11 virtual workstation
- VMware Workstation
- BENLAB Enterprise Homelab
- Windows PowerShell 5.1
- Command Prompt

## Module Status

**Completed — December 25, 2026**

All nine practical tasks were completed.

## Practical Tasks

| Task | Description | Status |
|------|-------------|--------|
| 01 | Device Manager and Hardware Identification | Completed |
| 02 | Driver Properties and Hardware IDs | Completed |
| 03 | Manufacturer Driver and Firmware Verification | Completed |
| 04 | Driver Uninstallation and Reinstallation | Completed |
| 05 | Disable and Enable Hardware Devices | Completed |
| 06 | Windows Driver Store and Driver Backup | Completed |
| 07 | Device Error Identification and Resolution | Completed |
| 08 | Driver Inventory Using PowerShell and CMD | Completed |
| 09 | Driver and Device Troubleshooting Support Ticket | Completed |

## Technical Skills Demonstrated

- Hardware and device identification
- Driver version and provider inspection
- Hardware ID interpretation
- Driver compatibility assessment
- Manufacturer driver and firmware verification
- Digital signature and SHA-256 integrity verification concepts
- Driver uninstallation and reinstallation
- Hardware device enablement and disablement
- Device Manager error code interpretation
- Windows Driver Store inspection
- Driver package backup using PnPUtil
- PowerShell-based device and driver inventory
- CIM queries and object filtering
- CSV report generation and validation
- Windows service troubleshooting
- Root cause analysis
- Technical and functional verification
- Professional support-ticket documentation

## Tools and Commands

| Tool | Purpose |
|------|---------|
| Device Manager | Hardware and driver management |
| Dell Support | Manufacturer driver and firmware assessment |
| Get-PnpDevice | Plug and Play device inspection |
| Get-CimInstance | System and driver information retrieval |
| PnPUtil | Driver package management |
| driverquery | Driver inventory |
| Get-NetAdapter | Network adapter inspection |
| Get-Service | Windows service diagnostics |
| Start-Service | Service recovery |
| Export-Csv | Structured diagnostic report generation |
| Import-Csv | Report inspection and validation |
| Get-FileHash | Download integrity verification reference |
| mmsys.cpl | Audio configuration and functional testing |

## Selected Practical Outcomes

### Device Error Troubleshooting

A controlled hardware device fault was introduced,
identified as Device Manager Code 22, and resolved
through device enablement.

### Driver Package Management

The Windows Driver Store was inspected, and third-party
driver packages were exported using PnPUtil.
The exported backup files were subsequently inspected
and their presence verified.

### Network Adapter Recovery

A network adapter was deliberately disabled and restored.
Adapter status, link speed, IP configuration and network
connectivity were verified after recovery.

### PowerShell Driver Inventory

A structured driver inventory containing 192 records
was successfully exported to CSV.

A directory path error was diagnosed and resolved by
identifying the workstation's redirected Desktop folder.

The exported report was imported and validated by
comparing the original and imported record counts
and inspecting a selected network driver record.

### Audio Service Troubleshooting

A simulated audio failure was investigated while the
audio device continued to report a normal status.

The stopped Windows Audio service was identified as
the root cause and successfully restored without
reinstalling the driver or restarting the workstation.

Functional audio playback was confirmed.

## Repository Organization

| Folder | Contents |
|--------|----------|
| [Commands](./Commands/) | CMD and PowerShell command references |
| [Documentation](./Documentation/) | Detailed practical task documentation |
| [Lessons-Learned](./Lessons-Learned/) | Technical learning recaps |
| [Screenshots](./Screenshots/) | Task-specific visual evidence |
| [Troubleshootings-Tickets](./Troubleshootings-Tickets/) | Professional incident documentation |

Screenshots are organized separately by task to maintain
clean documentation and traceability of practical results.

## Professional Troubleshooting Methodology

1. Identify the reported problem.
2. Establish a system baseline.
3. Determine the probable cause.
4. Perform targeted diagnostic testing.
5. Implement the least disruptive appropriate solution.
6. Verify technical recovery and actual functionality.
7. Document findings, actions, and resolution.

## Career Relevance

This module demonstrates practical competencies applicable to:

- IT Support Technician
- Help Desk Technician
- Desktop Support Technician
- IT Field Technician
- Junior Windows System Administrator

## Conclusion

Module 04 reinforces the importance of evidence-based
troubleshooting rather than unnecessary driver replacement,
system configuration changes, or computer restarts.

All controlled troubleshooting scenarios were conducted
within an authorized homelab environment.

## Author

Benvindo Kiazayamoko

Cybersecurity | IT Support | Windows Administration

## Project Navigation

[Return to APlus Master Practical Lab](../README.md)