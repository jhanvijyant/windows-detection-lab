# Lab Setup

## Network
| Host | Role | IP |
|---|---|---|
| pfSense/OPNsense (optional) | Egress control | 10.10.10.1 |
| Windows endpoint | Target | 10.10.10.20 |
| Analysis VM | Malware analysis | 10.10.10.30 |
| SIEM (Wazuh/Elastic) | Telemetry | 10.10.10.40 |
| Attacker (Kali/Parrot) | Offense | 10.10.10.50 |

Use an internal or host-only network with no route to your LAN or the internet.

## Build order
1. Create the isolated network and snapshot every VM before running anything.
2. Install Sysmon with a maintained config (e.g., `sysmon-modular`). Store the exact config version here.
3. Enable PowerShell Script Block Logging and command-line process auditing.
4. Deploy the Wazuh agent or Winlogbeat and confirm events reach the SIEM.
5. Run one Atomic Red Team test (e.g., T1059.001) and confirm the event appears.

## Snapshot policy
- `clean-base`: fresh OS, no tools
- `telemetry-ready`: Sysmon and log forwarding working
- `pre-sample`: taken immediately before each malware run

## Versions
Record OS build, Sysmon version, SIEM version, and config hash here.
