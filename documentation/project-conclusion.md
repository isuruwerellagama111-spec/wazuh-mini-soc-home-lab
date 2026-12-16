# Project Conclusion

This home lab delivered a working Wazuh manager and macOS endpoint integration and provided practical experience with endpoint monitoring and security assessment.

## Outcomes

1. Deployed Wazuh 4.14.11 on an Ubuntu manager and enrolled a macOS endpoint.
2. Verified manager health and active agent connectivity.
3. Configured scheduled File Integrity Monitoring and exercised file changes.
4. Investigated Rootcheck findings, distinguishing a likely macOS-specific TCP 55555 false positive from UDP findings that remained unresolved.
5. Reviewed vulnerability inventory and identified operating-system update follow-up.
6. Improved the displayed SCA score from 56% to 64% while documenting remaining failures.
7. Confirmed manager-side receipt of Mac Rootcheck and FIM modification alerts.

## Lessons learned

- A SIEM finding is an investigation lead, not a verdict.
- Platform-specific behaviour can create false positives.
- Configuration changes should be based on the benchmark condition and verified after a fresh scan.
- A successful agent connection and event pipeline are separate validation points.
- Clear limitations and evidence make a security report more trustworthy than an unsupported claim of full security.

## Follow-up work

- Apply the pending macOS update when ready, then refresh vulnerability inventory.
- Reassess unresolved UDP Rootcheck findings.
- Capture fresh manager-side evidence for FIM addition and deletion events if needed.
- Re-run SCA after relevant changes and confirm the new scan timestamp.
- Add reviewed, sanitized dashboard screenshots to the evidence folder.

## Final status

The practical lab and core SOC validation are complete for this iteration. The remaining items are explicitly documented as follow-up work, not represented as completed remediation.
