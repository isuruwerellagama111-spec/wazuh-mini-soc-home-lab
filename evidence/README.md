# Screenshot Evidence Index

This folder contains the selected genuine screenshots captured during the Wazuh Mini SOC Home Lab. Each image is stored in the folder matching the evidence category.

## Published screenshots

| Screenshot | What it shows |
|---|---|
| [01-agent-overview.png](agent-overview/01-agent-overview.png) | Wazuh overview and endpoint context |
| [02-fim-modification-event.png](fim/02-fim-modification-event.png) | File Integrity Monitoring modification event |
| [03-rootcheck-alert-detail.png](rootcheck/03-rootcheck-alert-detail.png) | Rootcheck Rule 510 alert detail |
| [04-vulnerability-inventory.png](vulnerability-detection/04-vulnerability-inventory.png) | Endpoint vulnerability inventory |

## Additional assessment notes

The overview image shows the earlier baseline dashboard snapshot (56% SCA). The later SCA snapshot reached 64% (41 passed, 23 failed, 2 not applicable across 66 checks). A separate image of that later SCA state was not part of the selected four screenshots; see [the SCA assessment](../documentation/sca-assessment.md).

## Evidence integrity and privacy

- Images are genuine lab screenshots, not recreated dashboard graphics.
- Private network/device details and unrelated information should remain redacted.
- Screenshots support the specific observations visible in them; they do not prove more than that.
