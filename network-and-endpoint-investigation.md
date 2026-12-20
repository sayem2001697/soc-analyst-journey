# Network and Endpoint Investigation

A hands-on write-up of how I investigate an incident from two angles: the **network** (what traffic crossed the wire) and the **endpoint** (what actually ran on the computer). Then I triage the alerts and document them as tickets.

> **Data note:** every log, capture and alert in this write-up is **made up** for practice. All IP addresses come from ranges reserved for documentation (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`) and all domains use `.example`. No real capture files, screenshots or private data are included.

## Tools used

| Area | Tool |
|---|---|
| Intrusion detection | Suricata |
| Network logs | Zeek, Wireshark |
| Endpoint logs | Sysmon events |
| Search / SIEM | Splunk |
| Link checking | URLScan, VirusTotal |

---

## 1. Reading an IDS rule

A Suricata rule has five parts: **Action, Protocol, Source, Destination, Options**.

```
alert tcp any any -> 192.0.2.10 22 (msg:"SSH connection attempt"; sid:1000001; rev:1;)
```

| Part | Meaning |
|---|---|
| `alert` | Action: raise an alarm (`pass` skips, `drop` blocks in IPS mode) |
| `tcp` | Protocol |
| `any any` | Any source address and port |
| `-> 192.0.2.10 22` | Destination: the example server, SSH port |
| `msg` / `sid` / `rev` | Message, unique rule ID (custom IDs start at 1000000), revision |

**What I did:** ran Suricata on a small made-up capture with two example rules (SSH access and a SQL injection pattern). It produced two alerts. When I changed the SSH rule from `alert` to `pass`, that alert disappeared and only the SQL injection alert remained. This confirmed I understand how the action changes the result.

**Key idea:** an IDS **detects and alerts**. An IPS can also **prevent** by dropping traffic.

---

## 2. Network analysis with Zeek

I ran Zeek on a made-up capture to turn raw packets into readable logs.

| Log | What it holds |
|---|---|
| `conn.log` | Every connection: who talked to whom, port, duration |
| `dns.log` | Domain names that were looked up |
| `http.log` | Web requests: host, path, file type |
| `ssl.log` | Encrypted (TLS) connections |

Example commands (a "conveyor belt": each step passes its output to the next with `|`):

```bash
# Most frequent domain lookups
cat dns.log | zeek-cut query | sort | uniq -c | sort -rn | head

# Longest connections
cat conn.log | zeek-cut id.orig_h id.resp_h id.resp_p duration | sort -k4 -rn | head
```

**Findings in the made-up capture**

- `tracker.example` was looked up 6 times, far more than other names.
- One connection from `198.51.100.20` to `203.0.113.50` on port `4444` lasted about 600 seconds.
- Inside it, the host sent 6-byte messages every 60 seconds. Same direction, same size, regular interval: **beaconing**.

**Analyst summary:** Host `198.51.100.20` contacted `203.0.113.50` on port 4444 for 10 minutes, sending 6-byte messages every 60 seconds, which looks like beaconing to a command-and-control server.

---

## 3. Endpoint hunting with Sysmon events in Splunk

I loaded a made-up Sysmon log (59 events from a practice host named `WIN-PRACTICE`) into Splunk and searched for the hidden attack among normal activity.

| Event ID | Meaning |
|---|---|
| 1 | Process created |
| 3 | Network connection |
| 11 | File created |
| 13 | Registry value set |

Useful searches:

```
index=main sourcetype=sysmon_practice EventID=1 ParentImage="*winword.exe"
index=main sourcetype=sysmon_practice EventID=3 DestinationIp=203.0.113.50
index=main sourcetype=sysmon_practice EventID=13
```

(Splunk field names are case-sensitive: `DestinationIp`, not `DestinationIP`.)

### Timeline

| Time | Event | What happened |
|---|---|---|
| 10:15:02 | 1 | Word opened `invoice_urgent.docx` |
| 10:15:09 | 1 | Word started `powershell.exe -nop -w hidden -enc ...` (hidden, encoded) |
| 10:15:12 | 3 | PowerShell connected to `203.0.113.50:443` |
| 10:15:15 | 11 | PowerShell created `updater.exe` in the user's Temp folder |
| 10:15:18 | 1 | `updater.exe` started |
| 10:15:20 | 13 | Registry **Run** key set so `updater.exe` starts at every logon (persistence) |
| 10:16 to 10:20 | 3 | `updater.exe` connected to `203.0.113.50:4444` every minute (beaconing) |

### Indicators of compromise (IOCs)

| Type | Value |
|---|---|
| IP | `203.0.113.50` (ports 443 and 4444) |
| File | `updater.exe` in `...\AppData\Local\Temp\` |
| Registry | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\Updater` |

### MITRE ATT&CK mapping

| Behavior | Technique |
|---|---|
| Phishing document | T1566 Phishing |
| Hidden, encoded PowerShell | T1059.001 PowerShell |
| Registry Run key | T1547.001 Registry Run Keys |
| Regular callbacks | T1071 Application Layer Protocol |

**Why this matters:** the network logs showed the callback, and the endpoint logs showed **who started it**. Using both confirms the attack.

---

## 4. Alert triage and tickets

My workflow for every alert: **Validate** (true or false positive), **Scope** (who else is affected), **Severity** (Low, Medium, High), **Escalate or close**, **Document**.

### Ticket 1: Phishing email with lookalike domain

- **Verdict:** True positive
- **Severity:** High
- **Evidence:** The sender domain uses a zero instead of the letter "o" (a lookalike of a well-known brand). The subject creates urgency. The link goes to a fake login page. One employee clicked the link and typed their password.
- **Action:** Reset the employee's password and sign out their sessions. Block the sender domain. Delete the email from all inboxes. Escalated to incident response.

### Ticket 2: Office application started hidden PowerShell

- **Verdict:** True positive
- **Severity:** High
- **Evidence:** `winword.exe` started `powershell.exe` with a hidden, encoded command, which connected to `203.0.113.50` and created `updater.exe` in Temp, then beaconed every minute.
- **Action:** Isolated the host. Blocked `203.0.113.50`. Removed the Run key and `updater.exe`. Escalated to incident response.

### Ticket 3: Scheduled backup script flagged as PowerShell activity

- **Verdict:** False positive
- **Severity:** None
- **Evidence:** Task Scheduler starts a backup script every night at 02:00 under a service account and copies files to the company server `192.0.2.20`. The same pattern repeated for 90 days (expected, scheduled, same every day).
- **Action:** Closed as expected activity. Suggested tuning the alert rule to ignore this script.

---

## What I learned

- Read and explain an IDS rule and test how its action changes results.
- Turn a packet capture into Zeek logs and find beaconing with a few commands.
- Spot a suspicious parent and child process (Office app starting a shell) in Sysmon events.
- Build a timeline and IOC list, and map behavior to MITRE ATT&CK.
- Triage alerts with a repeatable workflow and write clear tickets.
