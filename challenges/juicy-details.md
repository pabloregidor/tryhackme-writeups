# Challenge: Juicy Details (2026-11-18)

## Incident summary

- The alert: triggered by a network scan and a lot of failed login attempts; hacking tools can also be seen in the access logs.
- Verdict: true positive, the host suffered a brute force attack and some data was stolen.

## Investigation timeline

- I filtered the logs looking for attack hints and it was obvious from the first nmap entries in access.log & auth.log, plus the multiple failed login attempts
- I went to the access log in search of the tools the attacker used. I looked at the different user-agents and spotted nmap, hydra, sqlmap and feroxbuster (a script would be easier, but for my first times I want to get my hands dirty with the logs).
- Then I searched for the endpoints: the one vulnerable to brute force, the one vulnerable to SQL injection and the one used to retrieve files, all of them in the access logs by user-agent and by the successful responses.
- Finally, I researched the stolen data, the affected files, where the attacker obtained the credentials and where he did the injection. Also a service and username analysis, and that was all.

## Findings

| Type | Value (defanged) | Where I found it | MITRE |
|------|------------------|------------------|-------|
| Attacker IP | 192.168[.]10[.]5 | access.log — source IP of the suspicious requests | — |
| Recon: directory/file scan | feroxbuster (User-Agent) | access.log | T1595.002 |
| Network service scan | nmap (User-Agent) | access.log | T1595.001 |
| Brute force | hydra (User-Agent) — endpoint /rest/user/login | access.log — repeated POSTs to the same endpoint | T1110.001 |
| SQL injection | sqlmap — endpoint /rest/products/search | access.log | T1190 |
| Attempted file download | coupons_2013.md.bak, www-data.bak | access.log | T1005 |

## Recommendations

- **Brute force (hydra on the login endpoint):** enforce rate limiting and account lockout on authentication endpoints
- **Attack-tool traffic (nmap/feroxbuster/sqlmap user-agents):** alert on the use of this type of tools in the SIEM
- **SQL injection (sqlmap):** migrate to parameterized queries/prepared statements (in Hibernate/JPA named parameters or PDO in PHP)

## What was hard / What I learned

- At first, I didn't think about using CLI tools (`grep`/`awk`) to query the log files efficiently.
- I learnt how to look at the logs and what to look for in them.
