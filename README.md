<div align="center">

# CTF & Security Lab Writeups

**A structured collection of hands-on security assessments, CTF investigations, and technical walkthroughs.**

[![Platform](https://img.shields.io/badge/Focus-CTF%20%7C%20Vulnerability%20Research-9b1c31?style=for-the-badge)](#)
[![Writeups](https://img.shields.io/badge/Writeups-THM%20%7C%20HTB%20%7C%20VulnHub-171717?style=for-the-badge)](#)
[![Format](https://img.shields.io/badge/Format-PDF%20%2B%20Markdown-9b1c31?style=for-the-badge)](#)

*By **Soumitra Patra** · Security Analyst | VAPT*

</div>
<div align="center">
  <img src="assets/ctf-portfolio-banner.png"
       width="100%"
       alt="CTF Writeups - Cybersecurity Portfolio">
</div>

---

## Overview

This repository documents practical security work completed in controlled Capture The Flag (CTF) environments and intentionally vulnerable lab machines. It is maintained as a technical knowledge base and a portfolio of repeatable methodology, evidence-driven analysis, and clear security reporting.

The collection covers enumeration, attack-surface analysis, vulnerability validation, exploitation, privilege escalation, and post-exploitation observations where applicable. Each writeup aims to explain **why a technique works**, not simply list commands.

## Platforms

| Platform | What you'll find | Directory |
|---|---|---|
| [TryHackMe](https://tryhackme.com/) | Guided rooms, challenges, and learning paths | `writeups/tryhackme/` |
| [Hack The Box](https://www.hackthebox.com/) | Machines, challenges, and lab investigations | `writeups/hackthebox/` |
| [VulnHub](https://www.vulnhub.com/) | Offline vulnerable-machine assessments | `writeups/vulnhub/` |

## Technical Coverage

Topics represented in the writeups may include:

- **Reconnaissance & Enumeration:** Nmap, service discovery, SMB, DNS, LDAP, HTTP, and directory enumeration.
- **Web Application Security:** Burp Suite, authentication and authorization testing, injection flaws, and common OWASP vulnerability classes.
- **Windows & Active Directory:** Domain enumeration, Kerberos, NTLM, delegation, ACL analysis, and Active Directory attack paths.
- **Linux Security:** Local enumeration, permissions, sudo misconfigurations, SUID/SGID, and privilege-escalation analysis.
- **Exploitation & Validation:** Metasploit and focused manual validation in authorized lab environments.
- **Analysis & Reporting:** Evidence capture, attack-path reasoning, impact, remediation notes, and reproducible documentation.


## Repository Structure

```text
ctf-writeups/
├── README.md
├── .gitignore
├── writeups/
│   ├── tryhackme/
│   │   └── <room-name>/
│   │       ├── writeup.pdf
│   │       ├── writeup.md        # optional searchable version (Coming soon ....!)
│   │       └── images/
│   ├── hackthebox/
│   │   └── <machine-or-challenge>/
│   │       ├── writeup.pdf
│   │       ├── writeup.md        # optional searchable version (Coming soon ....!)
│   │       └── images/
│   └── vulnhub/
│       └── <machine-name>/
│           ├── writeup.pdf
│           ├── writeup.md        # optional searchable version (Coming soon ....!)
│           └── images/
├── templates/
│   └── WRITEUP-TEMPLATE.md
└── assets/
```

## Writeup Index

Add each completed lab to the relevant table. Link directly to the PDF so visitors can open it in the GitHub browser.

### TryHackMe

| Focus | Difficulty | Report |
|---|---:|---|
| *e.g. Linux / Web / AD* | *Easy / Medium / Hard* | [Link](writeups/tryhackme/) |

### Hack The Box

| Focus | Difficulty | Report |
|---|---:|---|
| *e.g. Linux / Windows / AD* | *Easy / Medium / Hard* | [Link](writeups/hackthebox/) |

### VulnHub

| Focus | Difficulty | Report |
|---|---:|---|
| *e.g. Linux / Windows/ Web* | *Beginner / Intermediate / Advanced* | [Link](writeups/vulnhub/) |

## Documentation Standard

Each report should aim to include:

1. **Lab context:** platform, machine/room, difficulty, and scope.
2. **Objective and methodology:** the approach and the reason for each major step.
3. **Reconnaissance:** discovered hosts, ports, services, and relevant evidence.
4. **Enumeration:** the paths and hypotheses investigated.
5. **Vulnerability analysis:** root cause, validation, and security impact.
6. **Exploitation path:** concise commands and explanations, with sensitive values redacted.
7. **Privilege escalation / objectives:** only where relevant to the lab.
8. **Lessons learned:** key takeaways, defensive perspective, and remediation ideas.
9. **References:** official documentation and other sources consulted.

## How to Read the Reports

- Open a platform folder and select a machine or room.
- Open `writeup.pdf` to view the formatted report in GitHub.
- Where available, use `writeup.md` for searchable text and easier code review.
- Screenshots and supporting evidence are stored in that lab's `images/` folder.

## Responsible Use

All material is produced from intentionally vulnerable machines, CTF platforms, or environments for which testing is explicitly authorized. The commands and techniques are shared for educational and defensive security purposes.

**Do not use these techniques against systems without explicit authorization.** Follow each platform's rules on spoilers, disclosure, and redistribution. Do not publish real credentials, tokens, personal data, VPN configuration files, private keys, or other secrets. Redact flags if platform rules or the challenge's disclosure policy require it.

## About

I work in cybersecurity with an interest in web application security, network penetration testing, API security, and practical security research. This repository is a record of continued hands-on learning and an effort to communicate technical findings clearly.

- **Author:** Soumitra Patra
- **Focus:** Security Analysis · VAPT · Web / Network / API Security
- **Profile:** [LinkedIn](https://www.linkedin.com/in/soumitra-patra-a72102368/) · [GitHub](https://github.com/Cypher1ne)


---

<div align="center">

**Learn · Enumerate · Validate · Document**

</div>
