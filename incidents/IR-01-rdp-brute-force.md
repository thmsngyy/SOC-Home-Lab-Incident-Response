# IR-01: RDP Brute Force and Account Compromise

| Field | Value |
|---|---|
| **Date / Time Detected** | 2026-12-02 01:08 EST |
| **Analyst** | thmsngyy |
| **Severity** | High |
| **Status** | Resolved |
| **Affected Host** | `DESKTOP-SESC4Q0` (agent `WIN-ENDPOINT`, 10.10.10.4) |
| **Compromised Account** | `jsmith` |
| **MITRE ATT&CK** | Discovery – T1046 Network Service Discovery; Credential Access – T1110.001 Password Guessing; Initial Access – T1078.003 Valid Accounts: Local Accounts |
| **Wazuh Rules** | 60122, **60204**, 92652, 61632 |

---

## Executive Summary

An attacker at 10.10.10.5 scanned the Windows endpoint, found Remote Desktop exposed, and guessed the password for the local account `jsmith` after 9 failed attempts. Wazuh raised a brute-force alert and recorded the successful logon within the same second. The attacker disconnected immediately and made no changes. The account was disabled, its password reset, and the source IP blocked.

---

## Attack Simulation (Lab Context)

Run from Kali (10.10.10.5). Kali's clock was ~3 minutes slow, so times below are from Wazuh.

```bash
nmap -Pn -sV -p 3389,445 10.10.10.4                 # 3389 open, 445 filtered
nxc rdp 10.10.10.4 -u jsmith -p passwords.txt       # 10-password list, correct one last
```

Result: `[+] DESKTOP-SESC4Q0\jsmith:Winter2026! (Pwn3d!)`

---

## 1. Preparation

- Wazuh agent and Sysmon running on the endpoint ([setup 03](../setup/03-windows-endpoint.md)).
- RDP enabled with a weak-password user `jsmith` in Remote Desktop Users.
- Windows default lockout policy: 10 failed attempts.

## 2. Identification

**Alerts fired:**

| Time | Rule ID | Level | Description |
|---|---|---|---|
| 01:08:08 | 60122 (×9) | 5 | Logon Failure – Unknown user or bad password |
| 01:08:08.812 | **60204** | **10** | Multiple Windows Logon Failures |
| 01:08:08.832 | 92652 | 6 | Successful Remote Logon Detected – User: jsmith – NTLM |
| 01:08:09.284 | 61632 | 12 | Sysmon – Suspicious Process – smss.exe (new session) |
| 01:08:11.576 | 67023 | 3 | Non service account logged off |

**Analysis:** Nine failures followed by a success from the same source within one second indicates automated password guessing, not a user error. The successful logon (Event 4624) showed:

| Field | Value |
|---|---|
| Source IP | 10.10.10.5 |
| Account | jsmith |
| Logon Type | 3 (network, RDP with NLA) |
| Workstation Name | blank (typical of attack tools) |
| Authentication | NTLM V2 |

`query user` showed no active jsmith session; the attacker logged off at 01:08:11.

**IOCs:**

| Type | Value |
|---|---|
| Source IP | 10.10.10.5 |
| Account | jsmith |
| Targeted Service | RDP (TCP 3389) |

## 3. Containment

```powershell
net user jsmith /active:no
New-NetFirewallRule -DisplayName "IR-01 Block 10.10.10.5" -Direction Inbound -RemoteAddress 10.10.10.5 -Action Block
```

## 4. Eradication

- No new local accounts (`Get-LocalUser`).
- No privilege escalation: jsmith not in Administrators (`net localgroup Administrators`).
- jsmith password reset to a strong value.

## 5. Recovery

- From 10.10.10.5, `nmap -Pn -p 3389 10.10.10.4` now returns **filtered**.
- Wazuh logged the response: 60111 (account disabled), 60110 (password reset).
- jsmith stays disabled until its owner sets a new password.

## 6. Lessons Learned

- **What worked:** Rule 60204 correlated the failures into a level-10 alert, and the successful logon was clearly linked to the same source.
- **Detection gaps:**
  - The port scan produced no alert (no network-level monitoring).
  - Creating the firewall block rule produced no alert (Windows Firewall logs not collected).
- **Noise:** The analyst's own `net user` commands triggered discovery alerts (92039, 92033); context is needed to separate admin from attacker activity.
- **Improvements:**
  - Enforce strong passwords and a lower lockout threshold (the default of 10 allowed 9 guesses).
  - Restrict RDP to trusted IPs or require a VPN/MFA.
  - Configure Wazuh active response to block a source IP automatically on rule 60204.
  - Sync all VMs to NTP; Kali's clock was ~3 minutes off.

---

## Timeline (EST, Wazuh time)

| Time | Event |
|---|---|
| ~00:57 | Port scan of 10.10.10.4 from 10.10.10.5 (no alert) |
| 01:08:08 | 9 failed RDP logons for jsmith, brute-force alert 60204 |
| 01:08:08 | Successful logon for jsmith from 10.10.10.5 |
| 01:08:11 | Attacker session logged off |
| 01:26:50 | jsmith disabled |
| ~01:27 | Firewall rule blocking 10.10.10.5 added |
| 01:28:10 | jsmith password reset |
| ~01:29 | Block verified from attacker host |

---

## Evidence

![Detection alerts](../screenshots/incidents/IR-01/01-detection.png)
![Response actions logged](../screenshots/incidents/IR-01/02-response.png)
