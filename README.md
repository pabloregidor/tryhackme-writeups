# TryHackMe Writeups — SOC Level 1

Technical documentation of defensive security labs and incident-style investigations from the TryHackMe **SOC Level 1** path (Blue Team).

- **Scope:** 5 incident/challenge investigations + 10 core SOC & phishing lab writeups *(in progress)*.
- **Policy:** No room answers or flags are published — only methodology, technical artifacts, MITRE ATT&CK mapping, and remediation guidance.
- **Safety:** All IoCs are defanged (`hxxp[://]`, `1.2[.]3[.]4`) and credentials are masked.
- **Templates:** [challenge](docs/challenge-template.md) · [room writeup](docs/writeup-template.md).

## Challenges (Incident Investigations)

| # | Challenge | Focus | Key MITRE ATT&CK | Date | Writeup |
|---|-----------|-------|------------------|------|---------|
| 1 | Juicy Details | Log analysis (`access.log`, `auth.log`), brute force, SQLi | `T1595`, `T1110.001`, `T1190`, `T1005` | 2026-11-18 | [link](challenges/juicy-details.md) |
| 2 | Summit | Pyramid of Pain layered detections (firewall, DNS, Sysmon, C2 beacon) | `T1562.001`, `T1071`, `T1074.001` | 2026-11-23 | [link](challenges/summit.md) |
| 3 | Eviction | CTI profiling of APT28 using MITRE ATT&CK Navigator | `T1566.002`, `T1059`, `T1547.001`, `T1021.002` | 2026-11-24 | [link](challenges/eviction.md) |
| 4 | H4cked | PCAP analysis, FTP brute force, PHP web shell & Reptile rootkit | `T1110`, `T1505.003`, `T1014` | 2026-11-16 | [link](challenges/h4cked.md) |
| 5 | Net Sec Challenge | Offensive recon & FTP brute force analyzed from a defensive lens | `T1595`, `T1110.001`, `T1046` | 2026-11-28 | [link](challenges/net-sec-challenge.md) |

## Rooms (SOC Level 1 Path)

| # | Room | Module | Date | Writeup |
|---|------|--------|------|---------|
| 1 | Splunk: The Basics | Core SOC Solutions | 2026-11-12 | [link](rooms/soc-level-1/core-soc-solutions/splunk-the-basics.md) |
| 2 | TCPDUMP: The Basics | Core SOC Solutions | 2026-11-12 | [link](rooms/soc-level-1/core-soc-solutions/tcpdump-the-basics.md) |
| 3 | Elastic Stack: The Basics | Core SOC Solutions | 2026-11-13 | [link](rooms/soc-level-1/core-soc-solutions/elk-the-basics.md) |
| 4 | Introduction to SOAR | Core SOC Solutions | 2026-11-13 | [link](rooms/soc-level-1/core-soc-solutions/introduction-to-soar.md) |
| 5 | Pyramid of Pain | Cyber Defense Frameworks | 2026-11-15 | [link](rooms/soc-level-1/cyber-defense-frameworks/pyramid-of-pain.md) |
| 6 | Cyber Kill Chain | Cyber Defense Frameworks | 2026-11-18 | [link](rooms/soc-level-1/cyber-defense-frameworks/cyber-kill-chain.md) |
| 7 | Unified Kill Chain | Cyber Defense Frameworks | 2026-11-20 | [link](rooms/soc-level-1/cyber-defense-frameworks/unified-kill-chain.md) |
| 8 | MITRE | Cyber Defense Frameworks | 2026-11-23 | [link](rooms/soc-level-1/cyber-defense-frameworks/mitre.md) |
| 9 | Phishing Analysis Fundamentals | Phishing Analysis | 2026-11-30 | [link](rooms/soc-level-1/phishing-analysis/phishing-analysis-fundamentals.md) |
| 10 | Phishing Emails in Action | Phishing Analysis | 2026-12-01 | [link](rooms/soc-level-1/phishing-analysis/phishing-emails-in-action.md) |

## Structure

```
challenges/<challenge>.md
rooms/soc-level-1/<module>/<room>.md
docs/            templates
```
