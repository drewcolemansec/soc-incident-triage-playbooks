# Playbook: Failed-to-Successful Login (High)

## 1) Alert Summary
**What it means:**  
Repeated authentication failures followed by a successful login from the same IP within a short time window. This may indicate the attacker eventually guessed or obtained valid credentials.

---

## 2) Immediate Triage Questions (60 seconds)
- Is the successful login associated with a real user account?
- Is the source IP new or unusual for this user?
- Did the success occur after multiple failures within the lookback window?
- Is there suspicious activity after login (new device, new location, odd access)?

---

## 3) Data to Review (Evidence Checklist)
- Failed attempts count + timestamps
- Successful login timestamp
- Username and source IP
- Prior login history for this user (normal IPs/hours)
- Any post-login activity (file access, privilege changes, new sessions)

---

## 4) Validation / True Positive Checks
**More likely true positive if:**
- New/unfamiliar IP for the user
- Login occurs off-hours
- Multiple usernames were attempted from same IP
- Post-login activity looks abnormal (new admin actions, unusual access)

**More likely benign if:**
- User confirms login attempt and password entry mistakes
- Source IP matches normal network/VPN
- Device/location matches past behavior

---

## 5) Severity & Escalation
**Keep as High** by default.  
**Escalate to Incident** if:
- Privileged account involved
- Unusual post-login actions
- Multiple success events from suspicious IPs

---

## 6) Recommended Actions
- Contact user / validate activity (if in scope)
- Force password reset
- Enable/verify MFA
- Revoke sessions/tokens if applicable
- Monitor for lateral movement indicators or repeated access

---

## 7) Documentation (What to write in the ticket)
- Timeline of failures → success
- Username and source IP
- Why it was considered suspicious (new IP/off-hours/etc.)
- Actions taken + disposition
