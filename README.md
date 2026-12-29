# Mostafa Mohamed

I triage alerts and write down what I found, so the next person can act on it without redoing the work.

Giza, Egypt · looking for a SOC Analyst L1 role · available immediately, open to 24/7 rotating shifts.

**Currently:** four write-ups published on Medium, the latest the five-sample phishing triage; next is the Splunk detection write-up.

If you are hiring for a SOC role, start with [phishing-triage](https://github.com/Z-Cypher/phishing-triage): five real samples worked end to end, with the one my script got wrong left in.

## What I actually do

**Phishing and email triage.** Five real samples worked end to end: full `Received` chain, From / Return-Path / Reply-To, SPF, DKIM and DMARC, defanged IOCs, attachment hashes, MITRE ATT&CK T1566. I wrote the triage script, and the report keeps the sample it got wrong and why no header rule catches that one.
→ [phishing-triage](https://github.com/Z-Cypher/phishing-triage)

**SIEM and log analysis.** A Splunk Enterprise lab with Windows Server and endpoints, worked on password spraying and brute force: SPL detection queries and Windows Security Event IDs 4624, 4625, 4672 and 4740. The lab itself is private; the SIEM and SOC side of my notes is public: [eCIR notes](https://github.com/Z-Cypher/Courses/blob/main/05-eCIR.md).

**The offensive side, which is how I learned what the logs look like from the other end.** 131 reports submitted on HackerOne and 45 vulnerabilities found, including a time-based blind SQL injection rated Critical. Ranked #2 on ION Group's Hall of Fame.
→ [HackerOne profile](https://hackerone.com/z_cypher)

## Method, written down

Three repos with the same idea: the work in the order it actually runs, a file per step, phase or topic depending on the repo, and what counts as proof before anything goes in a report.

| Repo | What it is | Size |
|---|---|---|
| [pentest](https://github.com/Z-Cypher/pentest) | Web app pentest, one test per file, mapped to OWASP WSTG v4.2 | 112 tests, 14 sections |
| [network-pentest](https://github.com/Z-Cypher/network-pentest) | Network pentest in seven phases, from enumeration to the closeout record | 7 phases |
| [bug-bounty](https://github.com/Z-Cypher/bug-bounty) | Bug bounty hunting: recon, 24 bug classes, proving impact, reporting | 24 classes |

## Findings and notes

- [writeups](https://github.com/Z-Cypher/writeups): four HackerOne findings end to end, including a self-XSS that a missing CSRF token turns into a real issue. Targets unnamed.
- [Courses](https://github.com/Z-Cypher/Courses): my study notes (Arabic, technical terms in English) from eWPT, OSCP, eCPPT, eCTHP and eCIR. No certification claimed for any of them.

## How to reach me

[LinkedIn](https://www.linkedin.com/in/z-cypher1337) · [Medium](https://z-cypher1337.medium.com) · [HackerOne](https://hackerone.com/z_cypher) · Giza, Egypt
