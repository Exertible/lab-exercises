# PCAP Incident Investigation Report

**Case / Lab:** `[e.g., Malware-Traffic-Analysis: 2026-11-10]`  
**Analyst:** Jeremy Mohan Kalawan | **Date:** `[YYYY-MM-DD]` | **Severity:** `[Low / Medium / High]`  
**Capture File:** `[filename.pcap]` | **Tools:** Wireshark, Kali Linux

---

### 1. Executive Summary
*(2–3 sentences summarizing what happened, which internal host was affected, and the attacker infrastructure involved.)*
> **Summary:** On `[Date]`, internal host `[Victim IP / Hostname]` initiated suspicious network activity toward `[Attacker Domain / IP]`, resulting in `[malicious payload download / C2 communication / credential activity]`. Investigation of the packet capture confirmed `[key outcome, e.g., HTTP payload retrieval followed by outbound C2 callbacks]`.

---

### 2. Key Hosts & Infrastructure
| Role | IP Address | Domain / Hostname | Port / Protocol | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Victim Host** | `[10.x.x.x]` | `[DESKTOP-XXXX]` | `[Ephemeral]` | Source of initial DNS/HTTP requests |
| **Delivery / Staging** | `[x.x.x.x]` | `[malicious-domain.tld]` | `[TCP/80 or 443]` | Hosted stage-1 payload |
| **Command & Control (C2)** | `[x.x.x.x]` | `[c2-domain.tld]` | `[TCP/443 or 8080]` | Outbound beacon / callback destination |

---

### 3. Attack Timeline (UTC)
* **`[HH:MM:SS]` — Initial Lookup / Connection:** `[e.g., Victim host queried DNS for malicious-domain.tld (Packet #142).]`
* **`[HH:MM:SS]` — Payload Delivery:** `[e.g., HTTP GET request to /path/file.ext returned 200 OK with executable/archive payload (Stream #4).]`
* **`[HH:MM:SS]` — Command & Control (C2):** `[e.g., Periodic outbound TCP/HTTP connections observed to x.x.x.x:443.]`
* **`[HH:MM:SS]` — Follow-On Activity:** `[e.g., Additional payload download, data exfiltration, or "None observed in capture."]`

---

### 4. Investigative Pivots & Evidence
*(Briefly describe the exact Wireshark filters and steps used to uncover the activity.)*
* **Traffic Triage:** `[e.g., Reviewed Statistics > Conversations to identify top external talkers; filtered with dns and http.request.]`
* **Stream & Payload Analysis:** `[e.g., Followed TCP/HTTP Stream #X to inspect request headers, User-Agent, and server response; exported object via File > Export Objects > HTTP and computed SHA256 hash.]`
* **Key Findings:** `[e.g., Non-standard User-Agent string, suspicious URI path, or unencrypted C2 check-in parameters.]`

---

### 5. Indicators of Compromise (IOCs) & MITRE ATT&CK
* **Network IOCs:** `[Attacker IPs, Domains, Full URLs, User-Agent]`
* **File / Artifact IOCs:** `[Exported filenames, SHA256 hashes]`
* **MITRE ATT&CK Mapping:** `[e.g., T1071.001 (Web Protocols), T1105 (Ingress Tool Transfer)]`

---

### 6. Recommended Containment & Remediation
1. **Network Block:** Block `[Attacker IPs and Domains]` at the perimeter firewall, web proxy, and internal DNS sinkhole.
2. **Host Containment:** Isolate `[Victim IP / Hostname]` from the network, inspect endpoint processes/persistence artifacts, and reset affected user credentials.
3. **Detection Rule:** Alert on outbound HTTP/HTTPS requests matching `[suspicious URI pattern, User-Agent, or newly registered domains]`.