# SOC Home Lab

A small isolated lab I use to practice SOC work with Wazuh.

## Done

- Wazuh all-in-one (manager, indexer, and dashboard) is installed on an Ubuntu VM at 192.168.45.128
- The dashboard works at https://192.168.45.128
- Architecture notes are in `architecture/`
- Setup guides for the Wazuh server and for installing agents are in `setup-guides/`
- I have written three detection scenario drafts in `detection-rules/`:
  - Local group discovery (T1069.001)
  - Suspicious PowerShell (T1059.001)
  - SSH brute force (T1110)

  These are notes only. I have not run them in the lab yet.

## Planned / in progress

- Install the Wazuh agent on a Windows machine
- Install and configure Sysmon
- Run the attack simulations, starting with local group discovery (T1069.001)
- Add screenshots
- Write an L1 incident report
- Practice threat hunting in the Wazuh dashboard
- Add config files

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
├── attack-simulations/    # Not started yet
├── incident-reports/      # Not started yet
├── configurations/        # Not started yet
├── screenshots/           # Not started yet
└── README.md
```

## Disclaimer

All work is done in an isolated lab, for learning only.
