# PCAP Incident Investigation Report

**Case / Lab:** The Lucky Turkey — NetSupport RAT  
**Analyst:** Me | **Date:** 2026-12-16 | **Severity:** High  
**Capture File:** `[filename.pcap]` | **Tools:** Wireshark, Kali Linux

---

## 1. Executive Summary
> **Summary:** On `2026-11-10` at `18:22:07 UTC` (`13:22:07 EST`), internal Windows client `10.11.10.147` (`DESKTOP-50MVI3L`, MAC `00:12:f0:e5:17:43`, user `edward.winslow`) initiated outbound traffic toward suspected NetSupport RAT infrastructure at `93.152.209[.]36` over TCP port `443`. Investigation of the packet capture confirmed initial connection activity originating from source port `51487` toward the external destination, indicating potential NetSupport RAT command-and-control (C2) behavior requiring endpoint triage and containment.

---

## 2. Key Hosts & Infrastructure
| Role / Asset | Identifier / Address | Notes |
| :--- | :--- | :--- |
| **Suspected C2 / RAT** | `93.152.209[.]36:443` | NetSupport RAT indicator |
| **Infected Windows Client** | `10.11.10.147` (`DESKTOP-50MVI3L`) | MAC: `00:12:f0:e5:17:43` \| User: `edward.winslow` |
| **LAN Subnet** | `10.11.10[.]0/24` | `10.11.10[.]0` – `10.11.10[.]255` |
| **LAN Gateway** | `10.11.10[.]1` | Default gateway |
| **LAN Broadcast** | `10.11.10[.]255` | Subnet broadcast address |
| **Active Directory Domain** | `theluckyturkey[.]com` (`THELUCKYTURKEY`) | Windows domain environment |
| **Domain Controller** | `10.11.10[.]10` (`LUCKYTURKEY-DC`) | AD domain controller |

---

## 3. Investigation Findings & Pivots

### Start Time of NetSupport RAT Traffic
* **Answer:** `2026-11-10` at `18:22:07 UTC` (`13:22:07 EST`)
* **Pivot & Observations:**
  * Filtered with `ip.addr == 93.152.209.36`.
  * Earliest observed session activity originates from internal client `10.11.10.147` (source port `51487`) toward destination `93.152.209.36` on port `443` (commonly HTTPS/TLS, though malware can use port `443` for C2).
  * Observed connection handshake packets (`SYN` / `ACK`) consistent with an endpoint initiating outbound communication.
  * **Analyst Note on Checksum:** Wireshark flagged the packet header checksum as `[unverified]`. This is a network packet integrity checksum (commonly unverified/offloaded in captures), not a file hash.

### Infected Windows Client Details
* **IP Address:** `10.11.10.147`
* **MAC Address:** `00:12:f0:e5:17:43`
* **Hostname:** `DESKTOP-50MVI3L`
  * **Pivot:** Filtered using `browser.response_computer_name` (also noted NetSupport-related strings such as `NetSupport Gateway/1.92 (Windows NT)` during inspection).
* **User Account:** `edward.winslow`
  * **Pivot:** Filtered using `kerberos.cname_string == 1 and !(kerberos.CNameString contains "$")` (also noted `NetSupport Manager/1.3` string observations during analysis).

---

## 4. Detection, Escalation & Next Steps
* **Detection Idea:** Alert on outbound connections from internal workstations (`10.11.10.0/24`) to unfamiliar external IPs (such as `93.152.209[.]36`) or newly observed domains over port `443` or uncommon ports, correlated with DNS lookups and endpoint process telemetry to reduce false positives.
* **Action & Ownership:**
  * **SOC Tier 1:** Validate initial connection scope and isolate `10.11.10.147` (`DESKTOP-50MVI3L`).
  * **Tier 2 / DFIR:** Perform deep endpoint log and artifact analysis to confirm persistence, dropped binaries, or lateral movement.
  * **System Owner / IT:** Reimage affected host if confirmed compromised and reset credentials for `edward.winslow` and any potentially exposed accounts.
* **Follow-Up / Lessons Learned:** Revisit tomorrow to review answer key details, verify any missed indicators, and document lessons learned.
