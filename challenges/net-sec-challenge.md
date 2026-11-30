# Challenge: Net Sec Challenge (2026-11-28)

## Incident summary

- This was a pentest room: brute force against a machine I had scanned before.

## Investigation timeline

- Step 1: I searched the network with nmap --open looking for open ports.
- Step 2: Then the room gave me two FTP usernames and I used hydra with rockyou.txt to brute force them.
- Step 3: Finally, I made a sneakier scan with nmap -sF to evade the IDS.

## Indicators of Compromise (IoCs)

- N/A — this is an offensive practice room against the room's own target, so there are no third-party IoCs to collect.

## MITRE ATT&CK mapping

- T1595 — Active Scanning — `nmap --open` port scan against the target; the scan output lists the open ports found.
- T1110.001 — Brute Force: Password Guessing — `hydra` with `rockyou.txt` against FTP; the FTP logs show many failed logins followed by a valid one.
- T1046 — Network Service Discovery — `nmap -sF` FIN scan to enumerate ports while trying to evade the IDS; the IDS detected the stealth scan.

## Recommendations

- **Port scanning (nmap --open / -sF):** keep the IDS rule that caught the FIN scan and alert on scanning traffic at the perimeter, blocking the source after repeated scans.
- **Brute force (hydra + rockyou.txt on FTP):** enforce rate limiting and account lockout, require strong passwords and monitor repeated failed FTP logins.
- **FTP service:** move to SFTP/FTPS and restrict access to trusted hosts.

## What was hard / What I learned

- I got stuck on the last step for a long time, thinking the solution was changing the packet interval with -T1.
- This was a tools-focused room that made me understand how to use them to get the information an attacker wants.
