# 01 — SQL Injection: Login Bypass

| | |
|---|---|
| **Platform** | PortSwigger Web Security Academy |
| **Lab** | SQL injection vulnerability allowing login bypass |
| **Category** | SQL Injection |
| **Difficulty** | 🟢 Apprentice |
| **OWASP** | A03:2021 — Injection |
| **Date** | May 2026 |

---

## What This Lab Teaches

This lab demonstrates how SQL Injection can be used to bypass authentication entirely — without knowing a valid password. It represents one of the most critical and prevalent vulnerabilities in web applications and is ranked #1 in the OWASP Top 10 Injection category.

---

## Lab Overview

The application has a login form that constructs a SQL query using unsanitised user input. The backend query looks something like this:

```sql
SELECT * FROM users WHERE username = 'INPUT' AND password = 'INPUT'
```

Because user input is embedded directly into the query without parameterisation, an attacker can manipulate the query logic using SQL syntax characters.

---

## Reconnaissance

1. Navigated to the login page
2. Observed a standard username/password login form
3. Attempted login with a single quote `'` in the username field
4. Received a **500 Internal Server Error** — this confirms the input is being processed by a SQL parser and the application is vulnerable to SQL injection

> **Key indicator:** A 500 error on `'` input is a classic signal of unsanitised SQL query construction.

---

## Exploitation

### Goal
Log in as the `administrator` user without knowing the password.

### Payload
```
Username: administrator'--
Password: (anything)
```

### How It Works

The injected payload transforms the backend SQL query:

```sql
-- Original query:
SELECT * FROM users WHERE username = 'INPUT' AND password = 'INPUT'

-- After injection:
SELECT * FROM users WHERE username = 'administrator'--' AND password = 'anything'
```

The `--` sequence is a SQL comment — everything after it is ignored by the database. This effectively removes the password check from the query entirely.

The database executes:
```sql
SELECT * FROM users WHERE username = 'administrator'
```

Since a row exists for `administrator`, the query returns it — and the application logs the attacker in as that user.

### Steps
1. Enter `administrator'--` in the username field
2. Enter any value in the password field
3. Click Login
4. **Result:** Logged in as `administrator` — lab solved ✅

---

## Why This Works

SQL injection succeeds here because:
- User input is **concatenated directly** into the SQL query string
- The application does **not use parameterised queries** or prepared statements
- There is **no input sanitisation** stripping or escaping SQL special characters like `'` and `--`

---

## Real-World Impact

In a real application, this vulnerability would allow an attacker to:
- Log in as any user including administrators — without credentials
- Extract all user data from the database
- Modify or delete database records
- In some configurations — execute OS commands via the database

---

## Key Takeaway

> **Never concatenate user input into SQL queries.** Always use parameterised queries or prepared statements. This is a non-negotiable baseline for any application that touches a database.

### Secure Code Pattern

❌ Vulnerable:
```python
query = f"SELECT * FROM users WHERE username = '{username}' AND password = '{password}'"
```

✅ Secure:
```python
query = "SELECT * FROM users WHERE username = ? AND password = ?"
cursor.execute(query, (username, password))
```

---

## References
- [PortSwigger — SQL Injection](https://portswigger.net/web-security/sql-injection)
- [OWASP — A03:2021 Injection](https://owasp.org/Top10/A03_2021-Injection/)
