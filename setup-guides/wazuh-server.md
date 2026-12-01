# Wazuh Server Setup

## Status

**Completed** – Wazuh all-in-one installation finished successfully on the Ubuntu server.

## Installation Method

Official Wazuh all-in-one installer was used.

## Server Details

- **IP address**: 192.168.45.128
- **Dashboard URL**: https://192.168.45.128
- **Username**: admin
- **Password**: (generated during install – change immediately after first login)

## Verification

After installation, confirm all core services are active:

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
sudo systemctl status wazuh-filebeat   # if applicable
```

Expected output: `active (running)` for all services.

## Access Notes

- The dashboard uses a self-signed certificate. Accept the browser warning in a controlled lab environment after verifying the IP.
- **Important**: Change the default admin password before further use.
- Do not commit screenshots that contain passwords or other sensitive information.

## Next Steps

1. Log in to the dashboard and verify the UI loads.

   Screenshot: screenshots/01-wazuh-dashboard-login.png (to do)
   Screenshot: screenshots/02-wazuh-overview.png (to do)

2. Change the admin password.
3. Deploy the first Wazuh agent (Windows or Linux endpoint).
4. Confirm the agent appears as active in the dashboard.
