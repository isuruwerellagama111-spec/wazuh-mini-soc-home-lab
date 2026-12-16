# Final SOC Validation

## Manager health

The Ubuntu manager was checked with `systemctl status wazuh-manager`. The service reported `active (running)` and was enabled.

## Endpoint connectivity

The manager-side agent list showed:

| ID | Name | Status |
|---|---|---|
| 000 | wazuh-soc-server | Active / Local |
| 001 | AZUREMONARCH | Active |

## Manager alert pipeline

Recent entries in `/var/ossec/logs/alerts/alerts.json` included successful PAM session events and sudo activity for the manager (agent 000).

## Mac endpoint event forwarding

A manager-side search for agent 001 returned Rootcheck Rule 510 alerts for the hidden TCP 55555 finding. A separate search also returned FIM Rule 550 modification events from the Mac endpoint.

A targeted manager-side search for Rules 553 and 554 did not return matching records. Therefore, only modification forwarding is confirmed by the final manager-side evidence.

## Validation summary

- Manager service health: verified.
- Agent 001 connectivity: verified.
- Manager alert logging: verified.
- Mac Rootcheck alert forwarding: verified.
- Mac FIM modification forwarding: verified.
- Mac FIM addition/deletion forwarding: not confirmed in the final manager-side search.

## Analyst note

A successful validation confirms that telemetry is being collected and forwarded; it does not certify that the endpoint is free of compromise. Alerts require investigation and context.
