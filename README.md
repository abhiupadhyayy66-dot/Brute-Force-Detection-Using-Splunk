# Brute-Force Login Detection Using Splunk (SOC L1 Home Lab)

## Project type
Self-directed cybersecurity home lab using synthetic authentication logs. This is a simulated portfolio project, **not** professional work experience and not evidence of activity on a real company network.

## Objective
Detect repeated failed logins from a single source IP, identify accounts targeted, and document a basic SOC L1 triage and escalation decision.

## Scenario
A synthetic Windows-style authentication dataset contains successful and failed login events. The analyst must identify repeated failures, distinguish a possible password-spraying/brute-force pattern from ordinary user error, and check whether a successful login followed the failures.

## Files
- `data/authentication_events.csv` — synthetic event dataset
- `splunk/brute_force_detection.spl` — SPL searches to run in Splunk
- `reports/investigation_report.md` — sample analyst report based on the included data
- `reports/triage_checklist.md` — repeatable triage checklist

## Run it in Splunk
1. Install Splunk Enterprise or use a Splunk environment you are authorized to access.
2. In Splunk, choose **Add Data → Upload** and upload `data/authentication_events.csv`.
3. Set source type to `csv` (or use automatic field extraction).
4. Open **Search & Reporting**.
5. Run the SPL queries in `splunk/brute_force_detection.spl` one at a time. If your index is not `main`, replace `index=main` with your index name.
6. Review the results and compare them with `reports/investigation_report.md`.

## Detection logic
The main search groups failed authentication events by source IP over a 10-minute window. A threshold of 5 or more failures is used as a lab detection rule. Thresholds should be tuned to the environment; a threshold alone does not prove malicious activity.

## Key fields
- `timestamp`: event time in ISO 8601 UTC
- `src_ip`: source IP address (documentation/test ranges only)
- `username`: account name in the synthetic dataset
- `event_id`: 4625 = failed logon; 4624 = successful logon
- `status`: `failure` or `success`
- `host`: destination host
- `logon_type`: illustrative Windows logon type

## Expected learning outcomes
- Import and search authentication logs in Splunk
- Write SPL using `stats`, `where`, `bin`, and `timechart`
- Identify repeated failures and possible follow-on success
- Document evidence, uncertainty, impact, and recommended escalation

## Important limitations
- All events and IPs are synthetic and intended for training.
- The dataset is deliberately small and does not represent production telemetry.
- A real investigation should correlate endpoint, VPN, identity-provider, firewall, and threat-intelligence evidence.
- Do not test against systems or accounts without explicit authorization.

## Suggested LinkedIn description
Built a Splunk-based SOC L1 home lab to detect repeated failed logins using synthetic Windows authentication events. Created SPL searches to aggregate failures by source IP, identify targeted accounts, and check for successful logins after repeated failures. Documented alert triage, evidence, limitations, and escalation recommendations. This was a self-directed simulation, not production experience.

## Suggested resume bullet
**Brute-Force Login Detection Using Splunk (Home Lab):** Ingested synthetic authentication logs into Splunk, developed SPL searches to detect repeated failed logins by source IP, investigated targeted accounts and subsequent successful logons, and documented SOC L1 triage and escalation recommendations.
