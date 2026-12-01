# Wazuh Agent Installation

## Overview

This guide covers deployment of the Wazuh agent on endpoints so they forward logs and telemetry to the Wazuh manager.

**Manager IP**: 192.168.45.128  
**Manager port**: 1514/UDP (and 1515/TCP for enrollment)

## Prerequisites

- Wazuh manager is running and reachable from the endpoint.
- Firewall on the manager allows inbound 1514/UDP and 1515/TCP from the lab network.
- You have the agent package or can download it from the manager/dashboard.

---

## Windows Agent

The full Windows walkthrough is in [windows-agent.md](windows-agent.md). That guide covers the port check, the dashboard deploy steps, the install command, and how to confirm the agent is Active.

Short version:

1. From the Wazuh dashboard go to **Agents** → **Deploy new agent**.
2. Select **Windows** (MSI) and copy the install command.
3. Run it in PowerShell as Administrator, then start the service:

```cmd
NET START WazuhSvc
```

4. Confirm the agent is **Active** in the dashboard.

Screenshot: screenshots/03-agent-active.png (to do)

---

## Linux Agent (Ubuntu)

### 1. Install via package

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --dearmor | sudo tee /usr/share/keyrings/wazuh.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update
sudo apt install wazuh-agent
```

### 2. Configure manager address

Edit `/var/ossec/etc/ossec.conf` and set:

```xml
<address>192.168.45.128</address>
```

Or use the environment variable method during install:

```bash
sudo WAZUH_MANAGER="192.168.45.128" apt install wazuh-agent
```

### 3. Start and enable

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

### 4. Verify

```bash
sudo systemctl status wazuh-agent
```

On the manager:

```bash
sudo /var/ossec/bin/agent_control -l
```

---

## Post-Installation Checklist

- [ ] Agent shows as **Active** in the Wazuh dashboard
- [ ] Basic logs are arriving (System, Security, or Sysmon if configured)
- [ ] Agent name is descriptive (e.g. `WIN-ENDPOINT-01`, `UBUNTU-WEB`)
- [ ] Snapshots taken of the endpoint before further changes

## Troubleshooting

| Issue                    | Check                                      |
|--------------------------|--------------------------------------------|
| Agent never connects     | Network reachability, firewall, manager IP |
| Authentication failed    | Registration port 1515, keys               |
| No logs in dashboard     | Agent service running, log sources enabled |

## Next Steps

1. Install and configure Sysmon on the Windows endpoint.
2. Confirm Sysmon events are ingested.
3. Run the first detection scenario.

---
*Documented as part of the SOC Home Lab portfolio project.*
