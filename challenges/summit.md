# Challenge: Summit (2026-11-23)

## Incident summary

- The alert: I am the blue team of PicoSecure and a pentester (Sphinx) sends me malware samples to execute, I have to stop him using the tools of their "proprietary" software.
- Verdict: true positive, the samples were malicious (sample1.exe was a Trojan.Metasploit.A) and the goal was to climb the Pyramid of Pain until he gives up.

## Investigation timeline

- Step 1 (Hash): I submit sample1.exe to the malware sandbox, I take the hash and I block it in Manage Hashes.
- Step 2 (IP): the attacker changes the archive so the hash changes, so I execute it again in the sandbox and see the requests to hxxp[://]154.35.10[.]113:4444, I block the IP with a firewall rule (egress, deny).
- Step 3 (Domain): now the attacker has a cloud provider so he can change IPs all the time, so I block the whole domain bresonicz[.]info in the DNS filter (not only the subdomain, so he can not just swap subdomains).
- Step 4 (Host artifacts): the sample disables the real-time protection with the registry, I detect it with a sigma rule in Sysmon Event Logs > Registry Modifications (DisableRealtimeMonitoring = 1).
- Step 5 (Network artifacts): in outgoing_connections.log there is a beacon of 97 bytes every 30 minutes (1800s) always changing IP and port, so I make a sigma rule in Network Connections matching size 97 and frequency 1800 (IP and port "Any").
- Step 6 (TTPs): the last one, commands.log shows host enumeration commands with all the output going to %temp%\exfiltr8.log, so I block the creation/modification of that file with a sigma rule in File Creation and Modification. Sphinx gives up.

## Indicators of Compromise (IoCs)

| Type        | Value | Source                       |
| ----------- | ----- | ---------------------------- |
| IP / C2     | 154.35.10[.]113:4444 | Sandbox network activity (sample2.exe) |
| Domain      | bresonicz[.]info | Sandbox DNS requests (sample3.exe) |
| Registry artifact | DisableRealtimeMonitoring = 1 | Sandbox registry activity (sample4.exe) |
| Network artifact | 97 bytes beacon every 1800s | outgoing_connections.log (sample5.exe) |
| File artifact | %temp%\exfiltr8.log | commands.log (sample6.exe) |

## MITRE ATT&CK mapping

- `TA0005` / `T1562.001` — Impair Defenses: Disable or Modify Tools (disabling Windows Defender real-time protection via registry).
- `TA0011` / `T1071` — Application Layer Protocol (periodic 97-byte C2 beacon every 1800s).
- `TA0009` / `T1074.001` — Data Staged: Local Data Staging (redirecting host enumeration output to `%temp%\exfiltr8.log` prior to exfiltration `TA0010`).

## Recommendations

- Simple indicators (hash, IP, domain) are easy to change, so the SOC should focus on behavior detections like the beacon pattern and the registry protection of security tools.
- Alert on files being created in %temp% with output of commands, that is a classic staging for exfiltration.

## What was hard / What I learned

- The tricky part was the beacon one, at first I was looking for a specific IP or port and the answer was the pattern (same size + same interval).
- I learnt how the Pyramid of Pain works in practice, every block I made made the attacker spend more effort until detecting his TTPs made him give up.
