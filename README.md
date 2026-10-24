# SOC Home Lab

**Hands-on blue-team portfolio project** demonstrating practical experience with SIEM deployment, endpoint telemetry, detection engineering, and incident investigation.

## Overview
Isolated home SOC lab built to practice the core workflows of a Security Operations Center analyst:
- Log collection and correlation
- Threat detection and hunting
- Investigation and reporting
- MITRE ATT&CK mapping

## Technology Stack
| Category              | Tools                              |
|-----------------------|------------------------------------|
| Virtualization        | VirtualBox / VMware                |
| SIEM / XDR            | Wazuh                              |
| Endpoint Telemetry    | Sysmon + Wazuh Agent               |
| Operating Systems     | Windows 11, Ubuntu, Kali Linux     |
| Framework             | MITRE ATT&CK                       |

## Project Status
- **Wazuh SIEM** successfully installed and running (Ubuntu server @ 192.168.45.128)
- Dashboard accessible
- Next: agent deployment, Sysmon configuration, and detection scenarios

## Repository Structure
```
SOC-Home-Lab/
├── architecture/          # Lab design and network overview
├── setup-guides/          # Step-by-step installation documentation
├── detection-rules/       # Detection scenarios with MITRE mapping
├── incident-reports/      # Investigation write-ups
├── configurations/        # Config files and rules
├── screenshots/           # Evidence (no sensitive data)
└── README.md
```

## Key Skills Demonstrated
- SIEM deployment and configuration (Wazuh)
- Endpoint monitoring and Sysmon telemetry
- Detection engineering and custom rule concepts
- Log analysis and threat hunting
- Structured incident reporting
- MITRE ATT&CK mapping
- Documentation and portfolio presentation

## Detection Scenarios Included
1. Local Group Discovery (T1069.001)
2. Suspicious PowerShell Execution (T1059.001)
3. SSH Brute Force (T1110)

## Disclaimer
All activity is performed in an isolated lab environment for educational and defensive security practice only.

---
*Built as a hands-on portfolio project for SOC / blue-team roles.*
