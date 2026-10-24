# Lab Architecture

## Overview

Isolated home SOC lab designed for blue-team practice. All attack traffic stays inside the virtual network.

## Network Design

- **Hypervisor**: VirtualBox / VMware
- **Network type**: Host-only or Internal network (no direct internet for attack VMs)
- **Subnet example**: 192.168.45.0/24

| VM                  | Role                  | Example IP       | Resources     |
|---------------------|-----------------------|------------------|---------------|
| Ubuntu Server       | Wazuh SIEM (Manager + Indexer + Dashboard) | 192.168.45.128   | 2–4 CPU / 4–8 GB |
| Windows 11          | Endpoint (victim) + Sysmon | 192.168.45.x     | 2 CPU / 4 GB  |
| Ubuntu Endpoint     | Linux endpoint        | 192.168.45.x     | 1–2 CPU / 2 GB |
| Kali Linux          | Attacker              | 192.168.45.x     | 2 CPU / 2–4 GB |

## Data Flow

```
Kali Linux  ──attacks──>  Windows 11 + Sysmon
            \──────────>  Ubuntu Endpoint
Windows 11  ──agent──>  Wazuh SIEM
Ubuntu      ──agent──>  Wazuh SIEM
```

## Key Components

- **Wazuh**: Log collection, correlation, alerting, threat hunting, dashboards
- **Sysmon**: High-fidelity Windows process, network and file telemetry
- **Wazuh Agent**: Installed on endpoints for log forwarding
- **MITRE ATT&CK**: Used for mapping detections and reports

## Isolation & Safety

- No production data
- Attack traffic does not leave the lab network
- Snapshots taken before major changes
- Educational / defensive purpose only
