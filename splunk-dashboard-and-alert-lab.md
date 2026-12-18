# Brute-Force Dashboard and Alert in Splunk

## Goal
Turn the brute-force hunt into something a SOC can watch all day: a small dashboard that shows the attack at a glance, and a scheduled alert that rings when one IP fails to log in too many times.

## Tools
- Splunk (SPL searches, dashboards, scheduled alerts)
- Made-up practice data from the `sample-data` folder in this repo

## Safety
All data is made up. The IP addresses are reserved example addresses (203.0.113.0/24, 198.51.100.0/24, 192.0.2.0/24). No real logs, hostnames or accounts were used.

## Steps

### 1. Chart: failed logins over time (WHEN)
- **Did:** Searched failed logins (EventID 4625) and counted them per minute, with the time range set to the attack window.
- **Saw:** Two tall bars of 20 failures each, at 03:12 and 03:13, and nothing before or after.
- **Meaning:** A sudden burst in a short time is a typical brute-force pattern.

### 2. Chart: top source IPs (WHO)
- **Did:** Counted failures by source IP and kept the top 5.
- **Saw:** 203.0.113.50 had 40 failures. The next IP had 6, and the rest had 1 each.
- **Meaning:** One IP stands out far above the others.

### 3. Chart: top targeted accounts (WHOM)
- **Did:** Counted failures by account name.
- **Saw:** `admin` had 40 failures, `guest` had 6, and four normal users had 1 each.
- **Meaning:** The attacker went after the most powerful account.

All three charts were saved as panels on one dashboard called "Failed Login Monitor".

### 4. Scheduled alert
- **Did:** Wrote a search that keeps only IPs with 10 or more failures, then saved it as a scheduled alert.
- **Saw:** Splunk saved the alert as enabled. It has not fired, because the practice attack is older than the 5-minute window it checks.
- **Meaning:** The alert is built correctly. Real live attacks would make it fire.

## Alert design

| Setting | Value |
|---|---|
| What | Finds any source IP with 10 or more failed logins (4625) |
| Why | Many fast failures from one IP is a sign of brute force (MITRE ATT&CK T1110) |
| Schedule | Every 5 minutes (cron `*/5 * * * *`) |
| Time range | Last 5 minutes |
| Trigger | Number of results is greater than 0, once |
| Action | Add to Triggered Alerts, severity Medium |
| Permissions | Private |

## SPL commands I used

| Command | What it does |
|---|---|
| `timechart span=1m count` | Counts events per minute, for a chart over time |
| `stats count by Source` | Counts events for each source IP |
| `sort - count` | Biggest number on top |
| `head 5` | Keeps only the first 5 rows |
| `where count >= 10` | Keeps only rows at or above the threshold |

Main alert search:

```
index=main sourcetype=practice_logins EventID=4625 | stats count by Source | where count >= 10
```

## Possible false positives
- A person who forgot their password
- A typing mistake
- A slow or broken server that makes users retry
- A service account or script with an old password (the most common one)

How I would tell them apart: check whether the source IP is known and internal or an unknown outside address, check the speed and rhythm (fast and steady looks like a robot), and check whether a success (4624) and a privilege event (4672) follow the failures.

## What I learned
- A dashboard answers WHEN, WHO and WHOM in one look.
- An alert is a search plus a schedule plus a threshold plus an action.
- The time range of the alert matters: "All time" would count old failures every run, so a short window is needed.
- A good alert needs notes about what it does and what false alarms to expect.

## What confused me
- The time range preset list has no "Last 5 minutes", so I used the Relative option (5 minutes ago to now).
- The cron expression was rejected until I typed it with spaces between all five parts.

## Next
Map the detection to MITRE ATT&CK and write it as a Sigma rule.
