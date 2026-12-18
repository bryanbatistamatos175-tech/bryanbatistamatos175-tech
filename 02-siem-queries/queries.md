# Case Study 02: Basic SIEM Detection & Triage Queries

Introductory queries practiced in guided SOC Level 1 lab environments (Splunk, Wazuh, and Microsoft Sentinel) to support initial log review and alert triage.

## 1. Splunk (SPL) — Failed Login Patterns
Identify repeated failed authentication attempts (Windows Event ID `4625`) to spot potential brute-force or password spraying activity.

```spl
index=* EventCode=4625
| stats count by Account_Name, Source_Network_Address
| sort - count
```

## 2. Splunk (SPL) — Outbound Connections to a Suspicious Domain
Check proxy or firewall logs to verify if internal hosts accessed a flagged phishing domain.

```spl
index=* "hrconnex.thm"
| table _time, src_ip, dest_host, url, action
| sort - _time
```

## 3. Microsoft Sentinel (KQL) — Failed Sign-In Attempts
Basic query to review failed sign-ins and group them by user account and IP address.

```kql
SigninLogs
| where ResultType != 0
| summarize FailedCount = count() by UserPrincipalName, IPAddress, ResultDescription
| order by FailedCount desc
```

## 4. Microsoft Sentinel (KQL) — Recent DNS Queries for a Specific Domain
Verify whether any endpoint resolved a suspicious external domain during a phishing triage investigation.

```kql
DnsEvents
| where Name contains "hrconnex.thm"
| project TimeGenerated, Computer, ClientIP, Name, QueryType, IPAddresses
| order by TimeGenerated desc
```
