# Challenge: Eviction (2026-11-24)

## Incident summary

- The alert: a classified intelligence report says an APT group (APT28) might attack E-corp, so I have to profile them with the MITRE ATT&CK Navigator, check if they are already inside and stop them.
- Verdict: true positive, they got in by spearphishing and tried to steal intellectual property, but the exfiltration was blocked because they couldn't reach the C2.

## Investigation timeline

- I loaded the APT28 layer in the ATT&CK Navigator and answered question by question following the kill chain.
- Spearphishing link is the technique used both for recon and initial access, and the accounts they compromise to develop resources are the email accounts.
- For execution I looked for malicious file and malicious link, and after that the interpreters PowerShell and Windows Command Shell, where the obfuscated scripts showed up touching the registry run keys for persistence.
- Then rundll32 for proxy execution (defense evasion) and tcpdump on a compromised host = network sniffing for discovery.
- Lateral movement through SMB / Windows Admin Shares, and the target repository to steal the IP was SharePoint.
- Last one, they collected the data but couldn't connect to the C2, if they retry they would use external proxy and multi-hop proxy. With the detections in place, they gave up.

## Indicators of Compromise (IoCs)

This room is CTI, not log analysis, so instead of artifacts the "indicators" are the APT28 TTPs highlighted in the Navigator layer.

## MITRE ATT&CK mapping

- `T1566.002` — Phishing: Spearphishing Link (reconnaissance / initial access)
- `T1586.002` — Compromise Accounts: Email Accounts
- `T1204.001` / `T1204.002` — User Execution: Malicious Link / Malicious File
- `T1059.001` / `T1059.003` — Command and Scripting Interpreter: PowerShell / Windows Command Shell
- `T1547.001` — Boot or Logon Autostart Execution: Registry Run Keys
- `T1218.011` — System Binary Proxy Execution: Rundll32
- `T1040` — Network Sniffing (`tcpdump` on compromised host)
- `T1021.002` — Remote Services: SMB/Windows Admin Shares
- `T1213.002` — Data from Information Repositories: SharePoint
- `T1090.002` / `T1090.003` — Proxy: External Proxy / Multi-hop Proxy

## Recommendations

- Detect the techniques, not single artifacts: mail filtering for phishing, monitor run keys and rundll32, alert on tcpdump appearing where IT didn't install it.
- What actually saved the data was cutting the C2 connection, so egress filtering against proxies/anonymizers is key.

## What was hard / What I learned

- At the beginning the amount of techniques in the layer overwhelmed me, but each question pointed to a phase of the kill chain so it became a guided search.
- I learnt how to use the Navigator layers to profile a threat group, this time thinking as CTI: knowing the adversary before he is inside, no logs involved.
