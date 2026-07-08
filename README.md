# RDP Brute-Force Detection with Wazuh + Sysmon

**Project 1** in a hands-on home SOC lab series. This project builds **host-based** detection using Wazuh and Sysmon on a Windows 10 endpoint, and validates it by performing a real RDP brute-force attack from Kali against the endpoint and confirming the resulting failed and successful logons are correctly detected and alerted on in the Wazuh SIEM dashboard.

> This is the first project in the series. Project 2 (see the [suricata-wazuh-ids-lab](../suricata-wazuh-ids-lab) repo) builds on this by shifting to **network-based** detection with Suricata, watching the traffic itself rather than endpoint logs.

---

## Lab Topology

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Attacker | `10.37.1.115/24` |
| Ubuntu 24.04 | Wazuh Server | `10.37.1.116/24` |
| Windows 10 | Victim (Wazuh Agent + Sysmon) | `10.37.1.113/24` |
| Metasploitable2 | Victim 2 (Project 2 target) | `10.37.1.114/24` |

All machines run in VirtualBox on an **Internal Network** named `SOClab` (`10.37.1.0/24`). The Windows 10 endpoint runs the Wazuh agent alongside Sysmon for enhanced Windows event logging, forwarding logs to the Wazuh manager on the Ubuntu server for analysis and alerting.

---

## Tools Used

### Hydra
Hydra is an open-source, parallelized login-cracking tool that supports brute-force and dictionary attacks against numerous network protocols and services, including RDP, SSH, FTP, and HTTP forms. It works by systematically trying combinations of usernames and passwords against a target service until a valid combination is found or the list is exhausted.

**Role in this project:** Hydra was run from Kali against the Windows 10 endpoint's RDP service (port 3389), using a username and password wordlist, to simulate a real-world credential brute-force attack. This generated the failed-authentication traffic that Wazuh was configured to detect, and ultimately recovered a valid credential pair.

### xfreerdp
`xfreerdp` is the command-line RDP (Remote Desktop Protocol) client bundled with FreeRDP, an open-source implementation of the RDP protocol. It allows a Linux system to initiate remote desktop sessions to Windows machines.

**Role in this project:** Once Hydra recovered valid credentials, `xfreerdp` was used from Kali to establish an actual authenticated RDP session to the Windows 10 endpoint, confirming full remote access was achieved — mirroring what an attacker would do after a successful brute-force.

### Sysmon
Sysmon (System Monitor) is a Windows system service and device driver from the Microsoft Sysinternals suite that logs detailed system activity to the Windows Event Log — including process creation, network connections, and logon events — far beyond what default Windows auditing captures.

**Role in this project:** Sysmon was installed on the Windows 10 endpoint to provide the Wazuh agent with rich, detailed telemetry on logon activity, giving Wazuh's detection rules the visibility needed to distinguish between failed brute-force attempts and a successful attacker logon.

### Wazuh
Wazuh is a free, open-source security platform that unifies XDR (Extended Detection and Response) and SIEM (Security Information and Event Management) capabilities. It collects, indexes, and analyzes log and telemetry data from monitored endpoints (agents) and applies detection rules to generate actionable security alerts, viewable through a centralized dashboard.

**Role in this project:** Wazuh served as the central detection and alerting platform for this project. The Wazuh manager (running on the Ubuntu server) received logon event telemetry from the Windows 10 agent and applied built-in detection rules to identify both failed RDP logon attempts (rule `60122`) and successful/suspicious logons (rules `60118` and `92657`), surfacing them in the Wazuh dashboard for review.

---

## Methodology

1. **RDP setup** — enabled Remote Desktop on the Windows 10 endpoint, opened the firewall rule, and confirmed the service was listening on port 3389.
2. **Brute-force attack** — ran Hydra from Kali against the Windows 10 RDP service with a username/password wordlist, recovering a valid credential pair.
3. **Authenticated access** — used the recovered credentials with `xfreerdp` to establish a live remote desktop session, confirming full compromise.
4. **Detection validation** — confirmed both the failed brute-force attempts and the final successful logon were captured and correctly alerted on in the Wazuh dashboard.

---

## Screenshots & Walkthrough

### 1. RDP Setup on Windows 10

**`RDP.png`**
![Enabling RDP on Windows 10](RDP.png)
PowerShell commands run on the Windows 10 endpoint to prepare it as a target: creating a test user account (`y2z3`), enabling Remote Desktop by disabling the `fDenyTSConnections` registry key, enabling the Remote Desktop firewall rule group, and confirming the `TermService` (Remote Desktop Services) is running and listening on port 3389 via `Test-NetConnection`.

---

### 2. Brute-Force Attack

**`hydra.png`**
![Hydra brute-forcing RDP credentials](hydra.png)
Hydra run from Kali (`hydra -L users.txt -P passwords.txt -t 1 -W 3 rdp://10.37.1.113`) against the Windows 10 endpoint's RDP service. Hydra successfully recovers a valid credential pair — username `y2z3`, password `SocLab2026!` — demonstrating a successful brute-force attack against a weak password.

---

### 3. Authenticated RDP Access

**`rdp2.png`**
![Early xfreerdp connection attempts](rdp2.png)
Initial `xfreerdp` connection attempts from Kali using the recovered credentials. These early attempts show connection warnings and a certificate verification failure (expected, since the target uses a self-signed certificate) followed by a connection timeout — reflecting the trial-and-error typical of establishing an RDP session against a lab target.

**`rdp3.png`**
![Successful RDP session on Windows 10](rdp3.png)
A successful `xfreerdp` session, showing an active remote desktop connection to the Windows 10 endpoint. Commands run inside the session (`hostname`, `ipconfig`) confirm full interactive access to the target machine as the compromised user, completing the attack chain from brute-force to hands-on-keyboard access.

---

### 4. Detection Validation — Failed Authentication

**`failed_1.png`**
![Wazuh dashboard showing 100 failed authentication events](failed_1.png)
The Wazuh dashboard, filtered for `agent.name: "WIN10-VICTIM"` and `rule.groups: "authentication_failed"`, showing **100 total failed authentication events** captured during the Hydra brute-force attack, all classified under the "Account Access Removal" MITRE ATT&CK technique and none reaching a high alert level individually — consistent with a brute-force pattern of many low-severity failed attempts.

**`failed2.png`**
![Wazuh events list of individual failed logon attempts](failed2.png)
The underlying event list behind the dashboard above, showing individual **"Logon Failure - Unknown user or bad password"** alerts (rule `60122`, level 5) generated for each failed credential guess Hydra made against the Windows 10 endpoint — direct evidence of the brute-force attempt at the log level.

---

### 5. Detection Validation — Successful Authentication

**`auth_succs_1_.png`**
![Wazuh dashboard showing 10 successful authentication events](auth_succs_1_.png)
The Wazuh dashboard, filtered for `rule.groups: "authentication_success"`, showing **10 successful authentication events** on the Windows 10 endpoint — the moment(s) the brute-forced credentials were used to actually log in, both via the initial credential validation and the subsequent `xfreerdp` sessions.

**`auth_success_2_.png`**
![Wazuh events list of successful logons including RDP-specific detection](auth_success_2_.png)
The underlying event list showing two distinct alert types: standard **"Windows Workstation Logon Success"** events (rule `60118`, level 3), and a more specific, higher-severity alert — **"Successful Remote Logon Detected - possible pass-the-hash attack - Possible RDP connection"** (rule `92657`, level 6) — which correctly flagged the successful RDP logon by the `y2z3` account as suspicious, demonstrating Wazuh's ability to distinguish a routine logon from a potentially attacker-driven remote access event.

---

## Results Summary

| Stage | Outcome |
|---|---|
| RDP enabled on target | Confirmed via `Test-NetConnection` on port 3389 |
| Brute-force executed | Hydra recovered valid credentials (`y2z3` / `SocLab2026!`) |
| Attacker access confirmed | Live `xfreerdp` session established, commands executed |
| Failed-attempt detection | 100 failed logons captured, rule `60122` fired per attempt |
| Successful-attempt detection | 10 successful logons captured; suspicious RDP logon flagged by rule `92657` |

This project demonstrates a complete host-based detection pipeline: **Windows Event Log (via Sysmon) → Wazuh Agent → Wazuh Manager → Dashboard**, validated against a real brute-force attack and successful unauthorized RDP access, including a rule specifically tuned to flag the suspicious remote logon pattern.
