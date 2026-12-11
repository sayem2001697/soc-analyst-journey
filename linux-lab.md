# Linux Hands-On Lab

**Goal:** Practice the core Linux commands a SOC analyst uses: moving around, reading files, permissions, processes, and investigating logs.

**Tools:** macOS Terminal (zsh). macOS has no `auth.log`, so for the log investigation I built a small practice file with made-up data.

---

## Step 1: Move around and find hidden files

**Did:** `pwd`, `cd ~`, `ls -la`, `cd /etc`, `ls`

**Saw:**
- Hidden files start with a dot (for example `.zshrc`, `.ssh`, `.zsh_history`).
- `.ssh` had the label `drwx------`, so only the owner can open it.
- `/etc` held settings files such as `hosts`, `passwd`, `resolv.conf` and `ssh`.

**Meaning:** `ls -a` shows hidden files, and the first letter of a permission label shows the type (`d` = folder, `-` = file). `/etc` is where system settings live, so changes there matter.

---

## Step 2: Create a folder and a file

**Did:** `mkdir lab`, `cd lab`, `echo hello > notes.txt`, `cat notes.txt`

**Saw:** `hello`

**Meaning:** `mkdir` makes a folder, `>` writes text into a file, and `cat` shows what is inside it.

---

## Step 3: Permissions

**Did:** `ls -l notes.txt`, `chmod 600 notes.txt`, `ls -l notes.txt`

**Saw:** `-rw-r--r--` changed to `-rw-------`

**Meaning:** The label has three slots: owner, group, others. Each key has a number (r = 4, w = 2, x = 1), so `644` became `600`: only the owner can read and write.

I also practiced the letter version: `chmod o-r` takes a key away and `chmod u+x` gives one. A script would not run until I added `x`.

---

## Step 4: Read the accounts file

**Did:** `grep root /etc/passwd`, `wc -l /etc/passwd`

**Saw:**
- The `root` line has seven fields separated by colons, and root's user ID is `0`.
- `grep root` returned three lines because it matches the text anywhere, not whole words (it also matched `_cvmsroot`).
- `wc -l` counted 142 lines.

**Meaning:** User ID `0` is the super-user. Any account other than root with ID `0` would be a red flag.

---

## Step 5: Find files and use a pipe

**Did:** `find /etc -name "*.conf" 2>/dev/null | head`, then `find /private/etc -name "*.conf" | head`

**Saw:**
- The first command printed nothing. On macOS `/etc` is a shortcut to `/private/etc`, and `find` does not follow it.
- Using `/private/etc` returned 10 `.conf` files, including `pf.conf` (the firewall).
- Without `2>/dev/null`, I saw `Permission denied` for a protected folder.

**Meaning:** The pipe `|` sends one command's output into the next. `2>/dev/null` hides error messages. An empty result does not always mean nothing exists, so double-check where the command looked.

---

## Step 6: Processes

**Did:** `ps aux | head`, `top` (quit with `q`)

**Saw:** Each process has an owner, a PID, and CPU and memory use. In `top`, almost all of the ~700 processes were sleeping and the CPU was mostly idle.

**Meaning:** `ps` is a snapshot and `top` is a live view. An unfamiliar program using a lot of CPU is worth investigating.

---

## Step 7: Investigate a log (practice data)

`auth.log` does not exist on macOS, so I created a small file with made-up entries in the real Linux format. The IP addresses are reserved example addresses, not real machines.

**Did:**
- `tail -n 20 auth.log`
- `grep -c "Failed password" auth.log`
- `grep "Failed password" auth.log | grep -c "203.0.113.50"`

**Saw:**
- 5 failed logins in total.
- 4 of them came from one IP (`203.0.113.50`), aimed at `root` and `admin`, within about 18 seconds.
- The other failure came from an address inside the local network and was probably a typo.

**Meaning:** Many failures from one IP in a short time is the pattern of a brute-force attempt. On a real Linux machine I would run the same commands with `sudo` on `/var/log/auth.log`.

---

## What I learned

- Every log line answers four questions: **when, where, who, what**.
- `grep` finds lines, `grep -c` counts them, and a pipe lets me chain commands.
- Permissions are a three-slot label (owner, group, others) and can be written as letters or numbers.

## What confused me

- Typing `cd..` without a space gave "command not found". Spaces matter.
- I once wrote `grep -dave` when the word to search never gets a dash.
- I pasted a line of output into Terminal as if it were a command.
- `find /etc` printed nothing on macOS until I used the real path.

## Next

- Repeat the log investigation on a real Linux machine with a real `auth.log`.
