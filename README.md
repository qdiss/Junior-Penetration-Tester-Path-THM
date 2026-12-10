# Adis Klobodanović - Jr Penetration Tester Portfolio

I'm a software engineer moving into security. This repository holds my work from the
TryHackMe Jr Penetration Tester path: guided pentests, vulnerability writeups, and attack-chain
reports written the way I would write them on the job.

| | |
|---|---|
| **Target role** | Junior Penetration Tester / Offensive Security (also open to SOC Analyst, IT/sysadmin, frontend roles) |
| **Based in** | Zenica, Bosnia and Herzegovina. Looking for roles in Austria (primarily Graz) |
| **Languages** | Bosnian (native), English (C1), German (learning) |
| **Progress** | In progress - Jr Penetration Tester path (18 modules, 98 hands-on labs) |
| **Related work** | See my [SOC Analyst portfolio](https://github.com/qdiss/SOC-Level-1-Path-THM) for blue-team writeups |

## About Me

My background is in software engineering (Linux, Nginx, PostgreSQL). I'm building toward a
career in offensive security, starting from the attacker side with TryHackMe's Jr Penetration
Tester path after completing the SOC Level 1 path on the blue-team side. Understanding both
sides is deliberate - it makes for better detections and better pentest reports alike.

## How This Repository Works

Every completed room has its own folder with a `README.md` writeup, following the same layout
so they're quick to scan:

- **Overview & objectives** - what the room was about
- **Methodology / steps** - what I did and why, not just the commands
- **Findings** - vulnerabilities identified, with severity
- **Remediation** - what I'd recommend to the client
- **Takeaways & skills** - what I learned

The template is in [`WRITEUP-TEMPLATE.md`](./WRITEUP-TEMPLATE.md). I don't publish flags,
answers, or credentials from any room, per TryHackMe's rules - the writeups are about method
and reasoning.

## Progress - TryHackMe Jr Penetration Tester

| # | Module | Status |
|---|--------|--------|
| 1 | [Start Your Cyber Security Journey](./01-start-your-cyber-security-journey/) | Not started |
| 2 | [Penetration Testing Foundations](./02-penetration-testing-foundations/) | In progress |
| 3 | [Network Reconnaissance](./03-network-reconnaissance/) | Not started |
| 4 | [Nmap](./04-nmap/) | Not started |
| 5 | [Web Application Security Fundamentals](./05-web-application-security-fundamentals/) | Not started |
| 6 | [Burp Suite](./06-burp-suite/) | Not started |
| 7 | [Web Application Vulnerabilities I](./07-web-application-vulnerabilities-i/) | Not started |
| 8 | [Web Application Vulnerabilities II](./08-web-application-vulnerabilities-ii/) | Not started |
| 9 | [Vulnerability Knowledge](./09-vulnerability-knowledge/) | Not started |
| 10 | [OWASP Top 10 (2025)](./10-owasp-top-10-2025/) | Not started |
| 11 | [Password Attacks](./11-password-attacks/) | Not started |
| 12 | [Metasploit and Exploitation](./12-metasploit-and-exploitation/) | Not started |
| 13 | [Privilege Escalation](./13-privilege-escalation/) | Not started |
| 14 | [Active Directory Security Testing Basics](./14-active-directory-security-testing-basics/) | Not started |
| 15 | [Specialized Domains](./15-specialized-domains/) | Not started |
| 16 | [Python Scripting Basics](./16-python-scripting-basics/) | Not started |
| 17 | [Pentesting Methodologies and Reporting](./17-pentesting-methodologies-and-reporting/) | Not started |
| 18 | [Jr Pentester Challenges](./18-jr-pentester-challenges/) | Not started |

## Featured Work

| Writeup | What I did |
|---|---|
| [Guided Pentest: Web](./02-penetration-testing-foundations/guided-pentest-web/) | Chained an IDOR, a weak password reset, and a file upload filter bypass into full RCE against a recruitment portal |

*(More rows get added here as rooms are completed - same format as the SOC repo's Featured Work table.)*

## Skills

Filled in as modules are completed. Planned coverage, based on the path's structure:

- **Methodology & recon** - pentest frameworks, the Cyber Kill Chain, passive/active reconnaissance, Nmap
- **Web application testing** - content discovery, Burp Suite, SQLi, XSS, CSRF, SSRF, IDOR, broken auth, file inclusion, command injection, API testing, OWASP Top 10 (2025)
- **Password attacks** - wordlists, Hydra, offline cracking
- **Exploitation** - Metasploit, shells & listeners, payload generation
- **Privilege escalation** - Linux and Windows privesc, enumeration and automation
- **Active Directory** - AD authentication, enumeration, credential harvesting, lateral movement
- **Specialized domains** - wireless, mobile, cloud, LLM pentesting, DevSecOps
- **Scripting** - Python for pentesting automation
- **Reporting** - threat modeling, scoping, report writing, re-testing

## Tools

Updated as I use them. Expected across the path: Nmap, Gobuster/Feroxbuster, Burp Suite,
Metasploit, Hydra, Nikto, Python, and standard Linux pentesting tooling.

## Certifications

| Certification | Provider | Status |
|---|---|---|
| SAL1 - Security Analyst Level 1 | TryHackMe | Completed, [certificate](https://assets.tryhackme.com/certification-certificate/6b173bb77a8b12a1beea5465.pdf) |
| PT1 - Jr Penetration Tester | TryHackMe | In Progress |

## Learning Paths (TryHackMe)

| Learning Path | Provider | Status |
|---|---|---|
| Jr Penetration Tester | TryHackMe | In progress |
| SOC Level 1 | TryHackMe | Completed, [certificate](https://tryhackme.com/certificate/THM-YBGH0ECPKD) |
| Cyber Security 101 | TryHackMe | Completed, [certificate](https://tryhackme.com/certificate/THM-YCRPPFTLAI) |
| Pre Security | TryHackMe | Completed, [certificate](https://tryhackme.com/certificate/THM-B7V308QP0O) |

## Repository Structure

```
├── 01-start-your-cyber-security-journey/
├── 02-penetration-testing-foundations/
│   └── guided-pentest-web/
├── 03-network-reconnaissance/
├── 04-nmap/
├── 05-web-application-security-fundamentals/
├── 06-burp-suite/
├── 07-web-application-vulnerabilities-i/
├── 08-web-application-vulnerabilities-ii/
├── 09-vulnerability-knowledge/
├── 10-owasp-top-10-2025/
├── 11-password-attacks/
├── 12-metasploit-and-exploitation/
├── 13-privilege-escalation/
├── 14-active-directory-security-testing-basics/
├── 15-specialized-domains/
├── 16-python-scripting-basics/
├── 17-pentesting-methodologies-and-reporting/
├── 18-jr-pentester-challenges/
├── WRITEUP-TEMPLATE.md
└── LICENSE
```

Each numbered folder is a module of the Jr Penetration Tester path. Its `README.md` lists the
module's rooms as a checklist; every completed room gets its own subfolder with a writeup.

## Contact

I'm looking for a junior penetration tester / offensive security role (or SOC analyst / IT
roles). You can reach me via LinkedIn or email - links in my other repos / CV.
