# Windows Endpoint Detection Lab: T1033 Discovery

A small, isolated Windows endpoint lab for generating attacker behavior with Atomic Red Team, capturing it with Sysmon, and writing a Sigma detection for it.

## What this demonstrates
- Building an isolated Windows 11 endpoint lab in VirtualBox (Host-only network, snapshots)
- Deploying Sysmon with the SwiftOnSecurity configuration and verifying Event ID 1 (Process Create) capture
- Running MITRE ATT&CK T1033 (System Owner/User Discovery) test 1 with Atomic Red Team
- Analyzing the resulting process telemetry and writing a Sigma rule for it
- Documenting test evidence in a repeatable format

## Current status

| Item | Status |
|---|---|
| Isolated Windows 11 endpoint (Host-only network) | Done |
| Sysmon install and Event ID 1 capture | Done |
| Atomic Red Team T1033 test 1 executed | Done |
| Evidence captured (cmd.exe to find.exe, `find /v "console"`) | Done |
| Sigma rule for T1033 discovery from cmd.exe | Written, not yet validated |
| Benign-activity false-positive test | Pending |
| SIEM integration (Wazuh) | Pending |
| Malware family analysis report | Pending |

## Detection: T1033 discovery commands spawned from cmd.exe

Rule: [`detections/sigma/t1033_user_discovery_from_cmd.yml`](detections/sigma/t1033_user_discovery_from_cmd.yml)

The rule flags `cmd.exe` launching built-in user and session discovery commands (`whoami`, `quser`, `qwinsta`, `wmic`, `find`, `findstr`), and command lines that filter session output.

Known limitations:
- Admins and login scripts use the same commands, so benign activity is expected to match.
- Renaming a binary, or running the same commands from PowerShell instead of cmd.exe, bypasses the rule.

## Evidence

Test evidence is in [`detections/tests/T1033-1_system_owner_user_discovery.md`](detections/tests/T1033-1_system_owner_user_discovery.md). Sysmon Event ID 1 showed:
- `find.exe` started by `cmd.exe`
- CommandLine: `find /v "console"`

## Repository layout

| Path | Contents |
|---|---|
| `lab/` | Lab network map, build order, snapshot policy |
| `detections/sigma/` | Sigma rules |
| `detections/tests/` | Per-test evidence and false-positive notes |
| `detections/yara/` | YARA rules (planned) |
| `docs/analysis-reports/` | Malware analysis report template |
| `navigator/` | ATT&CK Navigator coverage layer |
| `blog/` | Write-ups (planned) |

## Safety
- No live malware is stored in this repository.
- Attack tests run only in an isolated Host-only network VM, with Defender exclusions limited to the lab.

## Next steps
1. Run a benign-activity test and record false positives in the test note.
2. Convert the Sigma rule to a SIEM query language (SPL, KQL, or Elastic).
3. Add a second ATT&CK technique and rule.
4. Analyze one malware family from a public sample source and write the report.
