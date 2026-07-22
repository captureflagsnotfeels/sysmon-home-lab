# Sysmon Home Lab

A lightweight Sysmon configuration for a Windows homelab. It provides MITRE ATT&CK-aligned telemetry for suspicious process execution, LOLBAS and native utility abuse, high-risk network and DNS activity, persistence, credential access, process injection, file activity, and defense evasion.

## Configuration

- **File:** `Sysmon-Q4-2026.xml`
- **Sysmon schema:** 4.91
- **SHA-256:** `d45d2f8cea0fd1784dac61fd0f1f7e9101a480e6f710b3b05793afe37aaba260`
- **Intended use:** Windows homelab detection engineering, threat hunting, and XDR/SIEM telemetry enrichment

## Telemetry coverage

The configuration includes targeted collection for:

- Process creation and suspicious parent-child execution
- LOLBAS and native Windows utility abuse
- Network connections from high-risk processes
- DNS queries from high-risk processes
- Process access, injection, and tampering
- Driver and image loads
- Registry persistence and defense evasion
- WMI and CIM activity
- File creation, deletion, and timestamp changes
- Alternate data streams and named pipes
- Raw disk access
- Clipboard activity from high-risk processes

DNS and network telemetry are selective. They are limited to processes identified as higher risk in the configuration and do not record every endpoint connection or DNS query.

## Requirements

- Windows 10, Windows 11, or Windows Server
- Sysmon installed with administrative privileges
- A compatible Sysmon version that supports schema 4.91

Download Sysmon from the official [Microsoft Sysinternals](https://learn.microsoft.com/sysinternals/downloads/sysmon) page.

## Install

Open an elevated PowerShell or Command Prompt in the repository directory:

```powershell
.Sysmon64.exe -accepteula -i .Sysmon-Q4-2026.xml
```

## Update an existing installation

```powershell
.Sysmon64.exe -c .Sysmon-Q4-2026.xml
```

## Verify the active configuration

```powershell
.Sysmon64.exe -c
```

Sysmon events are written to:

```text
Applications and Services Logs
└── Microsoft
    └── Windows
        └── Sysmon
            └── Operational
```

## Uninstall

```powershell
.Sysmon64.exe -u
```

## Important

Test the configuration in your lab before using it elsewhere. Tune included processes, paths, and exclusions for your environment. Sysmon produces telemetry, not security alerts by itself. Detection logic should be created in your SIEM, XDR, or other analytics platform.
