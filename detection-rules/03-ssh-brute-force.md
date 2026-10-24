# Detection Scenario 03 – SSH Brute Force

## Summary
Detection of multiple failed SSH login attempts against a Linux endpoint.

## MITRE ATT&CK
- **Tactic**: Credential Access
- **Technique**: T1110 – Brute Force

## Simulation
From Kali Linux:

```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://192.168.45.x
# or
for i in {1..20}; do sshpass -p wrongpass ssh root@192.168.45.x; done
```

## Expected Telemetry
- Multiple failed authentication events in auth.log / secure
- Wazuh default rules for SSH brute force (or custom threshold rule)
- Source IP of the attacker VM

## Detection Logic
Threshold-based rule: more than X failed SSH logins from the same source within Y minutes.

## Investigation Steps
1. Identify source IP and number of attempts.
2. Confirm the target account and service.
3. Check if any successful logins occurred after the failures.
4. Recommend blocking or rate-limiting (in a real environment).

## Outcome
Clear alert with source attribution. Good example of log correlation and threshold detection.
