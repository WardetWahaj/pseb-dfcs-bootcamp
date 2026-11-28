# S11 — Session Interception, Man-in-the-Middle, Anonymity and the Dark Web

**Author:** Raja Wardet Wahaj (Wolf)
**Program:** DFCS Bootcamp, Atomcamp (Cohort 2) — PSEB BootCamp, Assignment No. 8
**Environment:** Victim `192.168.171.129` (Metasploitable 2) / Attacker Kali Linux `192.168.171.130`; gateway `192.168.171.2`
**Date of submission:** 28 November 2026

Full write-up: `Assignment_8_Wardet_PSEB-format.pdf` (add it to this folder).

**Scope & ethics:** all activity below was performed inside an isolated personal lab (host-only/NAT segment) against machines I own. No third-party network was touched. No live session cookie and no real public IP are reproduced in this document — those values are masked or shown as placeholders.

---

## Task 1 — Session Interception Report

**Client question:** what could an attacker sitting on the office LAN see and do, and how is it fixed?

### Part A — Capture and Filter

**A.1 — Capture of at least 300 frames**

A capture filter (BPF) is applied by libpcap before frames are written to disk, so it limits what is ever recorded; a display filter only hides already-captured frames.

```bash
# capture only traffic to/from the victim, write 300+ frames, then stop
sudo tshark -i eth0 -f "host 192.168.171.129" -c 400 -w office.pcap

# verify the frame count actually captured
tshark -r office.pcap | wc -l
```

![Wireshark live capture reaching frame 300](figures/f01-wireshark-300-frames.png)
![capinfos — 302 packets, meeting the ≥300 requirement](figures/f02-capinfos-302-packets.png)

Capture filter used: `host 192.168.171.129` — a BPF primitive matching any frame whose source OR destination IP is the victim, discarding unrelated broadcast/switch chatter at capture time.

**A.2 — Display filters and frame counts**

```bash
tshark -r office.pcap -Y "ip.addr == 192.168.171.129" | wc -l
tshark -r office.pcap -Y "ip.src == 192.168.171.129" | wc -l
tshark -r office.pcap -Y "http.request" | wc -l
```

![ip.addr == 192.168.171.129 — bidirectional traffic](figures/f03-display-filter-ip-addr.png)
![ip.src == 192.168.171.129 — only frames the target sent](figures/f04-display-filter-ip-src.png)
![http.request — request frames only, no responses](figures/f05-display-filter-http-request.png)

Why the counts differ: `ip.addr == X` is true when X is the source OR destination, so it returns the full bidirectional conversation. `ip.src == X` restricts to frames the target originated, so its count is always smaller. `http.request` matches only frames carrying a request line, excluding server responses that `http` alone would include.

**A.3 — The range-filter trap**

Fields like `ip.addr` and `tcp.port` match if EITHER endpoint satisfies the condition, so negating the obvious way over-matches.

```
// WRONG — over-matches, keeps frames that still involve the target
... ip.addr != 192.168.171.129

// CORRECT — wrap the equality in a logical NOT
... !(ip.addr == 192.168.171.129)
```

![Wrong form still returns frames involving the target](figures/f06-filter-wrong-ip-addr-neq.png)
![Correct form excludes every frame involving the target](figures/f07-filter-correct-not-ip-addr.png)

Why the wrong form over-matches: `ip.addr` is a multi-valued field — each packet carries a source and a destination and the engine tests both. `ip.addr != .129` passes if at least one of the two addresses is not `.129`, so a packet from `.130` to `.129` still matches because `.130` is not `.129`. Wrapping the equality in a NOT forces Wireshark to exclude any frame where either address is `.129`.

### Part B — What the Attacker Sees

**B.1 — Extract a username and password from the HTTP capture**

The login is a plain-HTTP form POST, so the credentials sit in the request body in clear text.

```bash
tshark -r office.pcap -Y 'frame.number == 6' -V
```

![Full packet dissection of the login POST](figures/f08-tshark-V-login-post.png)
![Form fields: username=admin, password=password, Login=Login](figures/f09-form-fields-admin-password.png)

What this proves: any attacker who can observe the segment reads office credentials with a single command, because the login is not carried over TLS.

**B.2 — Extract the session cookie and reuse it with curl**

```bash
curl -b "PHPSESSID=<value>" http://192.168.171.129/dvwa/index.php
```

![Replayed cookie returns the authenticated DVWA welcome page](figures/f10-curl-cookie-replay-dvwa.png)

What this proves: possession of the session ID alone is sufficient for access; the password is irrelevant once the cookie is captured, for as long as the session stays active.

**B.3 — Cookie-flag assessment**

![Cookie header — no Secure, HttpOnly or SameSite attribute](figures/f11-cookie-header-no-flags.png)

| Missing flag | Attack it enables | Why |
|---|---|---|
| Secure | Network eavesdropping (session sniff) | Without it the cookie is transmitted over plain HTTP, readable by anyone passively sniffing the segment (the capture in B.2). `Secure` forces the cookie onto HTTPS only. |
| HttpOnly | Cross-site scripting (XSS) cookie theft | Without it the cookie is readable from JavaScript via `document.cookie`, so any XSS flaw lets injected script exfiltrate the session. `HttpOnly` hides the cookie from scripts. |
| SameSite | Cross-site request forgery (CSRF) | Defaults to None/unset here. Without it the browser attaches the cookie to cross-origin requests, so a malicious page makes the victim's browser perform authenticated actions. `SameSite=Lax/Strict` blocks this. |

Caveat: `Secure` and `HttpOnly` protect the cookie in transit and from script theft, but neither stops reuse once the value is already captured in clear text — only moving the whole session to HTTPS removes the sniffing exposure in B.1/B.2.

### Part C — Man in the Middle

**C.1 — Working ARP-poisoning MITM**

ARP has no authentication: a host believes the most recent ARP reply it receives. The attacker forges two streams of replies so both victim and gateway send traffic through the attacker.

```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo arpspoof -i eth0 -t 192.168.171.129 192.168.171.2
sudo arpspoof -i eth0 -t 192.168.171.2 192.168.171.129
sudo tshark -i eth0 -f "host 192.168.171.129 and not arp" -w mitm.pcap
```

![ip a on the attacker — real interface address and MAC](figures/f12-kali-attacker-ip-a.png)
![ipconfig on the victim — IPv4 and default gateway](figures/f13-victim-ipconfig.png)
![Ettercap host list — Group 1 = victim, Group 2 = gateway](figures/f14-ettercap-host-groups.png)
![arp -a on the victim — gateway IP now maps to attacker's MAC](figures/f15-victim-arp-a-poisoned.png)
![arp -a on the attacker — real MAC mappings before poisoning](figures/f16-attacker-arp-a-real.png)

**C.2 — Why ip_forward is required, and the victim's view when it is off**

With poisoning active, the victim sends all off-subnet traffic to the attacker instead of the gateway. `net.ipv4.ip_forward=1` tells the kernel to forward packets not addressed to itself toward their real destination, so browsing still works and the interception is transparent. With `ip_forward = 0` the attacker receives the victim's packets but silently drops them — pages stop loading, turning a stealthy MITM into an obvious denial-of-service.

![ip_forward = 0 — forwarding disabled, victim black-holed](figures/f17-ip-forward-0-disabled.png)
![ip_forward = 1 — forwarding enabled, attack stays invisible](figures/f18-ip-forward-1-enabled.png)

**C.3 — Three controls for the client, in deployment order**

| # | Control | What it stops | What it does not stop |
|---|---|---|---|
| 1 | DHCP Snooping + Dynamic ARP Inspection (DAI) on access switches | The ARP spoofing in C.1 at the switch — DHCP snooping builds a trusted IP-MAC-port table and DAI drops ARP replies that disagree with it | Attacks on unmanaged switches/segments without DAI, or a rogue host that owns a legitimate DHCP lease |
| 2 | Encrypt the session end-to-end — HTTPS everywhere with HSTS (and a VPN for remote users) | The credential and cookie theft in B.1/B.2, and reading of intercepted traffic even if a MITM succeeds, because the attacker only sees ciphertext | The MITM/relay itself, traffic-metadata exposure, or a user who clicks through a certificate warning |
| 3 | Harden application cookies and segment the network — Secure, HttpOnly, SameSite + port security and client isolation | Cookie theft via script (HttpOnly) and over-HTTP transit (Secure), CSRF (SameSite), and limits an attacker's reach to other clients | Interception of a session still carried over plain HTTP, or an attacker already positioned with a captured plaintext cookie |

---

## Task 2 — Anonymity and the Dark Web

All five parts run on the same Kali machine, in order: from the host's plain public IP, through routing traffic over Tor and checking where that routing can leak, to standing up and validating a Tor onion service of its own.

### Part 1 — Your IP (three ways)

```bash
curl -s https://api.ipify.org ; echo
curl -s https://ipinfo.io/json
# browserleaks.com/ip -> open in browser
```

![curl api.ipify.org — bare public IP, no context](figures/f19-curl-ipify-bare-ip.png)
![curl ipinfo.io/json — IP enriched with city, ASN, timezone](figures/f20-curl-ipinfo-json.png)
![browserleaks.com/ip — IPv6/WebRTC/DNS leak tests + fingerprint](figures/f21-browserleaks-ip-tests.png)

The difference: all three return the same identity — `ipify` gives only the raw address, while `ipinfo` and `browserleaks` resolve it against a geo/ASN database to add city, ISP and timezone, and `browserleaks` goes further by actively testing for IPv6/WebRTC/DNS leaks and fingerprinting the OS from the TCP/IP stack.

### Part 2 — Tor service

The Tor daemon opens a local SOCKS proxy on `127.0.0.1:9050`. Traffic sent through it is relayed across three Tor nodes and leaves from an exit relay, so the destination sees the exit's IP, not the host's.

```bash
sudo systemctl start tor
sudo ss -tlnp | grep 9050
curl -s https://api.ipify.org ; echo                              # direct
curl -s --socks5-hostname 127.0.0.1:9050 https://api.ipify.org    # via Tor
```

![Tor started — 127.0.0.1:9050 in LISTEN state](figures/f22-tor-ss-9050-listen.png)
![curl direct — real ISP-assigned public IP](figures/f23-curl-direct-real-ip.png)
![Same request via Tor — exit relay's IP instead](figures/f24-curl-via-tor-exit-ip.png)
![Direct vs. Tor's three-hop circuit (guard → middle → exit)](figures/f25-direct-vs-tor-diagram.png)

Why the two differ: the direct request leaves over the host's normal path, so the site sees its real address. The second is handed to Tor's SOCKS5 proxy, which builds an encrypted three-hop circuit before the request reaches the destination, so the site only ever sees the exit relay. `--socks5-hostname` also makes Tor resolve DNS at the exit, avoiding a hostname leak to the host's resolver.

### Part 3 — Tor leak

`proxychains` hooks the libc `connect()` call of a program and redirects it through Tor. This works for normal TCP tools but not for anything that builds its own raw packets.

```bash
proxychains4 curl -s https://api.ipify.org ; echo
proxychains4 nmap -sS scanme.nmap.org   # SYN scan -> leaks
proxychains4 nmap -sT scanme.nmap.org   # connect scan -> tunnelled
```

![proxychains4 curl — a fresh Tor exit IP](figures/f26-proxychains-curl-exit-ip.png)
![proxychains4 nmap -sS — real-time RTT, the tell it never touched Tor](figures/f27-proxychains-nmap-sS-leaks.png)
![proxychains4 nmap -sT — ~22s runtime, the signature of a scan genuinely through Tor](figures/f28-proxychains-nmap-sT-tunnelled.png)
![Why -sT is tunnelled by proxychains while -sS leaks](figures/f29-sS-vs-sT-explanation.png)

Which scan actually went through Tor: only `-sT`. `proxychains` intercepts the standard `connect()` call via an LD_PRELOAD hook and redirects it to the SOCKS proxy — exactly what `-sT` uses. `-sS` needs root to craft raw IP/TCP packets itself, bypassing `connect()` entirely, so `proxychains` has nothing to intercept and those SYN packets go out over the host's real interface, outside the Tor circuit.

### Part 4 — Onion service

A v3 single onion service built from scratch, serving a local page, proven three ways: the local server responds, the generated `.onion` hostname is a valid 56-character v3 address, and that address loads in Tor Browser.

```bash
python3 -m http.server 8090 --bind 127.0.0.1

# /etc/tor/torrc:
# HiddenServiceDir /var/lib/tor/testnet/
# HiddenServicePort 80 127.0.0.1:8090
```

![python3 http.server 8090 — local server up, logging a request](figures/f30-http-server-8090.png)
![curl -I 127.0.0.1:8090 → 200 OK — local page live (Proof 1)](figures/f31-curl-local-8090-200ok.png)
![torrc configured — HiddenServiceDir and HiddenServicePort](figures/f32-torrc-hiddenservice-config.png)
![Directory owned by debian-tor, 700 perms, --verify-config valid](figures/f33-dir-perms-700-verify-config.png)
![sudo service tor start/status — service started successfully](figures/f34-tor-service-start-status.png)
![cat hostname — generated v3 onion address, 56 chars (Proof 2)](figures/f35-onion-hostname-56char.png)
![.onion address loaded in Tor Browser (Proof 3)](figures/f36-onion-tor-browser.png)

### Part 5 — Verify-config (the trap)

`tor --verify-config` parses the configuration and checks the `HiddenServiceDir` permissions under the identity that runs it. Tor runs the daemon as the unprivileged `debian-tor` user, which owns `/var/lib/tor` with strict permissions.

```bash
sudo -u root       tor --verify-config -f /etc/tor/torrc
sudo -u debian-tor tor --verify-config -f /etc/tor/torrc
```

![As root — fails: permissions on directory are too permissive](figures/f37-verify-config-as-root-fails.png)
![As debian-tor — succeeds: Configuration was valid](figures/f38-verify-config-as-debiantor-ok.png)

Why one fails: Tor checks that the `HiddenServiceDir` is owned by — and only accessible to — the exact user the daemon runs as (`debian-tor`). Invoked as root, Tor sees a directory it does not own from root's perspective and treats the mismatch as "too permissive", refusing the config. Invoked as `debian-tor`, the owner, the same check passes. The trap is assuming root is always the most trusted way to validate — here Tor deliberately refuses it.

---

## Summary

Task 1 shows that on an unencrypted office segment an on-path attacker reads credentials, replays sessions, and transparently relays traffic via ARP poisoning — all defeated in layers by switch-side DAI, end-to-end HTTPS, and hardened cookies. Task 2 shows that anonymity tooling is only as strong as the layer it hooks: `--socks5-hostname` and `connect()`-based tools are routed through Tor, while raw-packet scans and a root-run daemon leak or fail. All work was performed in an isolated personal lab against systems I own.

---

## References

- Wireshark / tshark documentation — https://www.wireshark.org/docs/
- OWASP, Session Hijacking — https://owasp.org/www-community/attacks/Session_hijacking_attack
- OWASP, Cookie security attributes (Secure, HttpOnly, SameSite) — https://owasp.org/www-community/controls/SecureCookieAttribute
- Cisco, Dynamic ARP Inspection and DHCP Snooping — https://www.cisco.com/c/en/us/support/docs/ip/address-resolution-protocol-arp/13997-5.html
- The Tor Project, Tor Hidden/Onion Services — https://community.torproject.org/onion-services/
- proxychains-ng — https://github.com/rofl0r/proxychains-ng
- Nmap, Scan types (-sS vs -sT) — https://nmap.org/book/scan-methods.html
