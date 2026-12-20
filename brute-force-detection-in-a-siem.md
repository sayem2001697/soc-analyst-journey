# Brute Force Detection in a SIEM

A hands-on write-up of how I detected a brute force attack that led to a full compromise, using Splunk and a small made-up log set.

> All data in this write-up is fictional. The IP addresses come from ranges reserved for documentation (203.0.113.0/24, 198.18.0.0/15, 192.0.2.0/24). The company "Example Corp" and its servers do not exist.

## Goal

Find out whether one attacker IP was behind the suspicious activity, and rebuild the full attack from three log sources: web, Windows and firewall.

## Data

A made-up log of 263 events from one day, with three log types:

| Log type | Events | What it shows |
|---|---|---|
| web | 136 | Page requests and logins |
| windows | 47 | Logons, new processes, new accounts |
| firewall | 80 | Network connections and bytes sent |

## Method

I followed one attacker IP across all three logs. Filters go before the first pipe, and commands go after it.

### 1. Who is scanning the web server?

```
index=main sourcetype=mini_bots Status=404 | stats count by SrcIP | sort - count
```

One IP, 203.0.113.90, caused 25 "page not found" errors. Every other IP caused 1. That is reconnaissance: checking many hidden pages.

### 2. Did the attacker try an injection?

```
index=main sourcetype=mini_bots SrcIP=203.0.113.90 Method=GET Status!=404 | table _time, Path, Status, Bytes | sort _time
```

Two requests contained database text (`OR 1=1`). The first returned a server error (500, 720 bytes). The second returned success (200) with 48,210 bytes, which suggests data was returned. This is SQL injection.

### 3. Brute force on the login page

```
index=main sourcetype=mini_bots SrcIP=203.0.113.90 Status=401 | stats count
```

30 failed logins (401) against one account, exactly 20 seconds apart. Steady timing means automation, not a human.

```
index=main sourcetype=mini_bots SrcIP=203.0.113.90 Path=/login.php Status=200 | table _time, User, Method, Status
```

A successful login followed at 09:20:10, 30 seconds after the last failure. Pattern: **First fail, Last fail, Success, Source**.

### 4. Moving to the server

```
index=main sourcetype=mini_bots Log=windows SrcIP=203.0.113.90 | sort _time | table _time, EventID, User, Host, LogonType | head 5
```

| Time | EventID | Meaning |
|---|---|---|
| 09:25:12 | 4624, LogonType 10 | Successful Remote Desktop logon with the stolen account |
| 09:25:12 | 4672 | Special privileges assigned |

### 5. What did the attacker run?

```
index=main sourcetype=mini_bots Log=windows EventID=4688 | table _time, User, Host, Process, Parent
```

`powershell.exe` started by `cmd.exe` at 09:27:40. Normal users start programs by clicking, so a command window starting PowerShell suggests hands-on-keyboard activity.

### 6. Persistence

```
index=main sourcetype=mini_bots Log=windows EventID=4720 | table _time, User, NewAccount, Host
```

A new account `support_tmp` was created at 09:30:05 by the compromised account. This is a backdoor.

### 7. Data theft

```
index=main sourcetype=mini_bots Log=firewall SrcIP=198.18.0.20 DstIP=192.0.2.200 | stats count, sum(Bytes) as total_bytes by DstIP, DstPort
```

6 connections, 146,845,480 bytes (about 146.8 MB) sent to 192.0.2.200 on port 443. Port 443 looks like normal web traffic, which hides the theft.

## Timeline

| Time | Event |
|---|---|
| 09:00 | Scanning for hidden pages (25 x 404) |
| 09:05 | SQL injection attempts |
| 09:10 - 09:19 | 30 failed logins |
| 09:20:10 | Web login succeeds |
| 09:25:12 | Remote Desktop logon to the file server |
| 09:27:40 | PowerShell started from a command window |
| 09:30:05 | Backdoor account created |
| 09:40 - 09:45 | About 146.8 MB sent out |

## Detection idea

A simple alert for the brute force stage:

```
index=main sourcetype=web_logs Status=401 | stats count by SrcIP | where count >= 10
```

Run it every 5 minutes over the last 5 minutes. A better rule also looks for a **success after many failures** from the same source.

Sigma version (shortened):

```yaml
title: Many Failed Web Logins From One IP
logsource:
  category: webserver
detection:
  selection:
    status: 401
  condition: selection | count() by src_ip >= 10
falsepositives:
  - Users who forgot their password
  - Misconfigured applications
level: medium
tags:
  - attack.credential_access
  - attack.t1110.001
```

## MITRE ATT&CK mapping

| Stage | Technique |
|---|---|
| Scanning | T1595 Active Scanning |
| SQL injection | T1190 Exploit Public-Facing Application |
| Password guessing | T1110.001 Brute Force: Password Guessing |
| Remote Desktop | T1021.001 Remote Desktop Protocol |
| PowerShell | T1059.001 PowerShell |
| Backdoor account | T1136 Create Account |
| Data theft | T1041 Exfiltration Over C2 Channel |

## False positive notes
Many failed logins are not always an attack. A user who forgot their password, a script with an old saved password, or a monitoring tool that checks the login page can all create bursts of failures. What made this case a real attack was the pattern: very many failures from one address in a short time, followed by a successful login. To reduce false alarms, I would raise the failure threshold, ignore known monitoring addresses, and only raise the severity when a success follows the failures.

## Incident summary (What, When, Who, Impact, Action)

- **What:** An attacker guessed the password of one account, moved to the file server by Remote Desktop and stole data.
- **When:** Scanning began at 09:00, login succeeded at 09:20:10, data left between 09:40 and 09:45.
- **Who:** Attacker IP 203.0.113.90, compromised account `jsmith`, server `FILESRV-01`.
- **Impact:** About 146.8 MB sent to 192.0.2.200 on port 443, and a backdoor account created.
- **Action:** Block the attacker IP, reset the account password, delete the backdoor account, isolate the server, and review what data was on it.

## What I learned

- Pivoting on one value (the source IP) links separate log sources into one story.
- Steady timing separates automated attacks from human mistakes.
- A success right after many failures is the strongest brute force signal.
- Unusual parent-child processes are an early warning of an attacker at the keyboard.
- Always check the firewall for how much data left.
