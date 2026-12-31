# Module 05 — Printers and Peripherals

## Overview

This module demonstrates practical Windows printer administration, peripheral device management, network connectivity diagnostics, PowerShell automation, and professional IT Support troubleshooting.

All exercises were performed in a physical Windows 11 homelab environment using HOST01, HOST02, a Canon TR8620a network printer, and USB peripheral devices.

## Practical tasks

| Task | Description | Status |
|---|---|---|
| 01 | Printer Discovery and Installation | Completed |
| 02 | Print Test Page and Status Verification | Completed |
| 03 | Default Printer and Printing Preferences | Completed |
| 04 | Print Queue Management | Completed |
| 05 | Print Spooler Troubleshooting | Completed |
| 06 | Printer Drivers and Ports | Completed |
| 07 | Network Printers and Printer Sharing | Completed |
| 08 | Peripheral Device Troubleshooting | Completed |
| 09 | Printer and Peripheral Support Ticket | Completed |

## Technical skills demonstrated

- Windows printer discovery, installation, and configuration
- Print queue and Print Spooler administration
- Printer driver and port identification
- WSD and Standard TCP/IP printer configuration
- Physical and virtual network adapter identification
- RAW, LPR, IPP, and SMB connectivity testing
- Network printer sharing and client installation
- Windows Credential Manager and SMB authentication troubleshooting
- USB peripheral identification and recovery
- PowerShell filtering, variables, pipelines, and object comparison
- Professional IT Support incident documentation

## Tools and technologies

- Windows 11
- Windows PowerShell 5.1
- Windows Terminal
- Device Manager
- Print Server Properties
- Windows Credential Manager
- Canon TR8620a network printer
- VMware virtual network adapters
- USB Human Interface Devices

## PowerShell commands practiced

- Get-Printer
- Get-PrinterDriver
- Get-PrinterPort
- Get-PrintJob
- Get-Service
- Restart-Service
- Get-NetAdapter
- Get-NetIPConfiguration
- Get-NetNeighbor
- Test-NetConnection
- Get-SmbConnection
- Add-Printer
- Get-PnpDevice
- Compare-Object
- Group-Object
- Where-Object
- ForEach-Object

## Troubleshooting highlights

### Shared printer authentication

Investigated Windows authentication error 0x8007052E using network connectivity tests, SMB connection inspection, user session verification, and Credential Manager.

Successfully installed the shared printer after configuring the appropriate Windows network credential without weakening security protections.

Physical printing was deferred due to low ink. The remaining shared queue Offline status was documented for follow-up.

### USB peripheral recovery

Used PowerShell Compare-Object to identify a newly connected USB mouse by its unique Instance ID.

Simulated a physical disconnection, observed the device status change from OK to Unknown, and successfully restored functionality by reconnecting the device.

### Print Spooler administration

Practiced print queue inspection, controlled spooler recovery, and verification of Windows printing services.

## Documentation

- Practical task documentation
- Commands learned
- Troubleshooting reports
- Lessons learned
- Verification screenshots
- Professional IT Support incident tickets

## Outcome

Completed all nine practical learning tasks, demonstrating systematic troubleshooting, evidence-based verification, security-aware problem resolution, and professional technical documentation.

## Project

A+ Master Practical Lab

**Author:** Benvindo Kiazayamoko