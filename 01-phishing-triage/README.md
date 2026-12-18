# Case Study 01: Inbound Phishing Email Triage (Alert 8814)

- **Platform:** TryHackMe — SOC Simulator (Defensive Security)
- **Alert Rule:** Inbound Email Containing Suspicious External Link
- **Severity:** Medium
- **Type:** Phishing
- **Timestamp:** `2026-12-15 22:21:35.778`

## 1. Alert Overview
An inbound email triggered a Medium-severity phishing alert due to an external link inside the message body. The investigation goal was to determine whether the email was a **True Positive** or **False Positive**, verify if any internal endpoint attempted to access the URL, and document the findings clearly for closure or escalation.

## 2. Related Entities & IOCs
- **Sender:** `onboarding@hrconnex.thm`
- **Recipient:** `j.garcia@thetrydaily.thm`
- **Subject:** `Action Required: Finalize Your Onboarding Profile`
- **Attachment:** None
- **URL Observed:** `https://hrconnex.thm/onboarding/15400654060/j.garcia`
- **Direction:** Inbound

## 3. Investigation Workflow
1. **Alert Assignment:** Picked up Alert `8814` from the Alert Queue to begin triage.
2. **Playbook & Documentation Review:** Checked the phishing playbook and internal documentation to verify whether `hrconnex.thm` is an authorized third-party HR vendor for `thetrydaily.thm`.
3. **Domain & URL Reputation Check:** Submitted `hrconnex.thm` and the full URL to threat intelligence (`TryDetectThis`) to inspect for malicious indicators.
4. **SIEM Log Correlation:** Reviewed proxy, DNS, and firewall logs in the SIEM to check whether `j.garcia` or other internal hosts attempted to connect to `hrconnex.thm` around `22:21:35` and whether any connection was allowed or blocked.

## 4. Closure Rationale Template
> **Classification:** *(True Positive / False Positive — update based on your final lab verdict)*  
> **Time of Activity:** `12/15/2026 22:21:35.778`  
> **Summary:** Investigated inbound email from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` containing an external onboarding link. Verified domain authorization against internal documentation, checked threat intelligence reputation, and reviewed SIEM logs for outbound access. Documented findings and followed playbook escalation/closure guidelines.
