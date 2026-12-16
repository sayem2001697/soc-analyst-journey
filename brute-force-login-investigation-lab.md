# Brute-Force Login Investigation Lab

## Goal
Investigate a brute-force login case from start to finish using a log file, and write the result as a short finding.

## Tools
- Terminal (grep, head, tail)
- A practice Windows security log (made-up data)
- A public IP reputation lookup tool

## Safety
- All data in this lab is made up.
- The IP address is from a reserved documentation range (203.0.113.0/24), so it belongs to no real person or company.
- No real systems, accounts, or networks were involved.

## Steps

### 1. Find the failed logins
- **Did:** Searched the log for failed-login events (event ID 4625).
- **Saw:** Five failures for the account `admin` between 03:12:01 and 03:12:09.
- **Meaning:** Five attempts in eight seconds is too fast for a human. It points to an automated tool.

### 2. Find the first and last failure
- **Did:** Used `head -1` and `tail -1` on the filtered lines.
- **Saw:** First failure 03:12:01, last failure 03:12:09.
- **Meaning:** This gives the start and end of the attack window.

### 3. Check for a success
- **Did:** Searched the log for successful logins (event ID 4624) for the same account.
- **Saw:** A success at 03:14:30, about two minutes after the last failure.
- **Meaning:** Failures followed by a success from the same source means the attacker probably got in.

### 4. Identify the source
- **Did:** Read the source IP from the failed and successful events.
- **Saw:** All of them came from 203.0.113.50.
- **Meaning:** One source IP for every event ties the attempts and the success to the same actor.

### 5. Look up the IP
- **Did:** Looked up the IP in a public reputation tool.
- **Saw:** The tool showed a banner saying the address is reserved and that its reports are for testing only.
- **Meaning:** Reports on a reserved address are test data, not evidence. Evidence must come from my own logs. I read the banner first and the numbers second.

### 6. Check what happened after the login
- **Did:** Read the events after the success.
- **Saw:**
  - 4672: special privileges assigned
  - 4688: powershell.exe started
  - 4720: a new account named `support_helper` created
  - 7045: a new service named `UpdateHelper` installed
- **Meaning:** The attacker gained power, ran a tool, and created a new account and service so they could return. That last part is persistence.

## Finding
1. **What:** An automated brute-force attack against the admin account.
2. **When:** On 2026-12-14, failed logins began at 03:12:01 and the attacker logged in successfully at 03:14:30.
3. **Who:** The source was IP 203.0.113.50.
4. **Impact:** After login the attacker got special privileges, ran PowerShell, created the account `support_helper`, and installed the service `UpdateHelper` for persistence.
5. **Action:** Isolate the computer, block the IP, reset the admin password, remove the new account and service, and escalate to Tier 2. Contain first, then eradicate.

## What I learned
- First fail, last fail, success, and source IP are the four things to find first.
- A success after many failures is what makes a brute-force case serious.
- Lookup tools give hints. My own logs give the proof.
- Contain before eradicate.

## What confused me
- A reputation tool showed many reports for an address that is only a test address. I learned to read the banner before the numbers.

## Next
Practice enriching IPs, domains, and file hashes with free threat intelligence tools.
