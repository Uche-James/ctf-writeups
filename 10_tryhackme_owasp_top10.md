# 10 — TryHackMe: OWASP Top 10 Room

| | |
|---|---|
| **Platform** | TryHackMe |
| **Room** | OWASP Top 10 — 2021 |
| **Category** | Mixed — OWASP Top 10 |
| **Difficulty** | 🟢 Easy |
| **Date** | May 2026 |

---

## Room Overview

TryHackMe's OWASP Top 10 room walks through each of the 10 most critical web application security risks with hands-on tasks. This writeup covers the key tasks completed and lessons learned across the most impactful categories.

---

## Task Highlights

---

### A01 — Broken Access Control

**Task:** Access another user's account data by manipulating the `note_id` parameter.

```
GET /note?note_id=1    → own note
GET /note?note_id=0    → admin note — exposed
```

**Finding:** Sequential integer ID with no ownership check — classic IDOR.  
**Flag obtained:** ✅

---

### A02 — Cryptographic Failures

**Task:** Find sensitive data exposed in a flat-file database accessible via the web root.

```
GET /assets/webapp.db
```

Downloaded the SQLite database — contained plaintext and weakly hashed user passwords.  
Used `hashcat` to crack MD5 hash:
```bash
hashcat -a 0 -m 0 5f4dcc3b5aa765d61d8327deb882cf99 /usr/share/wordlists/rockyou.txt
# Result: password
```

**Flag obtained:** ✅

---

### A03 — Injection (Command Injection)

**Task:** Exploit a command injection vulnerability in a ping utility.

Input field passed user input directly to OS:
```python
os.system("ping -c 4 " + user_input)
```

Injected payload:
```
; cat /etc/passwd
```

Full `/etc/passwd` file returned in response.  
**Flag obtained:** ✅

---

### A05 — Security Misconfiguration

**Task:** Access a default admin account on a Gitea instance.

Credentials: `administrator` / `administrator` (default, unchanged)

**Lesson:** Default credentials on admin interfaces are one of the most common and easily exploited misconfigurations in real-world environments.  
**Flag obtained:** ✅

---

### A07 — Identification & Authentication Failures

**Task:** Exploit weak session cookie to access another user's account.

Observed session cookie: `cookie=dXNlcg==`  
Base64 decoded: `user`  
Re-encoded `admin`: `YWRtaW4=`  
Replaced cookie — gained admin access.

**Lesson:** Session tokens must be cryptographically random — never use predictable or guessable values like encoded usernames.  
**Flag obtained:** ✅

---

### A09 — Security Logging & Monitoring Failures

**Task:** Analyse application logs to identify a brute-force attack and the compromised account.

Reviewed access logs — identified 1,400+ rapid POST requests to `/login` from a single IP against one account.  
**Lesson:** Without monitoring and alerting on anomalous patterns, attacks go undetected until damage is done.

---

## Room Completion Summary

| Category | Task | Status |
|---|---|---|
| A01 — Broken Access Control | IDOR on note_id | ✅ |
| A02 — Cryptographic Failures | Exposed database | ✅ |
| A03 — Injection | Command injection | ✅ |
| A05 — Security Misconfiguration | Default credentials | ✅ |
| A07 — Auth Failures | Weak session cookie | ✅ |
| A09 — Logging Failures | Log analysis | ✅ |

---

## Key Takeaway

> The OWASP Top 10 is not a theoretical list — every category has straightforward, practical attack techniques that work against poorly secured real-world applications. Understanding all 10 categories is the baseline for any web application security tester.

---

## References
- [TryHackMe — OWASP Top 10 Room](https://tryhackme.com/room/owasptop10)
- [OWASP Top 10 — 2021](https://owasp.org/Top10/)
