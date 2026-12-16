# Security Configuration Assessment (SCA)

## Policy and scope

The Wazuh dashboard displayed the policy:

`CIS_Apple_macOS_26.0_Tahoe_Benchmark_v1.0.0`

for macOS agent `AZUREMONARCH` (ID `001`).

## Score progression

| Metric | Initial snapshot | Later snapshot |
|---|---:|---:|
| Passed | 36 | 41 |
| Failed | 28 | 23 |
| Not applicable | 2 | 2 |
| Score | 56% | 64% |
| Total checks | 66 | 66 |

The later snapshot represented an improvement of eight percentage points and five additional passing checks.

## Configuration changes reviewed

The following settings were changed and/or verified during the assessment:

- Automatic application updates enabled.
- Firewall stealth mode enabled.
- Printer sharing disabled.
- Content Caching deactivated.
- Administrator authentication for system-wide preferences reviewed and adjusted.
- Search-query data-sharing preference reviewed and set to the benchmark's expected value.

FileVault was confirmed ON, but a separate benchmark restriction setting was not confirmed. This was not changed blindly.

## Applicability and limitations

Some remaining checks related to Intel-specific behaviour, login-window preferences, dictation, audit configuration, and other system controls. The benchmark file was not located in the manager's standard ruleset directory, and investigation of the policy source was not completed.

The SCA phase was closed at the later 64% snapshot. Remaining failures are recorded as unresolved; they are not all assumed to be false positives. A score of 64% is not a guarantee of security or compliance.

## Conclusion

The assessment demonstrated baseline review, safe configuration changes, verification, and documentation of unresolved findings. The goal was evidence-based assessment, not forcing every check to pass.
