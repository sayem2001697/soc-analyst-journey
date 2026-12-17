# Investigation Report: Brute-Force Login Leading to Persistence

## Summary
An automated brute-force attack against the `admin` account on a Windows system succeeded on 2026-12-14. After logging in, the attacker gained special privileges, ran PowerShell, created a new local account named `support_helper`, and installed a new service named `UpdateHelper` for persistence. The same source IP, 203.0.113.50, had also been seen failing logins against a Linux server three days earlier. I assess this as a **confirmed compromise** of the `admin` account on the Windows system. Recommended response: isolate the system, block the source IP, remove the persistence, reset credentials, and escalate to Tier 2.

## Scope and data
- **Windows security log:** failed logins, a successful login, privilege assignment, process creation, account creation, and service installation.
- **Linux authentication log:** failed logins from the same source.
- **IP reputation lookup:** attempted, but the address is from a reserved documentation range, so the result is test data and is not used as evidence.
- **All data in this report is made up for practice.** The IP address comes from a reserved documentation range (203.0.113.0/24) and belongs to no real person or company.
- **Assumptions:** the two logs use the same time zone, and the Linux log year is 2026 (the Linux log format has no year). In real work I would confirm both.

## Timeline
| Date and time | Source | Event | Meaning |
|---|---|---|---|
| 2026-12-11 09:05:44 to 09:06:02 | Linux | 4 failed logins for `root` and `admin` from 203.0.113.50 | Earlier probing from the same source |
| 2026-12-14 03:12:01 | Windows | Failed login (4625), account `admin`, source 203.0.113.50 | First failure |
| 2026-12-14 03:12:03, :05, :07 | Windows | Failed logins (4625), same account and source | Repeated failures every two seconds |
| 2026-12-14 03:12:09 | Windows | Failed login (4625), same account and source | Last failure: 5 failures in 8 seconds |
| 2026-12-14 03:14:30 | Windows | Successful login (4624), account `admin`, source 203.0.113.50 | **Attacker gets in** |
| 2026-12-14 03:14:31 | Windows | Special privileges assigned (4672) | Elevated access |
| 2026-12-14 03:15:02 | Windows | Process created (4688): `powershell.exe` | Attacker runs a command shell |
| 2026-12-14 03:15:40 | Windows | Account created (4720): `support_helper` | Back-door account |
| 2026-12-14 03:18:09 | Windows | Service installed (7045): `UpdateHelper` | Persistence |

## Analysis
1. **The attack was automated.** Five failures in eight seconds, spaced two seconds apart, is too fast and too regular for a person.
2. **The attack succeeded.** A successful login (4624) for the same account and the same source followed the failures about two minutes later.
3. **The attacker acted immediately.** Within four minutes of logging in, the attacker had elevated privileges, started PowerShell, and created an account.
4. **The attacker planned to return.** A new account (`support_helper`) and a new service (`UpdateHelper`) both give a way back in, even if the `admin` password is reset.
5. **Same source, two systems.** The same IP failed logins on a Linux server three days earlier. This likely shows one attacker probing more than one system. I would confirm with more evidence.

## Indicators of compromise
| Type | Value | Note |
|---|---|---|
| IP address | 203.0.113.50 | Source of all failed and successful logins |
| Account | `support_helper` | Created by the attacker |
| Service | `UpdateHelper` | Installed by the attacker |
| Process | `powershell.exe` at 03:15:02 | Run after the attacker logged in |

## MITRE ATT&CK mapping
| Observed behavior | Technique |
|---|---|
| Repeated password guessing | T1110 Brute Force (Credential Access) |
| Logging in with the guessed password | T1078 Valid Accounts |
| PowerShell started after login | T1059.001 PowerShell (Execution) |
| New local account created | T1136.001 Create Account: Local Account (Persistence) |
| New service installed | T1543.003 Create or Modify System Process: Windows Service (Persistence) |

## Impact
- The `admin` account is compromised.
- The attacker had privileged access and a way to return.
- The logs show what was done, but not what data was accessed or changed. That is not known from this data.

## Recommended actions
1. **Contain:** isolate the Windows system from the network and block 203.0.113.50.
2. **Eradicate:** remove the `support_helper` account and the `UpdateHelper` service, and reset the `admin` password.
3. **Check other systems:** search for the same source IP on other systems, starting with the Linux server.
4. **Review:** find out which command PowerShell ran at 03:15:02, because the logs here do not show it.
5. **Escalate** to Tier 2 and notify the system owner.
6. **Prevent:** require multi-factor authentication, lock accounts after repeated failures, and alert when a success follows many failures.

## Confidence and limitations
- **Confidence: high** that the `admin` account was compromised, because the failed logins, the success, and the follow-on actions all line up in the Windows log.
- **Limitations:** the data is made up, the logs came from two sources only, there is no network traffic data, and the PowerShell command line was not available. Time zone and year were assumed.

## What I learned
- Find the first failure, the last failure, any success, and the source first.
- A success after many failures turns a noisy alert into an incident.
- Check what happens after the login: privileges, processes, new accounts, new services.
- Evidence must come from my own logs. A lookup tool gives hints, and my logs give proof.
- Say how confident I am, and say what I do not know.
