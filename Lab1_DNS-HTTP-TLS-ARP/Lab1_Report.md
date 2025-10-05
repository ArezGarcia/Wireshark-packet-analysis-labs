# Lab 1 — DNS / HTTP / TLS / ARP Packet Analysis (macOS + Wireshark)

**Author:** Arez Garcia  
**Tooling:** Wireshark 4.x on macOS (interface `en0`)  
**Objective:** Capture and analyze DNS, HTTP, TLS, and ARP traffic; identify potential attack vectors; communicate findings in analyst + business language.

---

## 1️⃣ Environment & Steps
- Start Wireshark → select Wi‑Fi `en0` → Start capture.  
- Generate traffic: 
  - `http://example.com` (HTTP)  
  - `https://example.com` or `https://google.com` (TLS)  
  - `dig example.com` and `ping example.com` (DNS/ICMP)  
- Apply filters: `dns`, `http`, `tls`, `arp`.  
- Save capture as `Arez_Lab1.pcapng`.

---

## 2️⃣ Evidence (Screenshots)
- ![](screenshots/Arez_Lab1_DNS.png)
- ![](screenshots/Arez_Lab1_HTTP.png)
- ![](screenshots/Arez_Lab1_TLS.png)
- ![](screenshots/Arez_Lab1_ARP.png)

---

## 3️⃣ Detailed DNS Packet Analysis — Packet #216 (slack.com)

| Field | Value |  
|:--|:--|  
| Source IP | 192.168.4.86 (Mac) |  
| Destination IP | 74.40.74.40 (DNS resolver) |  
| Transport | UDP (SrcPort 39579 → DstPort 53) |  
| Transaction ID | 0x96d1 |  
| Flags | 0x0100 (Standard query, recursion desired) |  
| Query | `slack.com` (Type A, Class IN) |  
| Verdict | ✅ Normal DNS lookup for legitimate cloud service |  

### Layer Breakdown
**Ethernet II** → local MAC transmission (46:06:26:1d:19:54 → 88:67:46:83:6e:12)  
**IPv4** → private → public (192.168.4.86 → 74.40.74.40)  
**UDP** → connectionless DNS query (Port 53)  
**DNS** → Standard A‑record request for `slack.com`.

### Security Interpretation
- Normal behavior for Slack background traffic.  
- No TXT records or high‑entropy subdomains.  
- Legitimate resolver and response pattern.  

### Attack‑Vector Checklist (for future detections)
| Indicator | Risk | How to Detect |  
|:--|:--|:--|  
| TXT or ANY queries | DNS tunneling / data exfil | `dns.qry.type==16 or dns.qry.type==255` |  
| Repetitive NXDOMAIN | Algorithmic beaconing | `dns.flags.rcode==3` |  
| Long subdomains | Encoded payloads | Inspect `dns.qry.name` length |  
| Unknown resolver | Spoofing / MITM | Check destination IP ownership |  

### Summary
> This packet demonstrates a standard DNS lookup with no anomalies. In a SOC context, this would serve as a baseline for normal outbound DNS behavior to known SaaS providers.

---

## 4️⃣ HTTP vs TLS Observations (to be filled by Arez)

| Protocol | Port | Observation | Risk |  
|:--|:--|:--|:--|  
| HTTP | 80 | GET request visible in plaintext | Eavesdropping / credential leak |  
| TLS | 443 | Encrypted handshake + records | Protects confidentiality |  

---

## 5️⃣ ARP (Layer 2)
Typical broadcast example: “Who has 192.168.4.1? Tell 192.168.4.86.”  
**Risk:** ARP spoofing → MITM.  
**Mitigation:** Dynamic ARP Inspection (DAI), static entries, network monitoring.

---

## 6️⃣ Key Takeaways
- Demonstrated ability to interpret Wireshark captures (OSI Layers 2‑7).  
- Linked technical evidence to real‑world security concepts (Security+ Domains 1 & 4).  
- Communicated technical findings in business language (clear, report‑ready).

---

## 7️⃣ References / Commands
```bash
dig slack.com +short
whois slack.com
tshark -r Arez_Lab1.pcapng -Y "dns" -T fields -e dns.qry.name | sort | uniq -c | sort -nr
```
