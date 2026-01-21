# Playbook: Off-Hours Login (Medium)

## 1) Alert Summary
**What it means:**  
A successful login occurred outside expected business hours. This is an anomaly that may be benign or may indicate unauthorized access.

---

## 2) Immediate Triage Questions (60 seconds)
- Is the user known to work odd hours?
- Is the source IP normal for this user?
- Did any failures occur before the success?
- Is there suspicious follow-up activity after login?

---

## 3) Data to Review (Evidence Checklist)
- Login timestamp and hour
- Username and source IP
- Prior login patterns (normal hours, normal IPs)
- Any failures preceding the login
- Any unusual activity after login

---

## 4) Validation / True Positive Checks
**More likely suspicious if:**
- New/unfamiliar IP
- Off-hours + new device/location
- Prior failures from same IP
- Unusual access right after login

**More likely benign if:**
- User commonly logs in during these hours
- Source IP matches normal home network/VPN
- No other suspicious behavior

---

## 5) Severity & Escalation
**Keep as Medium** unless additional indicators appear.  
**Escalate to High** if:
- New IP/device or unusual access patterns
- Correlated failed logins or other alerts

---

## 6) Recommended Actions
- Add to watchlist / monitor next activity
- If policy allows, confirm with user/manager
- Tighten access controls if repeated anomalies occur

---

## 7) Documentation (What to write in the ticket)
- Why it was flagged (off-hours)
- User/IP context and prior history
- Any correlated alerts
- Disposition and follow-up plan
