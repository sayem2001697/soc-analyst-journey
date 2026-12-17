# Endpoint Process and Persistence Investigation Lab

## Goal
Trace what a suspicious program did on a computer by reading its process relationships, its network connections, and how it tried to stay on the system, then write the result as a timeline and a short finding.

## Tools
- A made-up Windows process list, connection list, and event timeline, read by hand
- On my Mac: the `ps` command (shows processes and their parents) and a listing of the launch folders (where programs are set to start automatically)

## Safety
- All case data in this lab is made up. The IP address comes from a reserved documentation range (198.51.100.0/24), so it belongs to no real person or company.
- Windows tools like Process Explorer and Autoruns do not run on a Mac, so I practiced the same ideas with made-up Windows data.
- On my own computer I only listed names and never changed anything. I do not include real output from my computer in this write-up.

## Key terms
- **PID:** a process's own number.
- **PPID:** the number of a process's parent. A child is a row whose PPID matches my PID.
- **Persistence:** a way for a program to come back after a restart. On Windows: run keys, scheduled tasks, and services. On a Mac: launch agents and launch daemons.

## The made-up data

Processes:
```
PID   PPID   NAME
100   4      explorer.exe
210   100    chrome.exe
305   100    winword.exe
410   305    powershell.exe
520   410    cmd.exe
```

Network connections:
```
PID   PROGRAM          REMOTE ADDRESS        STATE
305   winword.exe      (no connection)
410   powershell.exe   198.51.100.23:443     ESTABLISHED
520   cmd.exe          (no connection)
```

## Steps

### 1. Follow the parent-child chain
- **Did:** Started at winword.exe (PID 305) and looked for rows whose PPID was 305, then repeated for the next process.
- **Saw:** winword.exe started powershell.exe, which started cmd.exe.
- **Meaning:** A document program starting PowerShell is unusual. A common cause is a malicious macro inside a document.

### 2. Check the network connections
- **Did:** Looked at which program was talking to the outside.
- **Saw:** powershell.exe held an established connection to 198.51.100.23 on port 443.
- **Meaning:** Port 443 looks like normal web traffic, which is why attackers use it. PowerShell calling an unknown outside address right after a document opened is suspicious, so the next step is to enrich the IP in a threat intelligence tool.

### 3. Check for persistence
- **Did:** Looked for ways the program could survive a restart: run keys, scheduled tasks, and services.
- **Saw:** In the made-up timeline, a new run key named UpdateHelper was created shortly after the connection.
- **Meaning:** A new startup entry that nobody installed is a spare key for the attacker.

### 4. Practice the same ideas on my own Mac
- **Did:** Ran `ps` to list processes with their parent numbers, and listed the names in the launch folders.
- **Saw:** One process, launchd, is the parent of the system helpers. The launch folders held names that matched software I installed, which is my normal baseline.
- **Meaning:** I need to know what is normal before I can spot a stranger. A stranger is a name I cannot connect to anything I installed, a fake brand name, an odd location, or a file that appeared at an odd time.

### 5. Build the timeline
| Time | Event | Step |
|---|---|---|
| 14:02:10 | A document is opened in Word | Arrive |
| 14:02:15 | winword.exe starts powershell.exe | Run |
| 14:02:20 | powershell.exe connects to 198.51.100.23:443 | Call |
| 14:03:05 | A new run key named UpdateHelper is created | Stay |

## Finding
1. **What:** A malicious document launched PowerShell on the computer.
2. **When:** The document was opened at 14:02:10, and persistence was in place by 14:03:05.
3. **Who:** The chain was winword.exe, then powershell.exe, then cmd.exe, calling out to 198.51.100.23.
4. **Impact:** The attacker contacted an outside server and created a run key to survive restarts.
5. **Action:** Isolate the computer, enrich the IP, remove the run key, and escalate to Tier 2.

## What I learned
- Ask three questions about a suspicious program: who is its parent, who is it talking to, and where is its spare key.
- An Office program starting PowerShell or cmd is a strong alarm.
- Know the normal baseline first, then look for strangers.
- Write the timeline in time order, then summarize it as what, when, who, impact, and action.

## What confused me
- Reading the PPID column. I first looked for a program's parent when I needed its child. The fix: to find a child, look for my own number in the PPID column.

## Next
Review the full investigation process and write a complete investigation report.
