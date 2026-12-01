# Sysmon

Status: planned. I have not installed Sysmon in the lab yet.

Sysmon is a Windows tool from Microsoft Sysinternals. It logs process starts, network connections, and other useful events. The Wazuh agent can send those events to the dashboard.

Do this after the Windows agent is installed and Active. See [windows-agent.md](windows-agent.md).

## 1. Download Sysmon

Download Sysmon from Microsoft:

https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

Unzip the file on the Windows machine. You will use `Sysmon64.exe`.

## 2. Get a config file

Use a public Sysmon config, not a blank one. Either of these is fine:

- SwiftOnSecurity sysmon-config: https://github.com/SwiftOnSecurity/sysmon-config
- sysmon-modular (olafhartong): https://github.com/olafhartong/sysmon-modular

For a first install, the SwiftOnSecurity file is simple. Download `sysmonconfig-export.xml` from that repo and put it in the same folder as `Sysmon64.exe`. You can rename it to `config.xml` if you want.

## 3. Install Sysmon

Open PowerShell or Command Prompt as Administrator. Go to the folder with Sysmon and the config, then run:

```cmd
sysmon64 -accepteula -i config.xml
```

If you kept the original name, use `sysmonconfig-export.xml` instead of `config.xml`.

To check that Sysmon is running:

```cmd
sysmon64 -s
```

You can also open Event Viewer and look at **Applications and Services Logs** > **Microsoft** > **Windows** > **Sysmon** > **Operational**.

## 4. Send Sysmon logs to Wazuh

Edit the agent config file:

`C:\Program Files (x86)\ossec-agent\ossec.conf`

Add this block with the other `<localfile>` entries. A copy is also in [configurations/ossec-agent-sysmon-snippet.xml](../configurations/ossec-agent-sysmon-snippet.xml):

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Save the file.

## 5. Restart the agent

```cmd
NET STOP WazuhSvc
NET START WazuhSvc
```

## 6. Check the dashboard

In Wazuh, open the Windows agent and look for Sysmon events. You can search for `Sysmon` or Event ID `1`.

Screenshot: screenshots/04-sysmon-events.png (to do)

If nothing shows up, check that Sysmon is running, that the `<localfile>` block is in `ossec.conf`, and that the agent is still Active.

## Next

Run the first simulation: [T1069.001 local group discovery](../attack-simulations/T1069.001-local-group-discovery.md).
