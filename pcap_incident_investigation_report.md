# PCAP Incident Investigation Report

**Case / Lab:** `[e.g., Malware-Traffic-Analysis: 2026-11-10]`  
**Analyst:** Me | **Date:** `[YYYY-MM-DD]` | **Severity:** `[Low / Medium / High]`  
**Capture File:** `[filename.pcap]` | **Tools:** Wireshark, Kali Linux

---

### 1. Executive Summary
*(2–3 sentences summarizing what happened, which internal host was affected, and the attacker infrastructure involved.)*
> **Summary:** On `[Date]`, internal host `[Victim IP / Hostname]` initiated suspicious network activity toward `[Attacker Domain / IP]`, resulting in `[malicious payload download / C2 communication / credential activity]`. Investigation of the packet capture confirmed `[key outcome, e.g., HTTP payload retrieval followed by outbound C2 callbacks]`.

---

### 2. Key Hosts & Infrastructure
NetSupport RAT on 93.152.209[.]36:443
LAN segment range:  10.11.10[.]0/24   (10.11.10[.]0 through 10.11.10[.]255)
Domain:  theluckyturkey[.]com
AD environment name:  THELUCKYTURKEY
Active Directory (AD) domain controller:  10.11.10[.]10 - LUCKYTURKEY-DC
LAN segment gateway:  10.11.10[.]1
LAN segment broadcast address:  10.11.10[.]255

For this exercise, answer the following questions for your incident report:

    What is the date and start time of the NetSupport RAT traffic?
      - NetSupport RAT on 93.152.209[.]36:443
      - Filtered using ip.addr == 93.152.209.36
  I notice that the first packet that appears shows the src from the LAN segement range 10.11.10.147 sending a TCP SYN then ACK request to NetSupport RAT.
  - Possible malware installed on the endpoint which imitated that request 
  - Noticed that the source port is 51487 and destination port is 443 which is HTTPS.
  - Noticed checksum was unverified. (I think this means the hash checksum, but not exactly sure)
  Date: Nov 10, 2026 
  Start Time: 13:22:07 EST
  Correct Answer: 2026-11-10 at 18:22:07 UTC
  
    What is the IP address of the infected Windows client?
      Infected IP: 10.11.10.147
      
    What is the MAC address of the infected Windows client?
      Infected MAC Address: 00:12:f0:e5:17:43
      
    What is the host name of the infected Windows client?
      NetSupport Gateway/1.92 (Windows NT)
      Correct Answer: DESKTOP-50MVI3L
      How? filter on browser.response_computer_name
      
    What is the user account name from the infected Windows client?
      NetSupport Manager/1.3
      Correct Answer: edward.winslow
      How? filter kerberos.cname_string == 1 and ! (kerberos.CNameString contains "$")


      Note: Need to come back to this tomorrow to review and document lessons learned.
