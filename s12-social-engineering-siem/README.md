<!--
  ⚠️ MERGE REQUIRED — READ THIS FIRST
  This root README was generated without the full text of your real root
  README.md (only the folder listing was visible: s01-foundations,
  s06-scanning, s07-update, s08-client-side-update, s09-update,
  s10-upload-exploitation, s11-session-interception). It therefore repeats
  placeholder rows for S01/S06–S11 instead of your real descriptions for
  them. Do ONE of the following:
    (A) Paste just the new S12 table row and the "S12" section below into
        your REAL root README, under your existing S11 entry — OR —
    (B) Send me your current root README.md and I'll merge the S12 row in
        for you, in place, with nothing else touched.
  Do not overwrite your real root README with this file as-is, or you will
  lose the real S01/S06–S11 descriptions.
-->

# PSEB · DFCS Bootcamp — Practical Portfolio

**Digital Forensics & Cyber Security Bootcamp · PSEB Bootcamp · Cohort PSEB-CYBER-ISB-02**

![Bootcamp](https://img.shields.io/badge/Bootcamp-DFCS-1F4E79)
![Cohort](https://img.shields.io/badge/Cohort-PSEB--CYBER--ISB--02-2E74B5)
![Focus](https://img.shields.io/badge/Focus-Social%20Engineering%20%26%20SIEM-7B2D26)

A session-by-session record of the hands-on labs completed during the bootcamp. Each session has its own folder with a README and evidence screenshots.

## Training Progress

| Session | Topic | Key Skills | Status | Link |
|---------|-------|-----------|--------|------|
| **S01** | Foundations | _`[placeholder — fill from your real root README]`_ | ![Done](https://img.shields.io/badge/status-complete-brightgreen) | [View](./s01-foundations/) |
| **S06** | Scanning | _`[placeholder — fill from your real root README]`_ | ![Done](https://img.shields.io/badge/status-complete-brightgreen) | [View](./s06-scanning/) |
| **S07** | Update | _`[placeholder — fill from your real root README]`_ | ![Done](https://img.shields.io/badge/status-complete-brightgreen) | [View](./s07-update/) |
| **S08** | Client-Side Update | _`[placeholder — fill from your real root README]`_ | ![Done](https://img.shields.io/badge/status-complete-brightgreen) | [View](./s08-client-side-update/) |
| **S09** | Update | _`[placeholder — fill from your real root README]`_ | ![Done](https://img.shields.io/badge/status-complete-brightgreen) | [View](./s09-update/) |
| **S10** | Recon Workflow & File Upload Exploitation | Recon methodology, subdomain enum, DVWA upload bypass (Low/Medium/High), CVSS/CWE reporting | ![Done](https://img.shields.io/badge/status-complete-brightgreen) | [View](./s10-upload-exploitation/) |
| **S11** | Session Interception | _`[placeholder — fill from your real root README]`_ | ![Done](https://img.shields.io/badge/status-complete-brightgreen) | [View](./s11-session-interception/) |
| **S12** | Social Engineering, Phishing, Location Tracking, Email Spoofing & SIEM | SEToolkit credential harvesting, Storm-Breaker geolocation, SMTP spoofing via emkei.cz, SPF/DKIM/DMARC analysis, Wazuh FIM & SCA, log correlation | ![Done](https://img.shields.io/badge/status-complete-brightgreen) | [View](./s12-social-engineering-siem/README.md) |

## Completed Practical Work

<!-- keep your earlier session summaries (S01, S06–S11) above this line -->

### S12 — Social Engineering, Phishing, Location Tracking, Email Spoofing & SIEM

Cloned Google's sign-in page with SEToolkit's Credential Harvester and captured a live submission (`Email=admin`, `Passwd=4dm1n@123`), then explained the one cue (the `127.0.0.1` address bar) that gave the clone away. Chained ngrok with Storm-Breaker to turn a denied-geolocation lure into an IP-based location resolution, contrasting that against true GPS-grade accuracy. Spoofed a `sentinel.com` sender through a public fake-mailer, walked through the expected SPF/DKIM/DMARC outcomes, and showed why Return-Path — not the display name — is the reliable defender signal. Stood up Wazuh, captured FIM alerts for a file's full add/modify/delete lifecycle (rules 554/550/553), pulled a CIS benchmark SCA score of 27%, and wrote the correlation logic that would turn a phishing email and a new-country login into one composite high-severity alert. Closed with a countermeasures brief that pairs each finding with the control that stops it and the honest reason organisations usually don't deploy that control. → [`s12-social-engineering-siem/`](./s12-social-engineering-siem/README.md)
