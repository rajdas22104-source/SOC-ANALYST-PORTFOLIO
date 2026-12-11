# Phishing / Spam Email Analysis: "Your 30 credits expire soon!"

## 1. Basic Details
* **Email Subject:** Your 30 credits expire soon!
* **File Name:** `Your 30 credits expire soon!.eml`
* **Sender Domain:** `omagic.ai` (`mail.ml.omagic.ai`)
*  **Sender IP:** `128.140.86.200`
* **Date Received:** 28 Nov 2026, 02:00:39 (PST)


## 2. Email Header & Authentication Checks
* **SPF**: `PASS`
* **DKIM:** `PASS`
* **DMARC:** `PASS`

![Redacted Email Header](images/header_redacted.png)
![SPF DKIM DMARC Pass](images/auth_results.png)
![Sender IP Hop](images/received_hop_redacted.png)

---

## 3. Threat Intelligence & Reputation Checks
* **VirusTotal (`.eml` File):** =`0 / 61` security vendors flagged this file as malicious.
* **WHOIS Lookup (`omagic.ai`):** = Registered on `2024-12-06` via Cloudflare, Inc. (nearly 2 years old, not a newly created phishing domain).
* **URLScan.io (`api.omagic.ai`):** = Checked the embedded tracking/unsubscribe URL (`api.omagic.ai/api/mailing/unsubscribe.png`).
*                                     = No malicious verdicts were found, and the hostname has been active for almost 2 years.

![VirusTotal Scan](images/virustotal.png)
![WHOIS Lookup](images/whois.png)
![URLScan Report](images/urlscan.png)



## 4. Conclusion & Verdict
* **Classification:** = **Spam / Promotional Email (Benign)**
* **Summary:** = Even though the subject line creates urgency (*"Your 30 credits expire soon!"*),
* all three authentication checks (`SPF`, `DKIM`, and `DMARC`) passed — confirming the email was genuinely sent from an authorized mail server (`mail.ml.omagic.ai` / `128.140.86.200`) and not spoofed.
*  Additionally, the domain is nearly 2 years old, and both VirusTotal and URLScan.io found no malicious indicators.