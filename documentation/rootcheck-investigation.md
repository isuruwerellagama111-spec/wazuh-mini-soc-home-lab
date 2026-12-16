# Rootcheck Investigation

## Purpose

Rootcheck performs host-based checks for indicators and anomalies that may be associated with rootkits or suspicious system behaviour. Findings require validation and context.

## Observed results

The Wazuh API query for agent `001` returned:

- 129 total affected items at the time of retrieval.
- 0 failed API items.
- All returned items had status `outstanding`.

The latest-scan endpoint was also queried more than once. It reported completed scans with durations of approximately 40–43 seconds.

## TCP port 55555 finding

A repeated Rule 510, level 7 alert reported:

`Port '55555'(tcp) hidden. Kernel-level rootkit or trojaned version of netstat.`

Investigation included local `lsof` and `netstat` checks, and a bind test. The port was not listed by those socket tools, while the bind test reported that the address was already in use.

This behaviour is consistent with a known macOS-specific Rootcheck false-positive pattern reported for Wazuh. The endpoint is Apple Silicon running macOS Tahoe and Wazuh 4.14.11; the exact hardware/OS combination was not independently proven by that report. Therefore the finding is described as **likely platform-specific false positive**, not conclusively resolved.

## UDP findings

Rootcheck also reported a number of UDP hidden-port findings. Local socket inventory and targeted captures did not identify the reported ports at the times checked. This was insufficient to conclusively explain the alerts.

The UDP findings remain unresolved and should be retained as investigation limitations.

## Interpretation

- `outstanding` means the finding remains in Rootcheck results; it does not prove malware.
- Rule 510 is an investigation signal, not a verdict.
- MITRE or compliance metadata attached to an alert does not establish malicious intent.
- No claim is made that the endpoint is completely clean.

## Conclusion

Rootcheck was active, scans completed, and findings were successfully forwarded to the manager. The TCP 55555 alert is likely a macOS-specific false positive; UDP findings remain unexplained.
