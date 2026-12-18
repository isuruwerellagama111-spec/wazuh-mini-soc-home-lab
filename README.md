# Wazuh Mini SOC Home Lab

A hands-on Security Operations Centre (SOC) home lab built with **Wazuh 4.14.11**, an Ubuntu-based Wazuh manager, and a macOS Tahoe endpoint.

The project demonstrates endpoint onboarding, agent-to-manager communication, File Integrity Monitoring (FIM), Rootcheck investigation, vulnerability inventory review, and Security Configuration Assessment (SCA).

> **Project status:** Core lab implementation, investigation, validation, documentation, and the selected screenshot evidence are complete for this iteration. Remaining technical follow-ups are documented honestly below.

## Lab architecture

| Component | Details |
|---|---|
| SIEM / manager | Wazuh 4.14.11 on Ubuntu |
| Endpoint | MacBook Air, Apple M4 |
| Endpoint OS | macOS Tahoe 26.5.2.25F84 |
| Wazuh agent | `AZUREMONARCH`, ID `001` |
| Manager network address | Private lab address (redacted) |
| Agent network address | Private lab address (redacted) |
| Agent communication | TCP 1514 |
| Wazuh API | TCP 55000 (local manager API) |

```mermaid
flowchart LR
    A[macOS Tahoe endpoint<br/>Wazuh agent 001] -->|Agent channel<br/>TCP 1514| B[Ubuntu VM<br/>Wazuh manager]
    B --> C[Wazuh alert analysis]
    B --> D[Wazuh API]
    C --> E[Wazuh dashboard]
    D --> E
```

Specific internal IP addresses are intentionally omitted from this public documentation.

## Project objectives

- Deploy a Wazuh manager and connect a macOS endpoint.
- Verify agent connectivity and manager health.
- Configure and test File Integrity Monitoring.
- Investigate Rootcheck findings without assuming every alert indicates compromise.
- Review endpoint vulnerability inventory.
- Assess macOS security configuration using the CIS macOS Tahoe benchmark shown in the Wazuh dashboard.
- Validate that endpoint events reach the manager and are written to the alert log.
- Document findings, limitations, and evidence.

## Implemented work and validation

### 1. Deployment and connectivity

The Wazuh manager service was verified as `active (running)`. The manager's agent listing showed:

- Agent `000`: `wazuh-soc-server`, Active / Local.
- Agent `001`: `AZUREMONARCH`, Active.

### 2. File Integrity Monitoring

FIM was configured on the Mac endpoint for selected system directories and a dedicated test directory: `~/wazuh-fim-lab`.

The test directory was used to exercise file creation, modification, and deletion. Captured manager-side alert records confirmed all three endpoint FIM event types from agent `001`: Rule 550 (modified), Rule 554 (added), and Rule 553 (deleted). A later search of the current alert-log tail did not return recent Rule 553/554 records, but earlier captured records provide evidence of those test events.

### 3. Rootcheck investigation

The Wazuh API returned **129 outstanding Rootcheck findings** for the endpoint at the time of investigation. Findings included a repeated hidden TCP port 55555 alert and multiple UDP port findings.

The TCP 55555 result was investigated against local macOS socket information and platform behaviour. It appears consistent with a known macOS-specific Rootcheck false-positive pattern, but this is not proof that the endpoint is free of compromise. The UDP findings were not conclusively explained and remain documented as unresolved anomalies.

### 4. Vulnerability Detection

The dashboard inventory review showed approximately **780 vulnerability records** for the endpoint at the time of review, with a historical severity snapshot of 77 Critical, 262 High, 410 Medium, and 31 Low. These are inventory records, not proof of exploitation or necessarily 780 unique CVEs.

The macOS update was identified as pending. Screen Sharing was checked and found disabled. Disabling a service can reduce exposure but does not remediate an underlying vulnerability.

### 5. Security Configuration Assessment

The CIS Apple macOS 26.0 Tahoe benchmark dashboard showed an improvement from:

| Measurement | Initial | Later snapshot |
|---|---:|---:|
| Passed | 36 | 41 |
| Failed | 28 | 23 |
| Not applicable | 2 | 2 |
| Score | 56% | 64% |

The later snapshot contained 66 checks. Some configuration changes were applied and verified locally, including automatic application updates, firewall stealth mode, printer sharing, Content Caching, and the administrator authentication setting.

Remaining failed checks were not all remediated. Some may reflect hardware/platform applicability or benchmark limitations. The SCA investigation was closed with unresolved items documented rather than forcing a 100% score.

## Screenshot evidence

The repository contains four genuine, sanitized screenshots from the lab:

1. [Agent overview](evidence/agent-overview/01-agent-overview.png)
2. [FIM modification event](evidence/fim/02-fim-modification-event.png)
3. [Rootcheck alert detail](evidence/rootcheck/03-rootcheck-alert-detail.png)
4. [Vulnerability inventory](evidence/vulnerability-detection/04-vulnerability-inventory.png)

See the [evidence index](evidence/README.md) for descriptions and the [SCA assessment](documentation/sca-assessment.md) for the later 64% result. A separate screenshot of that later SCA snapshot was not included in this four-image set.

## Documentation

- [Environment setup](documentation/environment-setup.md)
- [FIM testing](documentation/fim-testing.md)
- [Rootcheck investigation](documentation/rootcheck-investigation.md)
- [Vulnerability analysis](documentation/vulnerability-analysis.md)
- [SCA assessment](documentation/sca-assessment.md)
- [Consolidated findings and limitations](documentation/findings-and-limitations.md)
- [SOC investigation methodology](documentation/project-methodology.md)
- [Final SOC validation](documentation/soc-validation.md)
- [Project conclusion](documentation/project-conclusion.md)
- [Sanitised FIM configuration example](configuration/fim-config.example.xml)
- [Evidence index](evidence/README.md)

## Important findings and limitations

- Rootcheck alerts are indicators for investigation, not proof of a rootkit.
- TCP 55555 is considered a likely macOS-specific false positive based on the investigation and known Wazuh behaviour; the UDP findings remain unresolved.
- Vulnerability Detection matches do not establish exploitation or compromise.
- The vulnerability inventory and severity counts are point-in-time dashboard observations and may change after OS updates and feed refreshes.
- The SCA score is a snapshot, not a guarantee of security.
- Addition/deletion FIM events were exercised locally, but their presence in the manager's current alert-log search was not confirmed.
- No credentials, API tokens, private keys, passwords, or private network addresses belong in this repository.

## Skills demonstrated

- SIEM deployment and endpoint onboarding
- Linux service and log inspection
- macOS endpoint configuration
- File Integrity Monitoring
- Alert triage and Rootcheck investigation
- Vulnerability inventory interpretation
- Security baseline assessment
- MITRE ATT&CK metadata interpretation
- Technical documentation and evidence handling

## Disclaimer

This is an educational home lab conducted on systems under the operator's control. Findings are presented as observed during the investigation and should not be interpreted as a professional security certification or a guarantee that the endpoint is secure.
