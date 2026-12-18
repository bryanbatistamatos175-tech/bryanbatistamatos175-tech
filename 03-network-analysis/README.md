# Case Study 03: Network Traffic Inspection (Wireshark)

Introductory packet-capture (PCAP) analysis methodology practiced in controlled lab environments to identify suspicious network behavior, DNS anomalies, and potential scanning activity during Tier 1 triage.

## 1. Common Display Filters for Initial Triage

- **Filter traffic by IP address:**
  ```wireshark
  ip.addr == 192.168.1.10
  ```
- **Isolate DNS queries and responses:**
  ```wireshark
  dns
  ```
- **Inspect HTTP requests (unencrypted web traffic):**
  ```wireshark
  http.request
  ```
- **Spot potential TCP SYN port scans:**
  ```wireshark
  tcp.flags.syn == 1 && tcp.flags.ack == 0
  ```
- **Filter traffic targeting a specific suspicious port (e.g., 4444):**
  ```wireshark
  tcp.port == 4444
  ```

## 2. Basic Investigation Workflow
1. **Check Protocol Hierarchy:** Open *Statistics → Protocol Hierarchy* to spot unexpected protocols or unusually high traffic volumes.
2. **Review Conversations & Endpoints:** Open *Statistics → Conversations* to identify top talkers and external IPs receiving large amounts of data.
3. **Inspect DNS Activity:** Filter by `dns` to look for newly seen domains, typosquatting, or high-frequency repeated queries.
4. **Follow TCP/HTTP Streams:** Right-click suspicious packets → *Follow → TCP/HTTP Stream* to read payloads, user-agents, or requested URIs.
5. **Document & Escalate:** Record source/destination IPs, ports, timestamps, and observed indicators (IOCs) before escalating to Tier 2.

## 3. Escalation Summary Template
> **Source IP:** `<Internal Host IP>`  
> **Destination IP / Domain:** `<External Domain IP or>`  
> **Port / Protocol:** `<e.g., TCP 443 / DNS 53>`  
> **Observation:** Briefly describe the anomalous pattern found in the capture (e.g., repeated SYN packets, suspicious DNS lookups, or unexpected outbound connection).  
> **Recommended Next Step:** Escalate to Tier 2 for endpoint isolation or firewall block review if confirmed malicious.
