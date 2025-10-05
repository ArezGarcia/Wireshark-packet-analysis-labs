# 🧩 Lab 2 — TCP Retransmission Analysis (Packet 147)

**Author:** Arez Garcia  
**Tooling:** Wireshark 4.x on macOS  
**Interface:** Wi-Fi (en0)  
**Objective:** Investigate TCP retransmissions and analyze sequence/acknowledgment behavior to identify potential packet loss and reliability issues.

---

## 1️⃣ Environment & Setup
- Opened Wireshark and selected **Wi-Fi (en0)** for live capture.  
- Filtered packets using:  
- Captured normal HTTPS traffic to generate consistent TCP segments.  
- Observed **TCP Retransmission** events in the packet list view.

---

## 2️⃣ Packet 147 Overview
| Field | Value |
|-------|--------|
| **Frame No.** | 147 |
| **Source IP** | 192.168.4.86 |
| **Destination IP** | 17.248.201.64 |
| **Protocol** | TCP |
| **Source Port** | 55391 |
| **Destination Port** | 443 (HTTPS) |
| **Flags** | PSH, ACK |
| **Length** | 97 bytes |

### Key Details:
- **Retransmission Detected:** Wireshark marks this when an acknowledgment for a previously sent segment is not received within the retransmission timeout (RTO).  
- **Sequence Number:** 2286 (relative), 1940754983 (raw)  
- **Acknowledgment Number:** 4287 (relative)  
- **Window Size:** 2048 bytes  
- **Segment Length:** 31 bytes  
- The presence of **PSH + ACK** flags shows that application data is being resent and the sender is acknowledging the last received segment.

---

## 3️⃣ Retransmission Explanation
A **TCP Retransmission** occurs when:
- The sender assumes a packet is lost due to missing ACKs.
- Network congestion, interference, or temporary latency prevents acknowledgment.
- The sequence number allows Wireshark to match retransmitted segments to their originals.

Retransmissions help maintain reliability in TCP’s **guaranteed-delivery** model but also indicate possible **network instability**.

---

## 4️⃣ Analysis & Interpretation
- **Normal behavior:** Occasional retransmissions are common on Wi-Fi networks because of signal fluctuations or short interference.  
- **Abnormal behavior:** Frequent retransmissions can suggest:
- Poor signal quality or channel interference.  
- Incorrect MTU settings.  
- Overloaded network segments.  
- Latency spikes on VPNs or firewalls.

---

## 5️⃣ Evidence (Screenshots)
**Packet 147 in context:**
![Packet 147 List View](../screenshots/Packet147_ListView.png)

**Packet 147 Details View:**
![Packet 147 Details View](../screenshots/Packet147_DetailsView.png)

---

## 6️⃣ Security+ Mapping
- **SY0-701 Domain 1.5:** *Troubleshoot common networking issues.*  
- **Learning Outcome:** Recognize retransmission patterns and interpret how sequence & ACK numbers maintain data integrity in TCP sessions.  
- **Professional Relevance:** This analysis demonstrates the ability to diagnose network reliability issues using protocol-level evidence — a foundational skill for SOC and network security roles.

---

## ✅ Conclusion
Packet 147 represents a TCP retransmission event captured during normal HTTPS traffic. By correlating sequence and acknowledgment values, it’s evident that the sender re-sent previously unacknowledged data to preserve reliable delivery.  
Such insights reinforce your ability to read packet flows, understand underlying transport-layer mechanisms, and communicate findings using professional terminology.

---

