# Findings, Validation and Limitations

## Validation summary

| Area | Result | Evidence / qualification |
|---|---|---|
| Manager service | Verified running | `systemctl status wazuh-manager` reported active (running). |
| Agent connectivity | Verified | Manager agent list showed endpoint ID 001 as Active. |
| Manager alert logging | Verified | Recent alert JSON contained manager PAM and sudo events. |
| Endpoint alert forwarding | Verified | Manager alert JSON contained events from AZUREMONARCH (001). |
| FIM modification | Verified | Rule 550 modification events observed. |
| FIM addition/deletion | Verified in captured investigation output | Rules 554 and 553 were recorded for the dedicated test file. |
| Rootcheck | Investigated | 129 outstanding findings at the time of API review; TCP 55555 likely platform-specific false positive, UDP findings unresolved. |
| Vulnerability Detection | Reviewed | Snapshot inventory reviewed; update follow-up remains. |
| SCA | Closed at 64% snapshot | 41 passed, 23 failed, 2 not applicable out of 66. |

## Analyst interpretation

The lab demonstrates a basic SOC workflow: establish telemetry, review alerts, validate the endpoint and manager, investigate anomalies, distinguish evidence from assumptions, and document remaining uncertainty.

An alert severity is a prioritisation signal, not a conclusion. MITRE ATT&CK mappings and compliance tags are contextual metadata and do not prove malicious activity.

## Remaining follow-up

1. Apply the pending macOS update when ready.
2. Refresh Vulnerability Detection inventory after updating.
3. Revisit unresolved Rootcheck UDP findings if further investigation is required.
4. Review remaining SCA failures against platform applicability and organisational policy.
5. Keep screenshots free of credentials, tokens, private IPs, serial numbers, and unrelated personal information.
