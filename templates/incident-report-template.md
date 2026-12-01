# IR-XX: [Short Incident Title]

| Field | Value |
|---|---|
| **Date / Time Detected** | YYYY-MM-DD HH:MM (timezone) |
| **Analyst** | [Your name] |
| **Severity** | Low / Medium / High / Critical |
| **Status** | Open / Contained / Resolved |
| **Affected Hosts** | [hostname / IP] |
| **MITRE ATT&CK** | [Tactic] – [Technique ID: Name] |
| **Wazuh Rule(s)** | [Rule ID – Level – Description] |

---

## Executive Summary

<!-- 2–3 sentences for a non-technical reader: what happened, what was affected, and the outcome. Write this LAST. -->

---

## Attack Simulation (Lab Context)

<!-- Lab-only section. What you ran from Kali and why. In a real incident you wouldn't know this up front. -->

- **Objective:**
- **Tools / commands used:**

```bash
# commands here
```

---

## 1. Preparation

<!-- What was in place before the attack: Wazuh agent deployed, which logs were collected (Security, Sysmon, etc.), relevant rules, baseline config. -->

---

## 2. Identification

<!-- How the activity was detected and confirmed as malicious. -->

**Detection source:** <!-- Wazuh alert, dashboard review, manual hunt -->

**Alerts fired:**

| Time | Rule ID | Level | Description |
|---|---|---|---|
| | | | |

<!-- If nothing fired, say so. A detection gap is a valuable finding. -->

**Analysis:**

<!-- Which logs you examined, what they showed, and how you ruled out a false positive. -->

**Indicators of Compromise (IOCs):**

| Type | Value | Notes |
|---|---|---|
| Source IP | | |
| Account | | |
| Process / File | | |

---

## 3. Containment

<!-- Short-term actions to stop the spread: block the IP, disable the account, isolate the host. -->

---

## 4. Eradication

<!-- Remove the threat: delete malicious files, kill persistence, reset credentials, patch the weakness. -->

---

## 5. Recovery

<!-- Restore normal operation and verify: re-enable services, confirm no recurrence, monitor for X time. -->

---

## 6. Lessons Learned

- **What worked:**
- **What didn't / detection gaps:**
- **Improvements:** <!-- new rule, tuning, hardening, logging changes -->

---

## Timeline

| Time | Event |
|---|---|
| | Attack started |
| | First alert fired |
| | Investigation began |
| | Contained |
| | Resolved |

---

## Evidence

Screenshots: [`screenshots/incidents/IR-XX/`](../screenshots/incidents/IR-XX/)
