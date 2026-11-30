# Room: Pyramid of Pain (2026-11-15)

## Objective

- Learn about the Pyramid of Pain framework, used to improve CTI efficiency.

## Key concepts

- The use of hashes to identify malicious software, and how easy it is to change one with a single appended line.
- The hash algorithms that have been used and are being used nowadays, as SHA-2 or SHA-3.
- The importance of the IP in threat defense (by blocking the host via firewall or denying packets) and how attackers manage to change their address with fast flux.
- DNS used by attackers, that is more complex to fake, the use of url-shortening and punycode to fool.(malicious sites usually check the internet connection or try to launch processes to the C&C)
- Host artifacts as a way to detect attacks and how they annoy the attackers, making them use more resources
- Network artifacts also annoy the attackers: they make them go back and rethink. Can be discovered using pcap to see user-agent headers, c2 info, URI patterns
- Tools is the challenging level to the attacker, once you have detected the tools, he has to invest a lot to make another one that has potential.
- TTP is the tough level: if you can detect the tactics, techniques & procedures, you leave the attacker almost helpless.

## Tools / commands used

- any.run reports
- MalwareBazaar and MalShare
- SOC Prime Threat Detection Marketplace -> for detection rules
- ssdeep for fuzzy hashing comparison
- MITRE ATT&CK matrix web, that has the TTPs

## What was hard

The tools level, didn't make sense to me at the beginning.
It is a lot of information that is relevant to the process

## MITRE ATT&CK mapping (if any)

N/A

## What I concluded / Assumption I got wrong / What I still don't understand

- This topic has to be in mind whenever dealing with an alert.
- I thought it would be way easier to map the process to follow in my mind.
- How to proceed during an attack or an alert, or how I can detect one while watching the flow of some packets.
