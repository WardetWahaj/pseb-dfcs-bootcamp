# Countermeasures Brief — Social Engineering, Phishing & SIEM

**For each technique demonstrated in A1–A4: the control that would have prevented or detected it, and the honest, practical reason organisations commonly do not deploy that control.**

## Credential harvesting page (A1)

**Likely control:** Browser / Secure-Web-Gateway URL reputation filtering (Safe Browsing / SmartScreen) combined with enforced phishing-resistant MFA on the real account.

**The honest reason it is not deployed:** Enterprise web-proxy / URL-filtering licensing and centrally managed browser policy cost money and administrative effort to maintain, and phishing-resistant MFA (hardware keys / FIDO2) adds user friction and support-desk overhead, so many smaller organisations stay on free, default browser settings and password-only or SMS-based MFA instead.

## Location tracking link (A2)

**Likely control:** Disabling or tightly scoping the browser Geolocation permission by policy, blocking outbound access to unmanaged tunnelling domains (e.g. `*.ngrok-free.dev`), and user awareness training on permission prompts.

**The honest reason it is not deployed:** Tunnelling services like ngrok are also used legitimately by developers and support staff, so a blanket network block breaks real business workflows; permission prompts are deliberately left as an end-user decision by browser vendors, and awareness training is inconsistently enforced and quickly forgotten, so the human control largely does not hold up in practice.

## Spoofed email (A3)

**Likely control:** Publishing and enforcing DMARC with `p=quarantine` or `p=reject` (aligned SPF/DKIM) on the organisation's own sending domain.

**The honest reason it is not deployed:** Moving DMARC to an enforcing policy first requires inventorying and re-authorising every legitimate sending service (marketing platforms, CRM, helpdesk tools, etc.), and a mistake can silently break real mail delivery; that discovery work is time-consuming, so most organisations leave the policy at `p=none` (monitor-only) indefinitely rather than risk an outage.

## Undetected intrusion (A4)

**Likely control:** Driving the CIS/SCA hardening score toward 100% (closing items like password history/age/length) and tuning SIEM correlation rules so FIM and login anomalies are actively alerted on, not just logged.

**The honest reason it is not deployed:** Remediating hundreds of CIS benchmark settings (304 failing here) across an entire fleet conflicts with legacy application compatibility and requires dedicated staff time and change-management cycles, so hardening and alert-tuning work is routinely deprioritised in favour of day-to-day operational tasks.

---

The single control worth prioritising first is **denying execution in any folder a web application can write to** (upload directories) combined with **enforcing DMARC on the organisation's own domain** — both are one-time configuration changes rather than ongoing operational overhead, and both close off the delivery and execution ends of this chain at once.
