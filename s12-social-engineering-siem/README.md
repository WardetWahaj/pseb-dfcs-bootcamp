# DFCS Bootcamp | Atomcamp (PSEB)

![Program](https://img.shields.io/badge/PROGRAM-DFCS%20BOOTCAMP-1F4B99?style=for-the-badge)
![Status](https://img.shields.io/badge/STATUS-IN%20PROGRESS-D97706?style=for-the-badge)

**Cybersecurity Training, Practical Labs, Technical Reports & Projects**

Author: Raja Wardet Wahaj

---

## About This Repository

This repository documents my practical work in the DFCS Bootcamp (Atomcamp, Cohort 2). It is a structured record of labs, scripts, research and evidence, covering cybersecurity fundamentals, malware research, Linux administration, network scanning, vulnerability assessment/penetration testing, client-side attacks and privilege escalation, web reconnaissance and web app pentesting, file upload exploitation, session interception/MITM/anonymity, social engineering and phishing, SIEM operations, Active Directory penetration testing, and Python programming.

---

## Training Progress

| Session | Topic | Status | Documentation |
|---|---|---|---|
| S01 | Foundations: Malware Research, Linux Permissions, Caesar Cipher | **Completed** | [View Session](s01-foundations/README.md) |
| S02 | To be updated | Pending | — |
| S03 | To be updated | Pending | — |
| S04 | To be updated | Pending | — |
| S05 | To be updated | Pending | — |
| S06 | Network, Port and Vulnerability Scanning | **Completed** | [View Session](s06-scanning/README.md) |
| S07 | Vulnerability Assessment & Penetration Testing (Nessus + Metasploit) | **Completed** | [View Session](s07-report/README.md) |
| S08 | Client-Side Attacks: Payloads, Privilege Escalation, Career Paths | **Completed** | [View Session](s08-client-side/README.md) |
| S09 | Recon & Web App Pentesting (Dorking, Subdomains, ZAP vs Burp) | **Completed** | [View Session](s09-recon-and-upload/README.md) |
| S10 | Recon Workflow & File Upload Exploitation | **Completed** | [View Session](s10-upload-exploitation/README.md) |
| S11 | Session Interception, MITM, Anonymity & the Dark Web | **Completed** | [View Session](s11-session-interception/README.md) |
| S12 | Social Engineering, Phishing, Location Tracking, Email Spoofing & SIEM | **Completed** | [View Session](s12-social-engineering-siem/README.md) |
| S13 | Active Directory Penetration Testing (GOAD-Mini: sevenkingdoms.local) | **Completed** | [View Session](s13-ad-pentest/README.md) |
| S14 onwards | To be updated | Upcoming | — |

*Progress will be updated as the training continues.*

---

## Completed Practical Work

### S01 — Foundations

| Task | Description |
|---|---|
| Task A | Malware types with real-world examples; most dangerous type for a Pakistani SME |
| Task B2 | Linux file permissions using symbolic and octal `chmod` |
| Task B3 | Caesar cipher decoder in Python (all 25 shifts) |

[**View Complete S01 Documentation**](s01-foundations/README.md)

### S06 — Network, Port and Vulnerability Scanning

Lab: Kali Linux (attacker) against Metasploitable 2 (target) in an isolated NAT lab.

| Finding | Identifier | CVSS v3.1 | Severity |
|---|---|:---:|---|
| vsftpd 2.3.4 backdoor | CVE-2011-2523 / CWE-78 | 9.8 | Critical |
| Exposed phpinfo.php | CWE-200 | 5.3 | Medium |
| Telnet service exposed | CWE-319 | 5.9 | Medium |

Also completed: **B3** (CVSS vector decoded) and **B4** (CWE classification of three vulnerabilities).

[**View Complete S06 Documentation**](s06-scanning/README.md)

### S07 — Vulnerability Assessment & Penetration Testing Report

Full grey-box VA/PT engagement against Metasploitable 2: manual enumeration, an automated Tenable Nessus scan, a Metasploit exploitation walkthrough to root via the vsftpd backdoor, and post-exploitation enumeration.

| Finding | CVSS | Severity |
|---|:---:|---|
| vsftpd 2.3.4 backdoor (CVE-2011-2523) | 9.8 | Critical |
| Default credentials (msfadmin) | 8.8 | High |
| Telnet exposed | 5.9 | Medium |
| phpinfo.php disclosure | 5.3 | Medium |

Nessus flagged 24 findings (7 Critical, 2 High, 3 Medium, 1 Low, 11 Info) and agreed with all 4 manually validated findings.

[**View Complete S07 Documentation**](s07-report/README.md)

### S08 — Client-Side Attacks: Payloads and Privilege Escalation

Windows 10 lab: `msfvenom`-generated Meterpreter payload, caught with `multi/handler`, escalated from a filtered Administrator token to `NT AUTHORITY\SYSTEM` after UAC blocked the first `getsystem` attempt, via the `bypassuac_fodhelper` module. Also covers a 9-family malware classification table and a career roadmap (SOC L1 → network/AD penetration testing).

[**View Complete S08 Documentation**](s08-client-side/README.md)

### S09 — Recon & Web App Pentesting

A full scope document and rules of engagement for a hypothetical `*.intel.com` test, six Google dorks run against a live domain, three-tool subdomain reconciliation (subfinder/assetfinder/amass) with wildcard-noise cleanup and live-host resolution via `httpx-toolkit`, and a structural + hands-on comparison of OWASP ZAP vs. Burp Suite Community against DVWA.

[**View Complete S09 Documentation**](s09-recon-and-upload/README.md)

### S10 — Recon Workflow & File Upload Exploitation

A defensible ten-step reconnaissance workflow (whois → dig → subdomain enumeration → httpx → nmap → whatweb → content discovery → crawling → fuzzing → misconfig scanning), then the DVWA file-upload module exploited across all three security levels on this build. Direct RCE at Low (`uid=33(www-data)`), a client-MIME bypass at Medium via Burp, and a polyglot upload-filter bypass at High (filter defeated; direct execution blocked by Apache's handling of `.jpg`). Written up as CVSS 9.8 / CWE-434 with a plain-language remediation brief for a non-technical manager.

[**View Complete S10 Documentation**](s10-upload-exploitation/README.md)

### S11 — Session Interception, MITM, Anonymity & the Dark Web

**Task 1:** a plain-HTTP office LAN captured and filtered with tshark/Wireshark (300+ frames), credentials and a session cookie extracted and replayed from the capture, a cookie-flag audit (missing Secure/HttpOnly/SameSite), and a working ARP-poisoning MITM with `arpspoof`/Ettercap, including why `ip_forward` must be enabled and three layered client-side controls (DAI, HTTPS/HSTS, hardened cookies).

**Task 2:** the host's public IP looked up three ways (bare, geo/ASN-enriched, leak-tested), traffic routed through Tor's SOCKS proxy and compared to a direct request, a `proxychains` leak test showing `nmap -sT` tunnels through Tor while `-sS` leaks around it, a v3 onion service stood up from scratch and verified three ways, and the `tor --verify-config` permission trap (fails as root, succeeds as `debian-tor`).

[**View Complete S11 Documentation**](s11-session-interception/README.md)

### S12 — Social Engineering, Phishing, Location Tracking, Email Spoofing & SIEM

Cloned Google's sign-in page with SEToolkit's Credential Harvester and captured a live submission (`Email=admin`, `Passwd=4dm1n@123`), then identified the one cue — the `127.0.0.1` address bar — that gave the clone away. Chained ngrok with Storm-Breaker to turn a denied-geolocation lure into an IP-based location resolution, contrasting that against true GPS-grade accuracy. Spoofed a sender on an external domain through a public fake-mailer, walked through the expected SPF/DKIM/DMARC outcomes, and showed why the Return-Path — not the display name — is the reliable defender signal. Stood up Wazuh, captured FIM alerts for a file's full add/modify/delete lifecycle (rules 554/550/553), pulled a CIS benchmark SCA score of 27%, and wrote the correlation logic that would turn a phishing email and a new-country login into one composite high-severity alert. Closed with a countermeasures brief pairing each finding with the control that stops it and the honest reason organisations usually don't deploy that control.

[**View Complete S12 Documentation**](s12-social-engineering-siem/README.md)

### S13 — Active Directory Penetration Testing (GOAD-Mini: sevenkingdoms.local)

Grey-box AD assessment of a GOAD-Mini domain controller starting from a single low-privilege credential. Fingerprinted the DC as Windows from its TTL, confirmed SMB null sessions and anonymous LDAP root DSE queries both work, and enumerated all 15 domain users and the Domain Admins group with that one low-privilege account. AS-REP roasted `renly.baratheon` (Kerberos pre-auth disabled) and cracked the hash to `summer` with `rockyou.txt` in a single pass, then pulled `GptTmpl.inf` from SYSVOL to show a weak baseline password policy (complexity disabled, minimum length 5). Confirmed Kerberoasting correctly returns nothing domain-wide (no SPNs registered), then used BloodHound and four hand-written Cypher queries to trace a nested-group ACL abuse chain — `robert.baratheon` → SMALL COUNCIL → DRAGONSTONE → KINGSGUARD → `stannis.baratheon` → full ownership of the KINGSLANDING domain controller — without that user ever being a Domain Admin.

[**View Complete S13 Documentation**](s13-ad-pentest/README.md)

---

## Repository Structure

```
pseb-dfcs-bootcamp/
├── README.md
├── s01-foundations/
│   ├── README.md
│   ├── Scripts/
│   └── evidence/
├── s06-scanning/
│   ├── README.md
│   ├── DFCS_Day2_HomeWork_Raja_Wardet_Wahaj.pdf
│   └── figures/
├── s07-report/
│   ├── README.md
│   ├── DFCS_Day3_HomeWork_Raja_Wardet_Wahaj.docx
│   └── figures/
├── s08-client-side/
│   ├── README.md
│   ├── DFCS_Day4_HomeWork_Raja_Wardet_Wahaj.docx
│   └── figures/
├── s09-recon-and-upload/
│   ├── README.md
│   ├── day5-homework.docx
│   ├── scope/
│   ├── dorks/
│   ├── subdomains/
│   └── scanners/
├── s10-upload-exploitation/
│   ├── README.md
│   ├── day6-homework.docx
│   ├── workflow/
│   ├── upload/
│   └── remediation/
├── s11-session-interception/
│   ├── README.md
│   ├── Assignment_8_Wardet_PSEB-format.pdf
│   └── figures/
├── s12-social-engineering-siem/
│   ├── README.md
│   ├── phishing/
│   ├── location-tracking/
│   ├── email-spoof/
│   ├── siem/
│   └── countermeasures/
├── s13-ad-pentest/
│   ├── README.md
│   ├── recon/
│   ├── enumeration/
│   ├── asrep-roast/
│   ├── gpo-policy/
│   ├── kerberoast-attempt/
│   └── bloodhound/
└── ...
```

| Directory / File | Purpose |
|---|---|
| `Scripts/` | Scripts and commands developed during the session |
| `README.md` | Session overview, method, findings, conclusion |
| `evidence/`, `figures/`, `dorks/`, `subdomains/`, `scanners/`, `upload/` | Screenshots, logs, outputs, reports |
| `phishing/`, `location-tracking/`, `email-spoof/`, `siem/`, `countermeasures/` | S12 evidence screenshots and the standalone countermeasures brief |
| `recon/`, `enumeration/`, `asrep-roast/`, `gpo-policy/`, `kerberoast-attempt/`, `bloodhound/` | S13 evidence screenshots, grouped by AD attack stage |

---

## Tools & Technologies

| Category | Tools |
|---|---|
| Operating Systems | Kali Linux, Metasploitable 2, Windows 10 |
| Network Scanning | Nmap (NSE scripts), tcpdump, naabu |
| Vulnerability Management | Tenable Nessus, nikto, nuclei, sslscan |
| Exploitation & Payloads | Metasploit Framework, msfvenom, Meterpreter |
| Recon & OSINT | Google dorking, whois, dig, subfinder, assetfinder, amass, httpx-toolkit, crt.sh, whatweb, katana, ffuf |
| Web App Testing | OWASP ZAP, Burp Suite Community, DVWA, gobuster |
| Traffic Interception & MITM | Wireshark/tshark, arpspoof, Ettercap |
| Anonymity & Dark Web | Tor, proxychains, Tor Browser, onion services |
| Social Engineering & Phishing | SEToolkit, Storm-Breaker, ngrok, emkei.cz fake-mailer, mail header analysers |
| Email Authentication Analysis | SPF, DKIM, DMARC |
| SIEM & Monitoring | Wazuh (FIM, SCA, log correlation) |
| Active Directory Pentesting | NetExec (nxc), ldapsearch, Impacket (GetNPUsers, GetUserSPNs), John the Ripper, BloodHound (Cypher queries) |
| Network Utilities | telnet, ftp, ssh |
| Programming | Python 3 |
| Virtualization | VMware |
| Security Research | CVE, CWE, CVSS, NVD, MITRE ATT&CK, OWASP WSTG |
| Documentation | Markdown, Git, GitHub |

---

## Responsible Use & Disclaimer

All exercises are performed for educational purposes in authorized, isolated lab environments (intentionally vulnerable machines or VMs I own), under written course authorization. Google dorking exercises target only publicly indexed information and exploit nothing. Nothing here may be used against systems without explicit permission.

---

*Learning through practice. Building through projects. Improving through documentation.*
