# Room: Cyber Kill Chain (2026-11-18)

## Objective

- To understand the Cyber Kill Chain, and its use to evaluate the security in a network and defend against attacks.

## Key concepts

- The reconnaissance phase in the chain: the tools (OSINT, email scrapers, ...) and how deep work here can make an attack succeed
- Weaponization is where the attacker turns data into tools via malware, exploits and payloads.
- The delivery phase is when the attacker decides how to infect the victim's host. Here we learn: phishing (email with malicious software or links; spear-phishing when it is directed), USB drop (in public places or, more sophisticated, when the attacker plants it deliberately at a company) and watering hole, where the victims' visits are studied and the attacker clones the website to fool the target.
- Exploitation is where the attacker executes code (malicious macro, zero days or CVEs). To detect it you have to look at process spawns, suspicious command lines in logs, registry changes or new services created.
- Installation is where the attacker gains persistence: via web shell, modifying services (or executing a payload with a service name, known as masquerading), with a backdoor or by adding run keys. Using timestomping he can change the timestamp to clean his traces.
- Command & Control: the compromised host communicates with an external server set up by the attacker (usually over HTTPS & DNS tunnelling).
- Exfiltration / actions on objectives is the end, where the attacker takes action on the host (collect credentials, delete backups and shadow copies, internal reconnaissance, ...)

## Tools / commands used

- N/A — theory room, no tooling was needed.

## What was hard

It is a really theoretical room, so I tried to extract all the important things. No hands-on lab, so nothing to get stuck on.

## MITRE ATT&CK mapping (if any)

N/A

## What I concluded / Assumption I got wrong / What I still don't understand

- Understanding the attack frameworks is a must to know how to react to the different actions the attacker will take and to prevent his next steps
- N/A
- I don't think there's much to misunderstand
