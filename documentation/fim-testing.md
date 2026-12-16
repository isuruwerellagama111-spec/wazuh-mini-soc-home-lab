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
  <directories check_all="yes">/Users/REPLACE_WITH_LOCAL_USERNAME/wazuh-fim-lab</directories>
  <synchronization>
    <enabled>yes</enabled>
    <interval>5m</interval>
    <max_eps>10</max_eps>
  </synchronization>
</syscheck>
```

The dedicated test directory was `~/wazuh-fim-lab`. The configured scan frequency is 300 seconds (five minutes). macOS did not support the attempted real-time monitoring flag in this configuration, so it was removed. This project does not claim real-time FIM on this endpoint.

## Test cases and captured manager alerts

| Test | Wazuh rule | Meaning | Manager-side evidence |
|---|---:|---|---|
| File modified | 550 | Integrity checksum changed | Confirmed |
| File added | 554 | New file detected | Confirmed |
| File deleted | 553 | Monitored file deleted | Confirmed |

The captured alert records identify agent `001` (`AZUREMONARCH`) and the dedicated FIM test directory. The modification test showed the file size changing from 169 to 201 bytes and a changed SHA-256 digest. The add/delete tests were performed against a test file and generated the expected Rule 554 and Rule 553 events.

A later search of the then-current alert log returned no recent Rule 553/554 records. This does not invalidate the earlier captured event records; it means the later tail/search did not find those older events in its current output.

## Operational note

A FIM alert reports a change; it does not automatically mean the change is malicious. Analysts should identify the file, expected owner/process, time, and change context before classifying it.
