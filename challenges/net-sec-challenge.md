# Challenge: Net sec challenge (28-11-2026)

## Incident summary
- This was a pentest room based in do a brute force attack to a previously scaned machine.

## Investigation timeline

- Step 1: I search the the net with nmap in search of open ports with nmap --open
- Step 2: Then the room give me two ftp usernames and I used hydra to make a brute force attack with rockyou.txt
- Step 3: Finally, I made a more sneaky scan with nmap -sF to evade IDS

## Indicators of Compromise (IoCs)

| Type        | Value | Source                       |
| ----------- | ----- | ---------------------------- |
| user-agent  | ...   | connection logs              |
| IP / domain | ...   | VirusTotal / Hybrid Analysis |

## MITRE ATT&CK mapping

- T1595 — Active Scanning — `nmap --open` port scan against the target; the scan output lists the open ports found.
- T1110.001 — Brute Force: Password Guessing — `hydra` with `rockyou.txt` against FTP; the FTP logs show many failed logins followed by a valid one.
- T1046 — Network Service Discovery — `nmap -sF` FIN scan to enumerate ports while trying to evade the IDS; the IDS detected the stealth scan.

## Recommendations

- **Port scanning (nmap --open / -sF):** keep the IDS rule that caught the FIN scan and alert on scanning traffic at the perimeter, blocking the source after repeated scans.
- **Brute force (hydra + rockyou.txt on FTP):** enforce rate limiting and account lockout, require strong passwords and monitor repeated failed FTP logins.
- **FTP service:** move to SFTP/FTPS and restrict access to trusted hosts.

## What was hard / What I learned
- I got stuck in the last step a lot of time, thinking the solucion was changing the paquet interval to -T1 
- This was a tools focused room that make me understand how to use them to get the information an attacker wants.
