# SOC Investigation Methodology

## 1. Establish telemetry

- Confirm manager service health.
- Confirm the endpoint agent is registered and active.
- Confirm endpoint events are arriving in manager alert logs.

## 2. Test endpoint monitoring

- Select a dedicated test directory.
- Create, modify, and delete harmless test files.
- Review the corresponding FIM event types and hashes.
- Record which events were confirmed locally and which reached the manager.

## 3. Triage host-based findings

- Identify the rule ID, severity, timestamp, endpoint, and event source.
- Correlate with local system information.
- Distinguish confirmed observations from hypotheses.
- Record unresolved findings rather than dismissing them without evidence.

## 4. Review vulnerability inventory

- Check affected endpoint and operating-system version.
- Review severity and CVE details.
- Distinguish vulnerability matches from confirmed exploitation.
- Identify remediation and re-scan follow-up.

## 5. Assess security configuration

- Review benchmark failures individually.
- Verify the exact check requirement before changing settings.
- Consider hardware and OS applicability.
- Avoid risky changes solely to increase a compliance score.
- Record the final score and unresolved checks.

## 6. Report

- Include scope, environment, methods, evidence, findings, limitations, and follow-up.
- Redact private addresses and credentials.
- Never present a likely false positive as conclusively resolved.
