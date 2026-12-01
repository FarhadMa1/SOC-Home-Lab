# Windows Wazuh Agent

Status: planned. I have not installed the agent in the lab yet.

This is the step-by-step guide for Windows 10 or Windows 11. For Linux, and for a shorter overview, see [wazuh-agent-installation.md](wazuh-agent-installation.md).

Manager IP in this lab: `192.168.45.128`.

## 1. Check that Windows can reach the server

Open PowerShell as Administrator on the Windows machine. Replace the IP if yours is different:

```powershell
Test-NetConnection 192.168.45.128 -Port 1514
Test-NetConnection 192.168.45.128 -Port 1515
```

Both must show `TcpTestSucceeded : True`.

Port 1514 is used for agent traffic. Port 1515 is used to register the agent.

If a test fails, fix the network between the VMs before you continue.

## 2. Deploy the agent from the dashboard

1. Log in to the Wazuh dashboard.
2. Go to **Agents** > **Deploy new agent**.
3. Choose Windows (MSI).
4. Set the server address to the Ubuntu IP, for example `192.168.45.128`.
5. Give the agent a name, for example `win10-lab`.
6. Copy the command the dashboard gives you.

## 3. Install the agent

Run the command from the dashboard in the same Administrator PowerShell window. It will look like this. Replace `<MANAGER_IP>` with your Ubuntu IP:

```cmd
msiexec.exe /i wazuh-agent.msi /q WAZUH_MANAGER="<MANAGER_IP>" WAZUH_REGISTRATION_SERVER="<MANAGER_IP>" WAZUH_AGENT_NAME="win10-lab"
```

Use the MSI and version from the dashboard. Do not guess the version number.

## 4. Start the service

```cmd
NET START WazuhSvc
```

## 5. Check that the agent is Active

Wait a minute or two. In the dashboard, open **Agents**. The new agent should show as **Active**.

You can also check on the Ubuntu server:

```bash
sudo /var/ossec/bin/agent_control -l
```

Screenshot: screenshots/03-agent-active.png (to do)

If the agent stays disconnected, go back to the port tests in step 1.

## Next

Install Sysmon. See [sysmon.md](sysmon.md).
