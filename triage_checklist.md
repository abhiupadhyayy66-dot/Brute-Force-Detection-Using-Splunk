# SOC L1 Triage Checklist

- [ ] Confirm alert time, source IP, destination host, and affected account(s).
- [ ] Validate event IDs and distinguish failed from successful logons.
- [ ] Count failures within a defined time window.
- [ ] Check whether multiple usernames were targeted.
- [ ] Check whether a successful logon followed the failures.
- [ ] Compare source IP with approved VPN, jump-host, and admin ranges.
- [ ] Correlate with endpoint, firewall, VPN, and identity-provider logs.
- [ ] Record evidence and uncertainty.
- [ ] Assign severity using the organization's policy.
- [ ] Escalate to L2 / system owner when suspicious or unresolved.
- [ ] Document actions taken and case outcome.
