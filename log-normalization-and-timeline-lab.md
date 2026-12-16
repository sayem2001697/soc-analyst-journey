# Log Normalization and Timeline Lab

## Goal
Combine a Linux authentication log and a Windows-style security log into one timeline, and follow a single attacker IP across both.

## Tools
- Terminal (`awk`, `sort`, `grep`)

## Safety
- Both logs are **made up** for practice. They are not real data.
- Only the reserved example address `203.0.113.50` is shown below. Other internal addresses in my practice files are left out.

## The problem
The two logs write time in different styles:

| Log | Time style |
|---|---|
| Linux auth log | `Dec 11 09:05:44` (month, day, time, **no year**) |
| Windows-style log | `2026-12-14 03:12:01` (year-month-day, time) |

They cannot be sorted together until they use the same format.

## Steps

### 1. Normalize and merge the logs
A small script turns the Linux month name into a number, adds the year, labels each line with its source, and sorts everything by time.
```bash
./make_timeline.sh > timeline.txt
wc -l timeline.txt
```
- **Saw:** 19 lines in one list, in time order, each starting with `YYYY-MM-DD hh:mm:ss` and labelled `linux` or `windows`.
- **Meaning:** Two logs became one timeline. I assumed the year is 2026 and that both logs use the same time zone. In real work I would confirm both.

### 2. Follow one attacker IP across both logs
```bash
grep "203.0.113.50" timeline.txt
grep -c "203.0.113.50" timeline.txt
```
- **Saw:** 14 lines:
```
2026-12-11 09:05:44 | linux   | Failed password for root from 203.0.113.50
2026-12-11 09:05:47 | linux   | Failed password for root from 203.0.113.50
2026-12-11 09:05:51 | linux   | Failed password for root from 203.0.113.50
2026-12-11 09:06:02 | linux   | Failed password for admin from 203.0.113.50
2026-12-14 03:12:01 | windows | EventID=4625 Account=admin Result=Failed
2026-12-14 03:12:03 | windows | EventID=4625 Account=admin Result=Failed
2026-12-14 03:12:05 | windows | EventID=4625 Account=admin Result=Failed
2026-12-14 03:12:07 | windows | EventID=4625 Account=admin Result=Failed
2026-12-14 03:12:09 | windows | EventID=4625 Account=admin Result=Failed
2026-12-14 03:14:30 | windows | EventID=4624 Account=admin Result=Success
2026-12-14 03:14:31 | windows | EventID=4672 Account=admin Result=SpecialPrivileges
2026-12-14 03:15:02 | windows | EventID=4688 Account=admin Result=powershell.exe
2026-12-14 03:15:40 | windows | EventID=4720 Account=support_helper Result=AccountCreated
2026-12-14 03:18:09 | windows | EventID=7045 Account=admin Result=UpdateHelper
```
- **Meaning:** The same IP failed on the Linux server, then failed five times on Windows, then **succeeded**, got special privileges, ran PowerShell, created a new account and installed a new service. That is brute force followed by persistence, visible only because the logs were combined.

## What I learned
- Different logs write time differently, so I normalize them before comparing.
- The Linux log has no year and neither log shows a time zone, so I must state my assumptions.
- Filtering a timeline by one indicator (an IP) shows the whole attack story.
- The same IP in two logs is a strong lead that one attacker touched two systems, which I would confirm with more evidence.

## What confused me
- The Linux and Windows lines would not sort together at first because their time formats did not match. Adding the year and using one date format fixed it.

## Next
- Look up the attacker IP in a reputation service and record what I find.
- Write a short finding: what happened, when, who, impact and action.
