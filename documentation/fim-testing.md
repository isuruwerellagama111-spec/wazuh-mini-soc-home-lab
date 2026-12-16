# File Integrity Monitoring (FIM)

## Purpose

File Integrity Monitoring detects changes to monitored files and directories. Wazuh can report file additions, modifications, and deletions, including metadata and cryptographic hashes.

## Endpoint configuration

The macOS agent configuration included the following relevant `syscheck` settings:

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>300</frequency>
  <scan_on_start>yes</scan_on_start>
  <directories>/private/etc,/usr/bin,/usr/sbin</directories>
  <directories>/bin,/sbin</directories>
  <directories check_all="yes">/Users/isuruwerellagama/wazuh-fim-lab</directories>
  <synchronization>
    <enabled>yes</enabled>
    <interval>5m</interval>
    <max_eps>10</max_eps>
  </synchronization>
</syscheck>
```

The dedicated test directory was:

`/Users/isuruwerellagama/wazuh-fim-lab`

The configured scan frequency is 300 seconds (five minutes). macOS did not support the attempted real-time monitoring flag in this configuration, so it was removed. This project does not claim real-time FIM on this endpoint.

## Test cases

| Test | Wazuh rule | Meaning |
|---|---:|---|
| File modified | 550 | Integrity checksum changed |
| File added | 554 | New file detected |
| File deleted | 553 | Monitored file deleted |

The endpoint tests exercised all three actions, and the manager-side alert evidence captured during the earlier investigation includes Rule 550 (modified), Rule 554 (added), and Rule 553 (deleted) for agent `001`. A later search against the active alert log returned no recent Rule 553/554 records; the earlier captured alert evidence remains the basis for confirming those test events.

## Example modification evidence

A modification event showed a change in file size from 169 to 201 bytes and a changed SHA-256 hash. The event demonstrated that Wazuh detected a file-integrity change.

## Operational note

A FIM alert reports a change; it does not automatically mean the change is malicious. Analysts should identify the file, expected owner/process, time, and change context before classifying it.
