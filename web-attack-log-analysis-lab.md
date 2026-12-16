# Web Attack Log Analysis Lab

## Goal
Learn to spot common web attacks in a web server access log: SQL injection, cross-site scripting (XSS), directory traversal and a DDoS flood.

## Tools
- Terminal (`grep`, `awk`, `sort`, `uniq`)

## Safety
- The log is **made up** by me for practice. It is not real data.
- It uses only reserved example addresses (`203.0.113.x` and `198.51.100.x`).
- No real website was attacked or tested.

## The practice log
A 14-line web access log with: source IP, time, request, and status code.
- `200` = OK
- `403` = forbidden (blocked)
- `503` = service unavailable (server overloaded)

## Steps

### 1. Hunt for SQL injection
```bash
grep -iE "union|select|%27" web-access.log
```
- **Saw:** 2 requests from `203.0.113.50`, one with `%27 OR 1=1--` and one with `UNION SELECT username,password FROM users`. Both returned status 200.
- **Meaning:** SQL injection tries to run database commands through a web address. A 200 reply means I must check whether data was leaked.

### 2. Hunt for XSS and directory traversal
```bash
grep -iE "script|\.\./" web-access.log
```
- **Saw:** `203.0.113.60` sent `%3Cscript%3E` (XSS, status 200) and `203.0.113.70` sent `../../etc/passwd` (directory traversal, status 403).
- **Meaning:** XSS tries to run a script in other users' browsers. Directory traversal uses `../` to climb out of the allowed folder. The 403 shows the traversal was blocked, but the XSS reply still needs a closer look.

### 3. Spot the DDoS flood
```bash
awk '{print $2}' web-access.log | sort | uniq -c | sort -rn | head -3
```
- **Saw:** 6 requests in the same second (`10:05:00`) from 6 different IPs, with the last two returning 503.
- **Meaning:** A sudden spike from many IPs followed by 503 errors points to a DDoS aimed at making the site unavailable.

## Summary of findings
| Source IP | Attack | Status | Next step |
|---|---|---|---|
| 203.0.113.50 | SQL injection | 200 | Escalate, check for data leak |
| 203.0.113.60 | XSS | 200 | Investigate the page |
| 203.0.113.70 | Directory traversal | 403 | Block IP, monitor |
| 203.0.113.81 to .86 | DDoS | 200/503 | Rate limit, block, alert |

## What I learned
- Each web attack leaves a different pattern in the request: SQL words, `<script>`, `../`, or a burst of requests.
- Attackers hide characters with URL encoding (`%27`, `%3C`), so I search for the encoded form too.
- The status code matters: an attack with 200 needs investigation, while 403 means it was blocked.
- A DDoS is an attack on availability and shows up as a spike plus 503 errors.

## What confused me
- Some attack lines still returned status 200, so the attack looked successful even though it was only an attempt. I learned to treat 200 as "investigate", not "safe".

## Next
- Learn the incident response steps an analyst follows after finding an attack.
- Practice reading a real web server log from my own practice site.
