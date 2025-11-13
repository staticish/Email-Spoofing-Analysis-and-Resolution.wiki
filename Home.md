# Title: Email Spoofing Analysis and Resolution
Reported by: Ismail Olanrewaju
Date: September 19, 2025


## Executive Summary
We investigated a suspicious email that claimed to be from Microsoft and confirmed it was a spoof. Header analysis showed the message did not come from Microsoft’s infrastructure, failed SPF, DKIM, and DMARC checks, used anonymous authentication, had a mismatched Reply‑To address, included a timestamp inconsistency, and showed a mismatch between the sender name and the subject line—all consistent with phishing.

Spoofed messages can lead to data loss, fraud, and reputational harm. To reduce risk, we recommend enforcing robust email authentication (SPF, DKIM, DMARC), deploying or tightening Advanced Threat Protection (ATP), running regular staff training on spotting phishing, equipping the security team with header‑analysis tooling, and performing routine audits of email security settings. These steps will strengthen resilience against spoofing and limit potential impact.

Email analysis tools
- AbuseIPDB
- MXToolbox
- VirusTotal

Introduction
On 16 August 2023, the email gateway quarantined a message posing as Microsoft’s account security team. It claimed “unusual sign‑in activity” and pushed the user to act, directing replies to a Gmail address. This triggered an automatic alert to the SOC for investigation.

1. Email header analysis
Email headers provide metadata about where a message came from and how it was routed. Reviewing them helps spot spoofing or tampering. Below are the key findings from the quarantined email’s headers.

1.1 Originating IP address
The source IP was 89.144.44.41. AbuseIPDB (Figure 1) places this IP in Frankfurt am Main, Hesse, Germany. This geolocation is useful for comparing the true origin with the claimed sender to spot inconsistencies.

Figure 1: Screenshot of IP address location

1.2 “Received” header IPs
“Received” headers record each mail server hop in order, showing the message’s path to the recipient. As shown in Figure 2, they appear chronologically and reveal the network route taken. The IP addresses observed in this case are as follows: