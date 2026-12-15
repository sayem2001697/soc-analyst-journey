# Windows Event Log Analysis Lab

## Goal
Learn to spot a brute force attack followed by persistence in Windows Security events, using a practice log file and Terminal on a Mac.

## Tools
- Terminal (grep, awk, sort, uniq)
- A made-up practice log in Windows Event ID style

## Safety
- The log is made-up practice data. It contains no real systems or people.
- The only IP address used is the reserved documentation address 203.0.113.50.
- No captures, real logs or private information are included in this repo.

## Event IDs I studied
| Event ID | Meaning | What it can show |
|---|---|---|
| 4625 | Failed logon | Password guessing |
| 4624 | Successful logon | The guess worked |
| 4672 | Special privileges assigned | Admin-level login |
| 4688 | Process created | A suspicious program started |
| 4720 | User account created | A secret new account (persistence) |
| 7045 | Service installed (System log) | A hidden service (persistence) |

I also learned the basics of Sysmon, which records more detail than the normal log: ID 1 (process created), ID 3 (network connection) and ID 11 (file created).

## Steps

### 1. Created a practice log
- **Did:** Made a text file of 11 events, one per line, with a time, Event ID, account, source address and result.
- **Saw:** Five 4625 events, then a 4624, 4672, 4688, 4720 and 7045.
- **Meaning:** The events tell a story: guessing, getting in, gaining power, running a program, creating an account and installing a service.

### 2. Caught the failed logons
```bash
grep "EventID=4625" windows-security.log
```
- **Saw:** 5 lines.
- **Meaning:** Five failed logons for the same account.

### 3. Counted failures by source address
```bash
grep "EventID=4625" windows-security.log | awk '{print $5}' | sort | uniq -c
```
- **Saw:** `5 Source=203.0.113.50`
- **Meaning:** All failures came from one outside address. This is a brute force pattern.

### 4. Checked whether the guessing worked
```bash
grep "203.0.113.50" windows-security.log | grep "EventID=4624"
```
- **Saw:** One successful logon from the same address, after the failures.
- **Meaning:** The attack succeeded.

### 5. Built the attacker timeline
```bash
grep "203.0.113.50" windows-security.log | awk '{print $2, $3}'
```
- **Saw:** After the 4624, one second later came 4672, then 4688, 4720 and 7045.
- **Meaning:** The attacker gained admin rights, ran a program, created an account and installed a service. The last two are persistence.

## What I learned
- Many 4625 failures from one outside address, then a 4624 success, means a likely successful brute force.
- 4672, 4688, 4720 and 7045 after that show what the attacker did next.
- `awk` cuts each line into numbered columns, so `$5` means the fifth column.
- The "Catch, Cut, Sort, Count" chain works on any log: grep, awk, sort, uniq -c.
- A parent process is the program that started another one. Word starting PowerShell is a red flag.
- A good first response is to contain (block the address, disable the fake account), report it, and keep the logs as evidence. Logs are never deleted.

## What confused me
- Which `$` number matches which column in awk. Writing the line out with the numbers underneath helped.
- Parent versus child process. The parent is the one that "gives birth" to the other.

## Next
- Learn Active Directory basics and the difference between NTLM and Kerberos.
- Learn PowerShell basics for investigating a Windows machine.
