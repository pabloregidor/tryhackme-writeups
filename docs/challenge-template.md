# Challenge: <name> (<YYYY-MM-DD>)

| Field | Value |
|-------|-------|
| **Verdict** | True Positive / False Positive |
| **Severity** | Low / Medium / High |
| **Artifacts / Log Sources** | e.g., `access.log`, `Sysmon`, `PCAP`, email headers |
| **Tools** | e.g., Splunk, Wireshark, `grep`/`awk`, CyberChef |
| **Escalation** | No — closed at Tier 1 / Yes — escalated to Tier 2 / IR |

## Incident Summary

- **Alert:** what triggered the investigation (SIEM rule, IDS alert, phishing report...).
- **Summary:** 2–3 lines explaining what happened, affected host/user, and final verdict.

## Investigation Timeline

- **Step 1:** initial triage query/filter and what it revealed.
- **Step 2:** pivot (field, indicator, Event ID, sandbox...) and what decision it drove.

```text
# Paste key commands, SPL/KQL queries, Wireshark filters, or Event IDs used
```

## Indicators of Compromise (IoCs)

| Type | Value (defanged) | Source | Notes |
|------|------------------|--------|-------|
| IP / Domain | `1.2[.]3[.]4` | e.g., `access.log` | ... |
| Hash / File | ... | e.g., Sysmon Event ID 11 | ... |

## MITRE ATT&CK Mapping

- `TXXXX.XXX` — Technique Name — exact log or artifact evidence supporting it.

## Recommendations

- **Immediate Containment / Escalation:** action required now (isolate host, block IP/account, reset credentials, escalate).
- **Detection & Hardening:** SIEM/Sigma rule, logging gap, or preventive control to prevent recurrence.

## Lessons Learned

- 1–3 concise technical takeaways from the investigation.
