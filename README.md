# 🔍 Phishing Emails in Action – SOC Level 1 Forensics Walkthrough

[![Platform](https://img.shields.io/badge/Platform-TryHackMe-black?style=flat&logo=tryhackme)](https://tryhackme.com)
[![Path](https://img.shields.io/badge/Path-SOC%20Level%201-blue?style=flat)](https://tryhackme.com/path/outline/soclevel1)
[![Topic](https://img.shields.io/badge/Topic-Phishing%20Forensics-red?style=flat)](https://tryhackme.com)
[![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green?style=flat)](https://tryhackme.com/room/phishingemails2rytmuv)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=flat)]()

Hands-on blue-team analysis of real phishing emails from the TryHackMe SOC Level 1 path.  
Identified spoofed headers, brand impersonation (PayPal, DHL), malicious links, and evasion tactics through raw source inspection and IOC extraction.

Showcases Tier-1 SOC triage skills: header forensics, visual impersonation detection, URL defanging, and production-ready defensive recommendations.

## 📌 Quick Summary
**Room**: Phishing Emails in Action  
**Focus**: Manual inspection of phishing samples to detect spoofing, HTML mimicry, shortened URLs, and lures  
**Key Deliverables**:
- Spoofed header analysis
- Brand impersonation recognition
- Defanged malicious URLs
- MITRE ATT&CK mapping & layered defenses

## 🎯 Objectives & Achievements
- Analyzed raw email headers for spoofing & relay anomalies
- Identified HTML-based brand impersonation (PayPal, DHL)
- Extracted & safely defanged phishing URLs
- Mapped to MITRE ATT&CK Initial Access techniques
- Recommended realistic SOC prevention/detection/response controls

## 🛠 Tools & Workflow
- TryHackMe attached VM (raw email source viewing)
- CyberChef (URL defanging)
- Manual header/body inspection (MIME, HTML, Received chain)
- IOC documentation & safe handling practices

## 🔎 Email Sample Breakdown

### Spoofed Headers – Sender Manipulation
Examined Received chain and From/Reply-To mismatch to confirm spoofing.

<img src="https://i.imgur.com/JbVnDLH.png" width="850" alt="Spoofed email header showing mismatched From address and relay path anomalies">

### PayPal Brand Impersonation
HTML body mimics legitimate PayPal branding to trick users into clicking malicious links.

<img src="https://i.imgur.com/OHI2eko.png" width="850" alt="HTML impersonation of PayPal login page in phishing email body">
<img src="https://i.imgur.com/84p7LTH.png" width="850" alt="Additional view of PayPal-themed phishing content and lure">

### DHL Brand Impersonation
Spoofed DHL delivery notification with urgency language and malicious redirect link.

<img src="https://i.imgur.com/Olf6zpI.png" width="850" alt="DHL-themed phishing email impersonating legitimate delivery notification">
<img src="https://i.imgur.com/QFt4pV0.png" width="850" alt="DHL phishing body with urgency lure and embedded malicious link">

### Defanged Malicious URL
Extracted shortened/redirect URL and safely defanged it using CyberChef for reporting.

<img src="https://i.imgur.com/VAGSRJN.png" width="850" alt="CyberChef defanging of phishing URL – safe format for SOC tickets and sharing">

## 🧠 MITRE ATT&CK Mapping

| Tactic          | Technique                          | ID          | Observed in Samples                    |
|-----------------|------------------------------------|-------------|----------------------------------------|
| Initial Access  | Phishing                           | T1566       | All email lures & impersonation        |
| Initial Access  | Spearphishing Link                 | T1566.002   | Shortened/redirected phishing URLs     |
| Initial Access  | Spearphishing Attachment           | T1566.001   | Potential macro-enabled lures          |
| Defense Evasion | Masquerading                       | T1036       | Spoofed sender + brand impersonation   |

## 🛡 Defensive Recommendations

**Prevention**  
- Enable link rewriting & attachment sandboxing at gateway  
- Run regular phishing simulations & awareness training  

**Detection**  
- SIEM alerts on mismatched From/Reply-To domains  
- Monitor for known URL shorteners + urgency keywords  
- Endpoint rules for suspicious HTML content & macros  

**Response**  
- Defang all extracted URLs before sharing  
- Quarantine suspicious emails & scan endpoints  
- Block sender domains/IPs & update blocklists  

## 📌 Key Skills Demonstrated
- Raw email header & MIME source forensics  
- Visual & textual brand impersonation detection  
- Safe URL defanging with CyberChef  
- IOC extraction & documentation  
- MITRE ATT&CK application to phishing campaigns  
- Structured SOC reporting & mitigation strategy

Excellent foundation for real-world phishing alert triage and SOC queue handling.

Feel free to fork or star – open to feedback & discussions!
