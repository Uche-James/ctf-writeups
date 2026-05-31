# 11 — HackTheBox: Weak Authentication Challenge

| | |
|---|---|
| **Platform** | HackTheBox |
| **Challenge** | Weak RSA / Authentication Bypass (Web Challenge) |
| **Category** | Identification & Authentication Failures |
| **Difficulty** | 🟢 Easy |
| **OWASP** | A07:2021 — Identification and Authentication Failures |
| **Date** | May 2026 |

---

## What This Challenge Teaches

This challenge demonstrates how predictable or improperly implemented authentication tokens can be forged — allowing an attacker to authenticate as any user including administrators without valid credentials.

---

## Challenge Overview

The web application presents a login form. After authenticating, a session token is issued. The goal is to access the admin panel by forging a valid admin session token.

---

## Reconnaissance

### Step 1 — Login with test credentials
Registered a test account: `testuser` / `testpass123`

After login, observed the session cookie:
```
session=eyJ1c2VybmFtZSI6InRlc3R1c2VyIiwicm9sZSI6InVzZXIifQ==
```

### Step 2 — Decode the cookie
Base64 decoded:
```json
{"username":"testuser","role":"user"}
```

The session token is simply a Base64-encoded JSON object — **no cryptographic signing**.

---

## Exploitation

### Step 3 — Forge admin token
Modified the payload:
```json
{"username":"admin","role":"admin"}
```

Base64 encoded:
```
eyJ1c2VybmFtZSI6ImFkbWluIiwicm9sZSI6ImFkbWluIn0=
```

### Step 4 — Replace session cookie
In browser DevTools → Application → Cookies:
- Replaced `session` value with the forged token

### Step 5 — Reload the page
Page loaded as `admin` — admin panel accessible — flag retrieved ✅

---

## Why This Fails Catastrophically

The application:
- Uses Base64 encoding (not encryption) — trivially reversible
- Does not sign tokens — no way to detect tampering
- Trusts the `role` claim inside the token — user controls their own privilege level

This is equivalent to writing your name and role on a piece of paper and handing it to a bouncer who just reads it without checking ID.

---

## Secure Token Implementation

| Approach | Description |
|---|---|
| **JWT with HS256** | Sign token with secret key — tampering detected on verification |
| **JWT with RS256** | Asymmetric signing — private key signs, public key verifies |
| **Opaque session tokens** | Random token stored server-side — no client-readable data |
| **Never trust client claims** | Role and privilege data must be stored and validated server-side |

---

## Key Takeaway

> Session tokens must be cryptographically signed or opaque. Any token containing user-controlled data (role, username, privileges) without a valid signature can be forged. Use proven libraries — never implement token handling from scratch.

---

## References
- [HackTheBox](https://www.hackthebox.com)
- [OWASP — A07:2021 Auth Failures](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)
- [PortSwigger — JWT Attacks](https://portswigger.net/web-security/jwt)
