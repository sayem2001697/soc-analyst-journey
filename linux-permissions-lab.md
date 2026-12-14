# Linux Permissions and Processes Lab

## Goal
Practice reading and changing file permissions, looking at running programs, stopping a program safely, checking scheduled jobs, and counting repeated lines.

## Tools
- Terminal (zsh) on a Mac

## Safety
- I only used practice files and a practice program that I made myself.
- I never stopped or changed a real system program.

## Steps

### 1. Make a practice file and read its permissions
**Did:**
```
echo "secret" > practice.txt
ls -l practice.txt
```
**Saw:** `-rw-r--r--`
**Meaning:** The first character is the file type. The next three groups are owner, group and others. `rw-` = 6, `r--` = 4, `r--` = 4, so this is `644`: the owner can edit, everyone else can only read.

### 2. Lock the file with chmod
**Did:**
```
chmod 600 practice.txt
ls -l practice.txt
```
**Saw:** `-rw-------`
**Meaning:** Only the owner can read and write now. Group and others have no access. This is the right setting for secrets.

### 3. Look at running programs
**Did:**
```
ps aux | head -5
```
**Saw:** Columns for user, PID, CPU use, memory use and command. Some programs ran as root and some as my own user.
**Meaning:** Every running program has a PID (its ID number). `head -5` shows only the first lines. One busy root program looked like a log collector, so I checked what it was instead of stopping it. Investigate before killing.

### 4. Stop a practice program
**Did:**
```
sleep 600 &
kill <the PID it printed>
ps -p <the same PID>
```
**Saw:** The shell said `terminated`, and `ps -p` showed only the header line.
**Meaning:** Find the PID, stop that program with `kill`, then check it is gone. I only did this to my own practice program.

### 5. Check scheduled jobs
**Did:**
```
crontab -l
```
**Saw:** `no crontab for` my user.
**Meaning:** There are no scheduled jobs for my account. An analyst checks this because attackers can hide a scheduled job to come back after they are removed (persistence).

### 6. Count repeated lines
**Did:**
```
printf "bob\nalice\nbob\nbob\nalice\n" > names.txt
sort names.txt | uniq -c
uniq -c names.txt
```
**Saw:** With `sort`: `2 alice` and `3 bob`. Without `sort`: bob was split into two counts (1 and 2).
**Meaning:** `uniq -c` only counts lines that sit next to each other, so sort first. This is how to find the most frequent address in a log.

## What I learned
- Permission digits go in the order owner, group, others (r=4, w=2, x=1).
- `chmod` changes the rules, and `chown` changes the owner.
- `ps` finds a PID, `kill` stops it, and `ps -p` checks it.
- Always sort before `uniq -c`.

## What confused me
- `systemctl` does not exist on macOS, so I only studied it for now.
- `uniq -c` gave wrong counts until I added `sort`.

## Next
Find the most frequent source address of failed logins in a log file.
