# Environment Setup and Connectivity

## Environment

- Wazuh version: 4.14.11
- Manager: Ubuntu VM, hostname `wazuh-soc-server`
- Endpoint: MacBook Air, Apple M4
- macOS: Tahoe 26.5.2.25F84
- Agent name: `AZUREMONARCH`
- Agent ID: `001`
- Manager address: `192.168.64.2`
- Agent address observed: `192.168.64.1`
- Agent communication port: TCP 1514

## Validation performed

### Manager service

The manager was checked with:

```bash
sudo systemctl status wazuh-manager
```

Observed result: `Active: active (running)`.

### Agent connectivity

The manager's agent list was checked with:

```bash
sudo /var/ossec/bin/agent_control -lc
```

Observed agents:

- ID 000 — `wazuh-soc-server`, Active / Local.
- ID 001 — `AZUREMONARCH`, Active.

### Notes

The Linux `systemctl` and `agent_control` commands are run on the Ubuntu manager, not in macOS Terminal. The macOS agent uses its own `/Library/Ossec/bin/wazuh-control` utility.

Do not publish API credentials, passwords, private keys, or installation password archives as evidence.
