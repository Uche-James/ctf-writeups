# 06 — Unprotected Admin Panel

| | |
|---|---|
| **Platform** | PortSwigger Web Security Academy |
| **Lab** | Unprotected admin functionality |
| **Category** | Broken Access Control |
| **Difficulty** | 🟢 Apprentice |
| **OWASP** | A01:2021 — Broken Access Control |
| **Date** | May 2026 |

---

## What This Lab Teaches

Admin panels that rely on obscurity rather than proper authorisation are trivially accessible once the URL is discovered — via robots.txt, directory brute-forcing, or JS source review.

---

## Reconnaissance

Checked `robots.txt`:
```
GET /robots.txt
```

Response:
```
User-agent: *
Disallow: /administrator-panel
```

robots.txt inadvertently **reveals the admin panel path** to any attacker who checks it.

---

## Exploitation

```
GET /administrator-panel
```

Admin panel loaded with **no authentication challenge**. Deleted target user `carlos` — lab solved ✅

---

## Lessons Learned

1. **Security through obscurity is not security** — hidden URLs are discoverable
2. **robots.txt should never list sensitive paths** — it is a public document
3. **Every admin endpoint must enforce authentication AND authorisation independently**

---

## References
- [PortSwigger — Access Control](https://portswigger.net/web-security/access-control)
