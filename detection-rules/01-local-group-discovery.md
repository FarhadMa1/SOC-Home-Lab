# Detection Scenario 01 – Local Group Discovery

## Summary
Detection of local group membership enumeration on a Windows endpoint.

## MITRE ATT&CK
- **Tactic**: Discovery
- **Technique**: T1069.001 – Permission Groups Discovery: Local Groups

## Simulation
On the Windows endpoint run:

```cmd
net localgroup administrators
net localgroup
```

## Expected Telemetry
- Sysmon Event ID 1 (Process Create) for `net.exe`
- Parent process analysis
- Command-line arguments containing group-related keywords

## Detection Logic (Wazuh example)
Rule matching process creation of `net.exe` with arguments related to local groups.

## Investigation Steps
1. Search for `net.exe` process creation in Wazuh Threat Hunting.
2. Examine parent process and user context.
3. Check for related activity (privilege escalation attempts, etc.).
4. Map findings to MITRE ATT&CK.

## Outcome
Alert generated and documented. Demonstrates basic discovery detection.
