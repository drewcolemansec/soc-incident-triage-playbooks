# Playbook: SSH Brute-Force Attempt (High)

## 1) Alert Summary
**What it means:**  
Multiple failed SSH login attempts from the same IP within a short time window, indicating password guessing or credential stuffing.

**Typical goal of attacker:**  
Gain access to a valid account.

---

## 2) Immediate Triage Questions (60 seconds)
- Is this activity still ongoing?
- Is the target system internet-facing?
- Is there any successful login from the same IP after the failures?
- Is the username a real account or “invalid user” attempts?

---

## 3) Data to Review (Evidence Checklist)
- Time window of attempts (start/end)
- Source IP address + count of failures
- Target host (if available)
- Usernames attempted
- Any correlated successful logins (same IP/user)
- Prior history of this IP in logs

---

## 4) Validation / True Positive Checks
**More likely true positive if:**
- High volume attempts across multiple usernames
- “invalid user” attempts and common admin names
- Same IP also shows scanning or other suspicious activity
- A successful login occurs after failures

**More likely benign if:**
- Known internal IP / corporate VPN endpoint
- A user fat-fingered password repeatedly from normal IP
- Activity aligns with a known test environment

---

## 5) Severity & Escalation
**Keep as High** if:
- Attempts are high volume or repeated
- Internet-facing host is targeted
- Any sign of success after failures

**Escalate to Incident** if:
- Successful login occurred from the same IP
- Privileged account targeted or accessed
- Repeat attacker IP across days

---

## 6) Recommended Actions
- Block / rate-limit source IP (if applicable)
- Force password reset if a valid account is suspected
- Enable/verify MFA where possible
- Confirm SSH hardening (disable password auth, use keys)
- Add monitoring for repeated attempts and success-after-failures

---

## 7) Documentation (What to write in the ticket)
- Alert type + timestamp
- Source IP + failure count + time window
- Usernames attempted
- Any correlated success events
- Actions taken (blocked IP, reset password, escalated, etc.)
- Final disposition: True Positive / Benign / Needs Follow-up
