# 04 — Stored XSS in Blog Comments

| | |
|---|---|
| **Platform** | PortSwigger Web Security Academy |
| **Lab** | Stored XSS into HTML context with nothing encoded |
| **Category** | Cross-Site Scripting (XSS) — Stored |
| **Difficulty** | 🟢 Apprentice |
| **OWASP** | A03:2021 — Injection |
| **Date** | May 2026 |

---

## What This Lab Teaches

Stored XSS (also called Persistent XSS) is more dangerous than Reflected XSS because the malicious payload is saved in the database and served to every user who views the affected page — not just users who click a crafted link.

---

## Lab Overview

The application has a blog with a comments feature. Comments are stored and displayed to all visitors. The comment field does not sanitise input before storing or rendering it.

**Goal:** Inject a payload into a blog comment that executes `alert(1)` when any user views the post.

---

## Reconnaissance

1. Navigated to a blog post with a comment form
2. Submitted a test comment: `hello world`
3. Viewed the page — `hello world` appeared in the comments section
4. Inspected source — comment rendered directly as HTML with no encoding
5. Submitted `<b>bold test</b>` — rendered as **bold text** in the browser
6. Confirmed: HTML tags are not stripped or encoded — stored XSS is possible

---

## Exploitation

### Payload
```javascript
<script>alert(1)</script>
```

### Steps
1. Fill in the comment form:
   - **Name:** Tester
   - **Email:** test@test.com
   - **Comment:** `<script>alert(1)</script>`
2. Submit the comment
3. Navigate back to the blog post
4. **Result:** `alert(1)` executes immediately on page load — affecting every visitor

Lab solved ✅

---

## Stored vs Reflected XSS — Key Difference

| | Reflected | Stored |
|---|---|---|
| **Where payload lives** | URL parameter | Database |
| **Who is affected** | Only victims who click the crafted link | Every user who views the page |
| **Persistence** | Gone after one request | Permanent until deleted |
| **Severity** | High | Critical |

---

## Real-World Impact

A stored XSS payload on a high-traffic page could:
- Steal session cookies from thousands of users simultaneously
- Redirect all visitors to a phishing page
- Silently perform actions on behalf of every authenticated visitor (CSRF-style)
- Deploy a keylogger that captures passwords entered on the site

---

## Key Takeaway

> Stored XSS scales — one injection affects every future visitor. Output encoding at render time AND input sanitisation at storage time are both required defences.

---

## References
- [PortSwigger — Stored XSS](https://portswigger.net/web-security/cross-site-scripting/stored)
