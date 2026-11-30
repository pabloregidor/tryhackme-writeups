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


## What was hard / What I learned

- Absolutely everything, this has been my first ever challenge room and I felt really confused.
  I didn't know how to move, what to look for, what tool to use. On other hand, it was my first time using red team tools and doing something about the topic.
- I think I was more focused on avoiding failure than on discovering the problem, because it was a safe environment. Still, I learned something about pentesting and about analysing packets to discover brute force attacks.
