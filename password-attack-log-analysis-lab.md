# Password Attack Log Analysis Lab

## Goal
Learn to tell **brute force** from **password spraying** by reading failed-login events, and check whether an attack succeeded.

## Tools
- Terminal (`grep`, `awk`, `sort`, `uniq`)

## Safety
- The log is **made up** by me for practice. It is not real data.
- It uses only reserved example addresses (`203.0.113.x` and `198.51.100.x`).
- No real systems were attacked or tested.

## The practice log
A 16-line Windows-style log with these fields: date, time, event ID, username, source IP.
- `4625` = failed login
- `4624` = successful login

## Steps

### 1. Count failed logins per source IP
```bash
grep "4625" password-attacks.log | awk '{print $5}' | sort | uniq -c
```
- **Saw:** 6 failures from `203.0.113.50` and 8 from `203.0.113.77`.
- **Meaning:** Two sources are failing a lot, but the count alone does not tell me the attack type.

### 2. Add the username to see the pattern
```bash
grep "4625" password-attacks.log | awk '{print $5, $4}' | sort | uniq -c
```
- **Saw:** `203.0.113.50` failed 6 times on **one** account (`admin`). `203.0.113.77` failed once on each of **8 different** accounts.
- **Meaning:**
  - One account, many attempts = **brute force**.
  - Many accounts, one attempt each = **password spraying** (it stays under lockout limits).

### 3. Check whether the attacker got in
```bash
grep "4624" password-attacks.log | grep "203.0.113"
```
- **Saw:** No output.
- **Meaning:** No successful login came from the attacker addresses, so both attacks failed in this log. The two successful logins came from different, normal addresses.

## What I would do as an analyst
1. Block the attacker IPs at the firewall.
2. Turn on MFA for the accounts.
3. Use account lockout and rate limits, and alert on one IP failing on many users.
4. Reset the targeted accounts' passwords if needed.
5. Write a ticket and keep monitoring.

## What I learned
- Brute force, password spraying and credential stuffing differ in **how the attacker picks accounts and passwords**.
- A failed-login count by IP is not enough. Grouping by **IP and username** shows the real pattern.
- The most important check is whether a **success (4624)** follows the failures.
- Blocking an IP helps, but MFA is the strongest defense.

## What confused me
- Both IPs looked similar when I only counted failures per IP. I had to add the username column to see that one was brute force and the other was spraying.

## Next
- Look for these patterns in a real authentication log from my own computer.
- Learn how web attacks such as SQL injection and cross-site scripting look in web server logs.
