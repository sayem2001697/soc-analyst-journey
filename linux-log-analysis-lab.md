# Linux Log Analysis Lab

## Goal
Practice finding the source of repeated failed logins in a log file, using command-line tools.

## Tools
- Terminal (zsh) on a Mac
- A practice `auth.log` file with made-up data

## Safety
- I only used a practice log that I made myself, with made-up data.
- No real accounts, addresses or systems are included.

## Steps

### 1. Find the failed login lines
**Did:**
```
grep "Failed password" auth.log
```
**Saw:** Only the lines that record a failed password.
**Meaning:** `grep` keeps the lines that match a phrase. Each failed login is one line in the log.

### 2. Pull out only the address
**Did:**
```
grep "Failed password" auth.log | awk '{print $11}'
```
**Saw:** A clean list with one address per line.
**Meaning:** `awk` picks one column of each line, counted by spaces. In this log the address is column 11. If a line has extra words (like "invalid user"), the column numbers shift.

### 3. Count how often each address appears
**Did:**
```
grep "Failed password" auth.log | awk '{print $11}' | sort | uniq -c
```
**Saw:** A small scoreboard: one outside address with 4 failures and one internal address with 1 failure.
**Meaning:** `sort` puts equal lines next to each other, and `uniq -c` counts them. Without `sort` the counts come out wrong.

### 4. Rank the results
**Did:**
```
grep "Failed password" auth.log | awk '{print $11}' | sort | uniq -c | sort -nr | head -5
```
**Saw:** The address with the most failures at the top.
**Meaning:** `sort -nr` sorts by number, biggest first, and `head -5` keeps the top 5. This matters for real logs with thousands of lines.

### 5. Read the result like an analyst
**Meaning:** The first suspect is an outside address with many failures. A count alone is not proof, so I would also check the time of the attempts, how many accounts were tried, whether any login succeeded, and whether the address is inside or outside the network.

### 6. Look at login history
**Did:**
```
last | head -5
```
**Saw:** A list of recent logins with the terminal, time and duration.
**Meaning:** `last` shows who logged in and when. An unknown user, at an odd hour, from an outside address would be suspicious. (`lastb` shows failed logins on Linux, but it does not exist on macOS.)

## What I learned
- A log file can be turned into a scoreboard with `grep`, `awk`, `sort` and `uniq -c`.
- Always `sort` before `uniq -c`.
- Many failures from one outside address is the pattern of a brute-force attempt.
- The next steps after spotting it are: report it, block it, and keep the log as evidence.

## What confused me
- `awk` column numbers change when a line has extra words, so I check the line shape first.
- `lastb` and `journalctl` are Linux commands that do not exist on macOS.

## Next
Practice on a log that has several outside addresses and a successful login after many failures.
