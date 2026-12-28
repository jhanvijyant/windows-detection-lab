# Detection Test: T1033-1 System Owner/User Discovery

- **Rule file:** Not written yet (planned: `detections/sigma/` rule for discovery commands spawned from `cmd.exe`)
- **ATT&CK technique:** T1033 System Owner/User Discovery
- **Test method:** Atomic Red Team, Invoke-AtomicRedTeam 2.3.0, atomics from `redcanaryco/atomic-red-team` (master), test number 1
- **Test command:** `Invoke-AtomicTest T1033 -TestNumbers 1 -PathToAtomicsFolder C:\AtomicRedTeam\atomic-red-team-master\atomics`
- **Test date / snapshot:** 12/27/2026, Windows 11 (`windows1`), snapshot `pre-atomic`
- **Network mode during test:** Host-only Adapter
- **Defender:** Real-time protection disabled for lab use (re-enable after the test)

## Positive test
- **Action performed:** Atomic test 1 ran `cmd.exe /C whoami`, `wmic useraccount get /ALL`, `quser`, `qwinsta`, and `find`/`findstr` pipelines to write `computers.txt` and `usernames.txt`.
- **Event observed:** Sysmon Event ID 1 (Process Create) for `find.exe`
  - Image: `C:\Windows\System32\find.exe`
  - ProcessId: 5452
  - CommandLine: `find  /v "console"`
  - CurrentDirectory: `C:\Users\vboxuser\AppData\...`
  - ParentImage: `C:\Windows\System32\cmd.exe`
  - ParentProcessId: 4544
- **Rule fired:** Not applicable yet (no rule written)
- **Time to alert:** Not applicable. Event time for the `find.exe` event was not captured in the screenshots.

## Benign / false-positive test
- **Activity run:** Not done yet.
- **Alerts generated:** Not applicable.
- **False positives found and fix applied:** Not applicable.

Note: during the lab session, Event ID 1 also showed normal Windows activity, for example `taskhostw.exe` started by `svchost.exe` (`-k netsvcs -p -s Schedule`). This is background noise that a rule must not match.

## Evasion notes
- **How an attacker could bypass this rule:** Running the same discovery commands directly from PowerShell, or renaming binaries, would avoid a rule that only looks at `cmd.exe` as the parent.
- **Residual risk:** A rule based only on `find /v` or `whoami` strings is easy to bypass and noisy in admin environments.

## Open items
- Capture the `whoami.exe` event (Image, CommandLine, ParentImage) from the same run. It was not confirmed in the screenshots.
- Capture the event timestamp for the `find.exe` event.
- Write a Sigma rule and run a benign-activity test before marking this complete.
