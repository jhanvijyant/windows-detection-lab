<div align="center">

# Windows Endpoint Detection Lab

**Attack behavior → Sysmon telemetry → Sigma detection**

![Platform](https://img.shields.io/badge/Platform-Windows%2011-0078D6?logo=windows&logoColor=white)
![Telemetry](https://img.shields.io/badge/Telemetry-Sysmon-5C2D91)
![ATT%26CK](https://img.shields.io/badge/MITRE%20ATT%26CK-T1033-E63946)
![Rules](https://img.shields.io/badge/Detection-Sigma-1F6FEB)
![Status](https://img.shields.io/badge/Status-In%20Progress-F59E0B)

</div>

---

##  What this project shows

An isolated Windows 11 lab where I **simulate an attacker**, **capture what Sysmon sees**, and **write a Sigma rule** to detect it. Every step is documented so it can be reproduced.

| Skill | Evidence in this repo |
|---|---|
| Lab building (isolation, snapshots) | [`lab/README.md`](lab/README.md) |
| Endpoint telemetry (Sysmon) | Event ID 1 captured, see test note |
| Adversary simulation | Atomic Red Team, T1033 test 1 |
| Detection engineering | [`t1033_user_discovery_from_cmd.yml`](detections/sigma/t1033_user_discovery_from_cmd.yml) |
| Test documentation | [`T1033-1 test note`](detections/tests/T1033-1_system_owner_user_discovery.md) |
| ATT&CK coverage tracking | [`coverage-layer.json`](navigator/coverage-layer.json) |

---

## WORKFLOW

```mermaid
flowchart LR
    A[ Atomic Red Team<br/>T1033 test 1] --> B[ Windows 11 endpoint<br/>isolated Host-only network]
    B --> C[Sysmon<br/>Event ID 1: Process Create]
    C --> D[Analyze process tree<br/>cmd.exe → find.exe]
    D --> E[Sigma rule<br/>cmd.exe discovery commands]
    E --> F[Test + benign check<br/>next step]
```

---

## 🔬 Detection: T1033 discovery from `cmd.exe`

The rule flags `cmd.exe` launching built-in user and session discovery commands:

- **Binaries:** `whoami`, `quser`, `qwinsta`, `wmic`, `find`, `findstr`
- **Command lines:** `useraccount get`, `find /v "console"`, `qwinsta /server`

**Evidence from the lab:** Sysmon recorded `find.exe` started by `cmd.exe` with command line `find /v "console"`, which matches the T1033 test's session-enumeration step.

> **Known limitations**
> - Admins and login scripts use these same commands, so benign matches are expected.
> - Running the same commands from PowerShell, or renaming a binary, bypasses the rule.

---

##  Project status

| Milestone | Status |
|---|---|
| Isolated Windows 11 endpoint (Host-only network) | ✅ Done |
| Sysmon install and Event ID 1 capture | ✅ Done |
| Atomic Red Team T1033 test 1 executed | ✅ Done |
| Attack evidence captured in Sysmon | ✅ Done |
| Sigma rule written | ✅ Done |
| Benign-activity false-positive test | ✅ Done  |
| SIEM integration (Wazuh) |  ✅ Done |
| Malware family analysis report |  ✅ Done|

---

##  Repository layout

```
├── lab/                    Network map, build order, snapshot policy
├── detections/
│   ├── sigma/              Sigma rules
│   ├── tests/              Per-test evidence and false-positive notes
│   └── yara/               YARA rules (planned)
├── docs/analysis-reports/  Malware analysis report template
├── navigator/              ATT&CK Navigator coverage layer
└── blog/                   Write-ups (planned)
```

---

##  Tools used

**Sysmon** (SwiftOnSecurity config) · **Atomic Red Team** · **Sigma** · **VirtualBox** · **Windows 11** · **MITRE ATT&CK** · **Wazuh** (planned)

---

## Safety

- No live malware is stored in this repository.
- Attack tests run only on an isolated Host-only VM, with Defender exclusions limited to the lab folder.

---

##  Next steps


1. Convert the Sigma rule to my SIEM's query language (SPL, KQL, or Elastic).
2. Add a second ATT&CK technique and its rule.
3. Analyze one malware family from a public sample source and write the report.

---


</div>
![Atomic test details]("C:\Users\jhanv\Downloads\attack1.png")
*Atomic Red Team T1033 test 1, with the command set and description.*

![Sysmon event list]("C:\Users\jhanv\Downloads\attack2.png")<img width="350" height="260" alt="attack3" src="https://github.com/user-attachments/assets/4d751741-7435-4343-8e7a-6a36e600aaaf" />

*Sysmon Event ID 1 (Process Create) events captured on the Windows 11 endpoint.*

