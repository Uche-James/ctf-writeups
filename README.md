# 🚩 CTF & Security Lab Writeups

> **Tester:** Anene-Ogbe Uchechukwu James  
> **Platforms:** PortSwigger Web Security Academy · PentesterLab · TryHackMe · HackTheBox  
> **Focus:** Web application vulnerabilities — OWASP Top 10  
> **Status:** 🔄 Continuously updated  

---

## 📁 Repository Structure

```
ctf-writeups/
│
├── portswigger/
│   ├── sqli/
│   │   ├── 01_sqli_login_bypass.md
│   │   └── 02_sqli_union_attack.md
│   ├── xss/
│   │   ├── 03_reflected_xss_html_context.md
│   │   └── 04_stored_xss_blog_comments.md
│   ├── access-control/
│   │   ├── 05_idor_user_id.md
│   │   └── 06_unprotected_admin_panel.md
│   ├── ssrf/
│   │   └── 07_ssrf_internal_service.md
│   └── file-upload/
│       └── 08_file_upload_webshell.md
│
├── pentesterlab/
│   └── 09_pentesterlab_sqli_intro.md
│
├── tryhackme/
│   └── 10_tryhackme_owasp_top10.md
│
├── hackthebox/
│   └── 11_hackthebox_weak_authentication.md
│
└── README.md                          ← You are here
```

---

## 📋 Writeup Index

| # | Title | Platform | Category | Difficulty | OWASP |
|---|---|---|---|---|---|
| 01 | SQL Injection — Login Bypass | PortSwigger | SQLi | 🟢 Apprentice | A03 |
| 02 | SQL Injection — UNION Attack | PortSwigger | SQLi | 🟡 Practitioner | A03 |
| 03 | Reflected XSS in HTML Context | PortSwigger | XSS | 🟢 Apprentice | A03 |
| 04 | Stored XSS in Blog Comments | PortSwigger | XSS | 🟢 Apprentice | A03 |
| 05 | IDOR — Insecure User ID Reference | PortSwigger | Access Control | 🟢 Apprentice | A01 |
| 06 | Unprotected Admin Panel | PortSwigger | Access Control | 🟢 Apprentice | A01 |
| 07 | SSRF Against Internal Service | PortSwigger | SSRF | 🟡 Practitioner | A10 |
| 08 | File Upload — Web Shell via Extension Bypass | PortSwigger | File Upload | 🟡 Practitioner | A04 |
| 09 | SQL Injection Introduction | PentesterLab | SQLi | 🟢 White | A03 |
| 10 | OWASP Top 10 Room | TryHackMe | Mixed | 🟢 Easy | Multiple |
| 11 | Weak Authentication Challenge | HackTheBox | Auth Bypass | 🟢 Easy | A07 |

---

## 🎯 Skills Demonstrated

| Skill | Writeups |
|---|---|
| SQL Injection | 01, 02, 09 |
| Cross-Site Scripting | 03, 04 |
| Access Control / IDOR | 05, 06 |
| SSRF | 07 |
| File Upload Exploitation | 08 |
| Authentication Bypass | 11 |
| OWASP Top 10 | 10 |

---

## 📌 Writeup Format

Each writeup follows a consistent structure:
- **Lab overview** — what the vulnerability is and why it matters
- **Reconnaissance** — what was observed before attacking
- **Exploitation steps** — exact steps taken with payloads
- **Key takeaway** — what the lab teaches and how it applies to real engagements

---

## ⚠️ Disclaimer

All writeups document work performed on **legal, purpose-built practice platforms** — PortSwigger Web Security Academy, PentesterLab, TryHackMe, and HackTheBox. No real-world systems were tested without authorisation. These writeups are for **educational and portfolio purposes only**.

---

## 👤 About

**Anene-Ogbe Uchechukwu James** — Penetration Tester | QA Engineer  
📧 uchejames43@gmail.com | 🔗 [LinkedIn](https://www.linkedin.com/in/uche-james)  
🔐 CompTIA Security+ | CNSP | Qualys VMDR | APISEC University
