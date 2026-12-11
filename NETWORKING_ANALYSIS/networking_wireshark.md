# Network Traffic Analysis & IOC Extraction — Wireshark Investigation

## Overview
Performed packet-level network traffic analysis using **Wireshark** on a live capture (`159` packets) originating from an internal endpoint (`192.168.1.7`). The objective was to establish traffic baselines, identify top external talkers, inspect DNS resolution behavior, extract transferred HTTP objects, and map findings to the MITRE ATT&CK framework.

---

## Executive Summary & Key IOCs

| Indicator / Metric | Observed Value |
| :--- | :--- |
| **Internal Endpoint** | `192.168.1.7` |
| **Total Packets / Bytes** | `159` packets (`24,435` bytes) |
| **Dominant Protocol (Packets)** | `DNS` (`40` packets / `25.2%`) |
| **Top External Talker (Volume)** | `172.66.147.243` (`10 kB` over TLS/TCP) |
| **Primary DNS Resolver** | `103.83.131.41` (`dns11.rapidnet.in`) |
| **Anomalous Internal Port Activity** | `192.168.1.7` -> `10.49.180.79:1515` (`TCP [SYN]` Retransmissions) |
| **HTTP Host & URI** | `example.com` (`GET / HTTP/1.1`) |
| **HTTP User-Agent** | `Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0` |
| **Exported Object SHA-256** | `25ddf2c883e0d1958ea971d279a7e4f0fd446724ee3db7db19dadabd4a62e484` |

---

## Investigation Walkthrough

### 1. Live Packet Capture & Anomalous Port Activity
* Captured live interface traffic and analyzed packet-level flows to identify outbound connection attempts.
* Observed repeated reverse DNS (`PTR`) lookups alongside unanswered `TCP [SYN]` retransmissions from `192.168.1.7` to `10.49.180.79` on port `1515`.

![Capturing Real Packet](SCREENshot/capturing%20real%20packet.png)

### 2. Protocol Hierarchy & Top Talkers
* Checked `Statistics > Protocol Hierarchy` to determine protocol distribution: **DNS** led application-layer packet count (`25.2%`), while **TLS** carried the highest byte volume (`10,596` bytes / `43.4%`).
* Reviewed `Statistics > Conversations (IPv4)` and confirmed `172.66.147.243` as the top bandwidth consumer (`10 kB`), whereas `103.83.131.41` generated the highest packet count (`29` packets).

![Protocol Hierarchy](SCREENshot/protocol%20hirechy.png)
![Conversation History](SCREENshot/conversation%20history.png)

### 3. DNS Query & Resolution Inspection
* Filtered DNS traffic (`dns.flags.response == 0`) and inspected packet details to verify `PTR` queries (`7.1.168.192.in-addr.arpa` and `41.131.83.103.in-addr.arpa`), confirming resolution to `dns11.rapidnet.in`.

![DNS Query Domain IP](SCREENshot/dns%20query%20domain&%20ip.png)

### 4. HTTP Protocol Inspection & Payload Hashing
* Isolated unencrypted web traffic (`http.request`) to inspect the `GET / HTTP/1.1` request sent to `example.com` and documented the client `User-Agent`.
* Exported the transferred HTTP file via `File > Export Objects > HTTP` and generated its SHA-256 hash (`25ddf2c883e0d1958ea971d279a7e4f0fd446724ee3db7db19dadabd4a62e484`) for threat intelligence lookup.

![HTTP Protocol Detail](SCREENshot/http%20protocol%20detail.png)

---

## Investigation Q&A Summary

1. **Total packets captured:** `159` packets (`~119.3s` duration).
2. **Top application protocol by packets:** `DNS` (`25.2%`).
3. **Top external talker by bytes:** `172.66.147.243` (`10 kB`).
4. **First DNS query observed:** `7.1.168.192.in-addr.arpa` (`PTR`).
5. **Resolved DNS resolver hostname:** `dns11.rapidnet.in` (`103.83.131.41`).
6. **Repeated DNS & port activity:** Frequent `PTR` queries to `dns11.rapidnet.in`; `TCP [SYN]` retransmissions to `10.49.180.79:1515`.
7. **Requested HTTP Host & URI:** `example.com` (`GET /`).
8. **HTTP User-Agent string:** `Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0`.
9. **Extracted payload SHA-256:** `25ddf2c883e0d1958ea971d279a7e4f0fd446724ee3db7db19dadabd4a62e484`.
10. **MITRE ATT&CK Mapping:** Tactic `TA0011` (Command and Control) — Technique `T1071.001` (Web Protocols) & `T1071.004` (DNS).

---

## Tools Used
* **Wireshark** (Protocol Hierarchy, IPv4 Conversations, Display Filters, HTTP Object Export)
* **Linux CLI** (`sha256sum`)
