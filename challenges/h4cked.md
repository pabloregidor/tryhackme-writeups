# Challenge: H4cked (2026-11-16)

## Incident summary

- The alert: a lot of login failed attempts in a user, a successful one and an upload to the server.
- Verdict: true positive, the attacker brute-forced the password and installed a reverse shell on the host.

## Investigation timeline

- I did it really manually; I didn't know how to begin, so I watched the packets and saw the brute force attack against FTP, and then the upload of a file to the server. The file was a reverse shell the attacker used to install a rootkit.
- Then I used Hydra to get in the same way and changed the reverse shell to become root and see the flag in the Reptile folder (the folder where the repository was installed)
- Before being able to finish, I deleted the shell.php file and had to recover it from the templates. I thought about recovering it from the pcap file, but I didn't have it on the AttackBox machine.

## Indicators of Compromise (IoCs)

- Compromised account, web shell in /var/www/html

## MITRE ATT&CK mapping

- T1110 — Brute Force — repeated failed logins followed by a successful one on FTP.
- T1505.003 — Web Shell — the uploaded shell.php in /var/www/html.
- T1014 — Rootkit — the Reptile rootkit installed after the shell.

## Recommendations

- **FTP brute force:** disable unencrypted FTP in favor of SFTP/FTPS, enforce strong passwords, and apply rate limiting / account lockout on repeated failed logins.
- **Web shell upload (`/var/www/html/shell.php`):** restrict write permissions in web root directories and disable PHP execution in upload paths where it is not required.
- **Rootkit persistence (Reptile):** enable File Integrity Monitoring (FIM) and alert on unauthorized kernel module loads or unexpected files in web/system directories.

## What was hard / What I learned

- Being my first PCAP investigation, structuring the initial triage took time — specifically filtering FTP authentication traffic in Wireshark and tracing the uploaded PHP web shell.
- I learned how attacker authentication attempts and file uploads look at the packet level, and why validating each hypothesis step by step matters more than rushing to conclusions.
