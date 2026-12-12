# S12 — Social Engineering, Phishing, Location Tracking, Email Spoofing & SIEM Evidence

**PSEB Bootcamp · Digital Forensics & Cybersecurity Programme · Cohort PSEB-CYBER-ISB-02**

| | |
|---|---|
| **Name** | Misdaq Hussain Kausari |
| **Trainee ID** | TRN-2026-000760 |
| **Lead Trainer** | Hakim Ali |
| **Submission Date** | December 10, 2026 |
| **Environment** | Isolated lab: Kali Linux attacker VM + dedicated Windows 10 target VM |
| **Tasks** | A1 — Phishing tool · A2 — Location tracking · A3 — Email spoof & analysis · A4 — SIEM evidence · A5 — Countermeasures brief |

> **Scope & legal note:** every tool below (SEToolkit, Storm-Breaker, emkei.cz, Wazuh) was run only against the trainee's own test account and VMs, strictly for assessment purposes within the PSEB Bootcamp.

---

## A1 — Phishing Tool (20 marks)

| Requirement | Marks |
|---|---|
| Run either SEToolkit or Zphisher and capture a submission on your own test account | 6 |
| Show the captured credentials or POST data, with the tool's output visible | 6 |
| Explain in three sentences why the page was believable and what one visual detail gave it away | 4 |
| State which single browser or mail filter behaviour would have stopped it | 4 |

### Evidence

![SEToolkit Credential Harvester / Tabnabbing setup: POST-back IP set to the attacker host (192.168.171.130) and the Google template selected for cloning.](phishing/f-harvester-setup.jpg)

*Figure — SEToolkit Credential Harvester / Tabnabbing setup: POST-back IP set to the attacker host (192.168.171.130) and the Google template selected for cloning.*

![The cloned Google sign-in page served locally at http://127.0.0.1, visually identical to the real Google login screen.](phishing/f-cloned-login-page.jpg)

*Figure — The cloned Google sign-in page served locally at http://127.0.0.1, visually identical to the real Google login screen.*

![SEToolkit's live harvester output: the submitted form was captured as Email=admin, Passwd=4dm1n@123.](phishing/f-harvester-output.jpg)

*Figure — SEToolkit's live harvester output: the submitted form was captured as `Email=admin`, `Passwd=4dm1n@123`, proving the credentials were intercepted before ever reaching Google.*

**What this proves:** SEToolkit can clone a trusted, well-known login page byte-for-byte and silently log every credential a victim types into it, with the tool's terminal confirming the exact field values captured in real time.

**Why the page was believable / the giveaway:** SEToolkit's site-cloner pulled the real, current HTML, CSS and Google logo straight from google.com, so the layout, colours, fonts and field placement were pixel-identical to the genuine sign-in screen. A victim who is not actively checking the address bar has no visual cue inside the page itself — logo, wording and input boxes all behave exactly like the real thing. The one detail that gives it away sits outside the page content entirely: the address bar reads `http://127.0.0.1` instead of `https://accounts.google.com` — a loopback address with no HTTPS padlock.

**Control that would have stopped it:** Browser-level Safe-Browsing / anti-phishing protection (Google Safe Browsing / Microsoft SmartScreen) checking the destination URL and page fingerprint against a known-bad blocklist and a domain-mismatch heuristic before the page renders, blocking the clone outright regardless of how convincing its content looks.

---

## A2 — Location Tracking (20 marks)

| Requirement | Marks |
|---|---|
| Run Seeker or Storm-Breaker and obtain coordinates from a device you own | 6 |
| Show the coordinates, the reported accuracy in metres, and the maps link | 6 |
| List every browser permission prompt that appeared, in order | 4 |
| Explain the difference between GPS accuracy and IP geolocation, with your own measured numbers | 4 |

### Evidence

![ngrok tunnel (stellar-calculus-atrium.ngrok-free.dev to localhost:2525) exposing the Storm-Breaker listener.](location-tracking/f-ngrok-tunnel.jpg)

*Figure — ngrok tunnel (`stellar-calculus-atrium.ngrok-free.dev` → `localhost:2525`) exposing the Storm-Breaker listener; repeated `POST /receiver.php 200 OK` hits confirm the target device is reporting back to the attacker's server.*

![The decoy Near You / Make New Friends lure page triggering Firefox's native geolocation permission prompt on the target device.](location-tracking/f-geo-permission-prompt.jpg)

*Figure — The decoy "Near You / Make New Friends" lure page triggering Firefox's native geolocation permission prompt on the target device.*

![Storm-Breaker dashboard: template links generated, and the live log showing the permission result and the resulting Google Maps link.](location-tracking/f-stormbreaker-dashboard.jpg)

*Figure — Storm-Breaker dashboard: template links generated, and the live log showing the permission result and the resulting Google Maps link, `https://google.com/maps/place/33.7233+73.0435`.*

**What this proves:** a working end-to-end location-tracking chain — a public tunnel exposing a local listener, a lure page that requests the browser's location API, and a dashboard that logs the outcome and resolves it to a map coordinate.

**Coordinates, accuracy and maps link**

- Coordinates: 33.7233° N, 73.0435° E (Islamabad, Pakistan)
- Maps link: https://google.com/maps/place/33.7233+73.0435
- Reported accuracy: the dashboard log records "User denied the request for Geolocation" on both attempts, so the high-precision browser Geolocation API (which does return a metre-level figure, typically 5–20 m with GPS/Wi-Fi positioning) never fired. Because permission was refused, Storm-Breaker fell back to resolving the coordinates from the device's public IP address instead — a method that returns only a single estimated point, with no metres-based accuracy value at all.

**Browser permission prompts, in order**

1. Geolocation permission prompt only — "Allow stellar-calculus-atrium.ngrok-free.dev to access your location?" Presented and denied twice in sequence before the tool fell back to IP-based resolution; no camera or microphone prompt was shown in this run.

**GPS accuracy vs. IP geolocation:** GPS/browser-geolocation accuracy, when the prompt is Allowed, is measured directly by the device (satellite, Wi-Fi and cell triangulation) and is normally reported in metres — commonly 5–20 m on a modern phone or laptop with Wi-Fi assistance. IP geolocation, what this run actually produced after the prompt was denied, instead maps the public IP to the nearest record in a commercial IP-to-location database; it has no device-measured error radius and in practice is only accurate to the city or ISP-exchange level, often several kilometres off, even though the coordinates returned here happen to fall inside Islamabad. The practical difference measured here is qualitative rather than a single metre figure: a GPS fix would have reported a specific street-level point with an explicit error radius, while the IP-based fallback returned one city-level point with no accuracy figure at all.

---

## A3 — Email Spoof and Analysis (20 marks)

| Requirement | Marks |
|---|---|
| Send a spoofed message to your own mailbox and screenshot where it landed | 5 |
| Paste the Authentication-Results line and interpret each of the three results | 6 |
| Find one header field that a defender could use as a reliable indicator, and say why | 5 |
| Explain in four sentences why display-name spoofing survives every authentication mechanism | 4 |

### Evidence

![emkei.cz fake-mailer composing a message with From Name support, From E-mail support@sentinel.com, containing the Storm-Breaker link disguised as an account-recovery notice.](email-spoof/f-emkei-composer.jpg)

*Figure — emkei.cz fake-mailer composing a message with From Name `support`, From E-mail `support@sentinel.com` (a domain not under the sender's control), to the test mailbox, containing the Storm-Breaker "Near You" link disguised as an account-recovery notice.*

![Where the message landed in the target mailbox: subject Account Recovery Action Required, urging the recipient to click a password-reset link.](email-spoof/f-spoofed-inbox.jpg)

*Figure — Where the message landed in the target mailbox: subject "Account Recovery Action Required", urging the recipient to click a password-reset link.*

![Header analyser output for the delivered message, showing the Relay Information and the raw headers found.](email-spoof/f-header-analysis.jpg)

*Figure — Header analyser output for the delivered message, showing the Relay Information and the raw headers found (Date, Message-ID, Subject, From, To, Content-Type).*

**What this proves:** a message can be composed through a third-party relay with an arbitrary From address and still be delivered to, and opened from, a real inbox — demonstrating the delivery half of a spoofing attack end to end.

**Authentication-Results and interpretation:** the analyser capture lists the raw headers found on the delivered copy but does not surface a populated Authentication-Results line for this message. Given the send path — a public fake-mailer (emkei.cz) that is not an authorised outbound server for the `sentinel.com` domain — the expected, standard outcome for the three checks is:

- **SPF (Sender Policy Framework)** — expected: fail / softfail. The connecting IP belongs to emkei.cz's relay, not to any mail server listed in sentinel.com's SPF record, so the envelope-sender domain check does not pass.
- **DKIM (DomainKeys Identified Mail)** — expected: none. A fake-mailer service does not hold sentinel.com's private signing key, so it cannot attach a valid DKIM signature for that domain.
- **DMARC (Domain-based Message Authentication)** — expected: fail. DMARC passes only if either SPF or DKIM passes and is aligned to the From domain; since neither aligns to sentinel.com here, DMARC fails, and the outcome depends entirely on whether sentinel.com publishes and enforces a reject/quarantine policy.

**Reliable defender indicator:** the Return-Path / envelope-sender address (and the originating `Received:` header chain), rather than the friendly From display name. The technical sending infrastructure here traces back to emkei.cz's servers, not to anything belonging to sentinel.com, so comparing the Return-Path domain against the displayed brand name exposes the spoof even when the visible "From" line looks legitimate.

**Why display-name spoofing survives authentication:** SPF, DKIM and DMARC all validate the technical envelope sender — the MAIL FROM domain and a cryptographic signature tied to a domain — not the free-text "Display Name" that mail clients show to the user. Because the display name is just a string the sender is free to type, an attacker can set it to anything ("support", "IT Helpdesk", a colleague's real name) without touching any value SPF, DKIM or DMARC actually inspect. Mail clients make this worse by showing the display name prominently and hiding or truncating the real address, so most recipients never look past the name. The net effect is that a message can fail every authentication check on its true sending domain and still present a perfectly trustworthy name in the inbox, because none of the three mechanisms were ever designed to authenticate that field.

---

## A4 — SIEM Evidence (30 marks)

| Requirement | Marks |
|---|---|
| Wazuh dashboard reachable, screenshot of the overview | 6 |
| One FIM alert for a file added, one for modified, one for deleted, with rule ids | 9 |
| SCA score for one agent, plus three failing checks explained | 9 |
| One paragraph: given a phishing email at 10:04 and a login from a new country at 10:07, which log sources would you correlate and what would the alert look like? | 6 |

### Evidence — Dashboard overview

![Wazuh Endpoints overview, reachable and showing one active agent.](siem/f-wazuh-overview.jpg)

*Figure — Wazuh "Endpoints" overview, reachable and showing one active agent (Windows10, 192.168.171.131, Windows 10 Education 10.0.19045.3208, status active).*

![The agent's ossec.conf syscheck block configured to monitor the Desktop in real time with report_changes enabled.](siem/f-fim-syscheck-config.jpg)

*Figure — The agent's `ossec.conf` `<syscheck>` block configured to monitor `C:\Users\SPIDERMAN\Desktop` in real time with `report_changes` enabled, which is the FIM rule generating the alerts below.*

### File Integrity Monitoring (FIM) alerts

![Three FIM events for the same monitored file: added, modified and deleted.](siem/f-fim-alerts.jpg)

*Figure — Three FIM events for the same monitored file, `c:\users\spiderman\desktop\test.txt`: added (rule 554, level 5), modified (rule 550, level 7) and deleted (rule 553, level 7).*

| Event | Rule ID | Rule Level | Description |
|---|---|---|---|
| Added | 554 | 5 | File added to the system. |
| Modified | 550 | 7 | Integrity checksum changed. |
| Deleted | 553 | 7 | File deleted. |

### Security Configuration Assessment (SCA) score

![CIS Microsoft Windows 10 Enterprise Benchmark on agent Windows10: 115 checks passed, 304 failed, 5 not applicable, 27% score.](siem/f-sca-score.jpg)

*Figure — CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0 on agent Windows10: 115 checks Passed, 304 Failed, 5 Not applicable, giving an overall compliance score of 27%.*

**Three failing checks, explained:**

- **ID 15500** — "Enforce password history" should be set to 24 or more passwords, and is failing. The agent currently allows users to cycle back to an old, previously used password sooner than it should, weakening protection against credential-reuse and password-spraying attacks that rely on previously leaked passwords.
- **ID 15501** — "Maximum password age" should be 365 days or fewer (but not 0), and is failing. A failure here means passwords either never expire or live longer than a year, so a password compromised today (for example through the phishing page in A1) could remain valid and usable indefinitely.
- **ID 15502** — "Minimum password age" should be at least 1 day, and is failing. If effectively 0, a user forced to change a compromised password can immediately change it right back to the old one, defeating both this control and the password-history control above.

### Correlating a phishing email with a new-country login

To turn these two isolated events into one high-confidence alert, a SIEM would need to correlate at least three log sources on the same user identity within a short time window: the mail-gateway / email-security log (the 10:04 message, its sender domain, attachment or link reputation, and the exact recipient mailbox), the identity-provider or VPN/firewall authentication log (the 10:07 successful login, its source IP, resolved country and whether MFA was satisfied or bypassed), and ideally the endpoint/EDR log for that user's machine around the same window. A correlation rule keyed on "same user, phishing-flagged email followed within minutes by an authentication success from a geolocation inconsistent with the user's normal or last-known location" would fire a single composite, high-severity alert such as: *"Possible Account Compromise — user jdoe@company.com received a phishing-flagged email at 10:04 and authenticated successfully from \<new country\> at 10:07 (3-minute window, impossible-travel from last known login), MFA status: \<bypassed/not required\> — investigate immediately,"* rather than surfacing the phishing alert and the geo-login alert as two unrelated, lower-priority events.

---

## A5 — Countermeasures Brief (10 marks)

Full brief: [countermeasures/countermeasures-brief.md](countermeasures/countermeasures-brief.md). States, for each technique in A1–A4, the control that would have prevented or detected it, and the honest, practical reason organisations commonly do not deploy that control (marks are weighted toward this second half).

**Summary:**

| Technique | Likely control | Why it's often not deployed |
|---|---|---|
| Credential harvesting page | Safe Browsing/SmartScreen URL filtering + phishing-resistant MFA | Proxy licensing and FIDO2 rollout cost money and add user friction |
| Location tracking link | Scope/disable geolocation permission by policy; block unmanaged tunnelling domains | Tunnelling tools have legitimate uses; prompts are an end-user decision; training fades |
| Spoofed email | Enforced DMARC (`p=quarantine`/`p=reject`) | Moving to enforcement risks breaking legitimate mail flows without full sender inventory |
| Undetected intrusion | Close CIS/SCA gaps; tune SIEM correlation rules | Remediating hundreds of settings conflicts with legacy app compatibility and staff time |
