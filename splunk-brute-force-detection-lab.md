# Brute-Force Login Detection with Splunk (SPL)

## Goal
Load a practice log file into Splunk and use SPL searches to find a brute-force attack, confirm whether it succeeded, and write a short finding.

## Tools
- Splunk Cloud (free trial)
- SPL (Search Processing Language)
- A made-up practice log file (122 lines, reserved example IP addresses only)

## Safety
- All data is made up. IP addresses come from reserved documentation ranges (203.0.113.0/24, 198.51.100.0/24, 192.0.2.0/24).
- No real logs, private IPs, computer names or account details were uploaded.
- Nothing in this write-up is from a real network.

## Steps

**1. Load the log file**
- **Did:** Uploaded the practice file with Add Data, named the source type `practice_logins`, set the host to `practice-server`, and used the default index (`main`).
- **Saw:** Splunk previewed the lines with the correct timestamps and extracted fields such as `Account`, `EventID`, `Source` and `LogonType` by itself.
- **Meaning:** Parsing turns raw lines into fields, so I can count and filter by them.

**2. Check that everything arrived**
```
index=main sourcetype=practice_logins | stats count
```
- **Saw:** 122 events, matching the file.
- **Meaning:** Always confirm the count before trusting any results. I also set the time range to All time, because a shorter range can hide old events.

**3. Count failed logins by source IP**
```
index=main sourcetype=practice_logins EventID=4625 | stats count by Source | sort - count
```
- **Saw:** One IP, 203.0.113.50, had 40 failures. 192.0.2.77 had 6. Four internal-looking IPs had 1 failure each.
- **Meaning:** Single failures are normal typos. 40 failures from one IP is a strong brute-force signal.

**4. See everything the suspect IP did**
```
index=main sourcetype=practice_logins Source=203.0.113.50 | stats count by EventID
```
- **Saw:** 40 x 4625 (failed login), 1 x 4624 (successful login), 1 x 4672 (special privileges).
- **Meaning:** Many failures followed by a success and special privileges suggests the attacker got in with admin-level power.

**5. Find the exact timeline**
```
index=main sourcetype=practice_logins Source=203.0.113.50 | sort _time | table _time, EventID, Account, Result | tail 4
```
- **Saw:** Last failure at 03:13:58, success at 03:14:03, special privileges at 03:14:04 (UTC). The first failure was at 03:12:01.
- **Meaning:** About 40 failures in 2 minutes, one every 3 seconds, points to automation. The success came 5 seconds after the last failure.

## Finding (short report)
- **What:** Brute-force attack against the `admin` account.
- **When:** 2026-12-17, 03:12:01 to 03:14:04 UTC.
- **Who:** External IP 203.0.113.50 made 40 failed logins (4625), then a successful login (4624) at 03:14:03.
- **Impact:** The attacker gained admin access and special privileges (4672) at 03:14:04.
- **Action:** Block the IP and isolate the host first (contain before eradicate). Then reset the admin password and review admin activity after 03:14:04.

## SPL commands I used
| Command | What it does |
|---|---|
| `index=` | Picks the index to search |
| `field=value` | Filters by a labeled field |
| `stats count by` | Counts events for each value of a field |
| `sort - count` | Biggest count first |
| `table` | Shows only the columns I choose |
| `tail 4` | Shows the last 4 results |

## What I learned
- The pattern index, filter, `stats count by`, `sort` finds the biggest offender quickly.
- Failures alone are not the whole story. The success afterward is what turns an attempt into an incident.
- Field names are case-sensitive: `Source` (my IP field) is not the same as `source` (the file name).

## What confused me
- Choosing the wrong time range makes events seem to disappear. Using All time fixed it.
- Splunk asks for a source type name after clicking Next when the type is still "default".

## Next
- Build a dashboard of failed logins over time and top source IPs.
- Create an alert for 10 or more failed logins in 5 minutes, and document its false positives.
