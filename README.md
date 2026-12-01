# SOC Home Lab

A small isolated lab I use to practice SOC work with Wazuh.

## Done

- Wazuh all-in-one (manager, indexer, and dashboard) is installed on an Ubuntu VM at 192.168.45.128
- The dashboard works at https://192.168.45.128
- Architecture notes are in [architecture/](architecture/)
- Setup guides are in [setup-guides/](setup-guides/):
  - [Wazuh server](setup-guides/wazuh-server.md)
  - [Agent installation (Windows and Linux)](setup-guides/wazuh-agent-installation.md)
  - [Windows agent, step by step](setup-guides/windows-agent.md)
  - [Sysmon](setup-guides/sysmon.md)
- I have written three detection scenario drafts in [detection-rules/](detection-rules/):
  - [Local group discovery (T1069.001)](detection-rules/01-local-group-discovery.md)
  - [Suspicious PowerShell (T1059.001)](detection-rules/02-suspicious-powershell.md)
  - [SSH brute force (T1110)](detection-rules/03-ssh-brute-force.md)

  These are notes only. I have not run them in the lab yet.
- I also wrote a [T1069.001 simulation guide](attack-simulations/T1069.001-local-group-discovery.md), an [L1 report template](incident-reports/TEMPLATE-L1-report.md), a [Sysmon config snippet](configurations/ossec-agent-sysmon-snippet.xml), and a [screenshot checklist](screenshots/README.md). I have not run the simulation, filled in a report, or added screenshots yet.

## Planned / in progress

- Install the Wazuh agent on a Windows machine
- Install and configure Sysmon
- Run the attack simulations, starting with local group discovery (T1069.001)
- Add screenshots
- Write an L1 incident report
- Practice threat hunting in the Wazuh dashboard
- Add more config files

## Lab layout

The lab runs in virtual machines on an isolated network (example subnet 192.168.45.0/24).

- Ubuntu server: Wazuh SIEM (done)
- Windows 11: endpoint with Sysmon and a Wazuh agent (planned)
- Ubuntu endpoint: extra Linux log source (planned)
- Kali Linux: used to run simulations (planned)

## Repo structure

```
SOC-Home-Lab/
├── architecture/          # Lab design and network overview
├── setup-guides/          # Installation notes
├── detection-rules/       # Detection scenario drafts
├── attack-simulations/    # Simulation guides (not run yet)
├── incident-reports/      # L1 report template
├── configurations/        # Config snippets
├── screenshots/           # Checklist only for now
└── README.md
```

## Disclaimer

All work is done in an isolated lab, for learning only.
