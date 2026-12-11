# SOC L1 Investigation Report — Repeated Authentication Failures

## Case summary
- **Case ID:** LAB-SOC-001
- **Severity (initial):** Medium — requires validation
- **Detection:** 5+ failed authentication events from one source IP within a 10-minute bucket
- **Data source:** Synthetic authentication CSV supplied with this lab
- **Environment:** Training simulation only

## Findings
1. Source IP `198.51.100.23` generated six failed logons within a short period against `admin`, `administrator`, and `svc_backup` on `WIN-SRV-01`.
2. A successful logon for `svc_backup` from the same source IP followed the failures in the sample data.
3. Source IP `203.0.113.44` generated two failures followed by a success for `m.sharma`; this is below the lab threshold and could represent user error.
4. Source IP `192.0.2.55` generated three failures for `r.verma`, also below the threshold.

## Analyst assessment
The pattern from `198.51.100.23` is suspicious because it includes repeated failures across multiple account names and a subsequent successful authentication. It may indicate password guessing or another unauthorized access attempt. However, the synthetic logs alone do not establish who controlled the source IP or whether the successful logon was malicious.

## Recommended SOC L1 actions
1. Preserve the relevant authentication events and record the time range.
2. Escalate the case to SOC L2 / the identity or Windows administration team for validation.
3. Ask the system owner whether `svc_backup` was expected to authenticate from this source.
4. Correlate with VPN, firewall, endpoint, and identity-provider logs.
5. If confirmed unauthorized, follow the organization's approved containment process; do not independently disable accounts or block IPs without authorization.
6. Check for related activity from the same source against other hosts and accounts.

## Evidence to attach
- SPL search output showing the six failed events
- Timeline of failed and successful events
- Targeted account and destination host list
- Screenshot of the Splunk search results (capture after running the lab)

## Conclusion
The event meets the lab's detection threshold and warrants escalation due to the subsequent success. The correct SOC L1 decision is **investigate and escalate**, not to declare a confirmed compromise based on this dataset alone.
