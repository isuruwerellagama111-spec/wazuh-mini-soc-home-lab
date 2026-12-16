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

Earlier captured manager alert records included Rule 554 (file added) and Rule 553 (file deleted) for the endpoint's dedicated FIM test file. A later search of the current alert-log tail did not return recent matching records; the earlier captured records remain evidence of those test events.

## Validation summary

- Manager service health: verified.
- Agent 001 connectivity: verified.
- Manager alert logging: verified.
- Mac Rootcheck alert forwarding: verified.
- Mac FIM modification forwarding: verified.
- Mac FIM addition/deletion forwarding: confirmed in earlier captured manager alert records; not present in the later alert-log tail search.

## Analyst note

A successful validation confirms that telemetry is being collected and forwarded; it does not certify that the endpoint is free of compromise. Alerts require investigation and context.
