# Day 3: Core Windows Processes (Process Genealogy)

Source: video on core Windows processes (13Cubed style), the SANS "Find Evil" poster, and my questions and answers while studying.

## Big idea
**"Know Normal, Find Evil."**
First learn what a normal system looks like. Then anything different stands out.

## The 5-Point Check (use this for EVERY process)
| # | Check | Question to ask |
|---|---|---|
| 1 | Image Path | Is it in the expected place (usually System32)? |
| 2 | Parent Process | Is the parent logical? |
| 3 | Instance Count | Too many or too few copies? |
| 4 | User Account | Is it the expected account (for example Local System, not a normal user)? |
| 5 | Start Time | Did it start when expected (usually seconds after boot)? |

If any one of the five is wrong, investigate.

## Easy words (read this first)
- **Process:** a running program.
- **Instance:** one single running copy of a program. Think of it like one task that is active in memory.
- **Master instance:** the main, permanent "boss" copy. It stays running while the computer is on.
- **Child instance:** a temporary "helper" copy. It does one job and then exits.
- **DLL (Dynamic Link Library):** a "shared toolbox". A file with instructions that other programs can borrow, for example for printing, opening a file, or connecting to the internet.
- **Ubiquitous:** "found everywhere".
- **Genealogy:** the family tree of processes: who started whom (parent and child).

## The process tree (family tree)
```
System (PID 4)
 └─ smss.exe (master)
     ├─ csrss.exe         (parent gone)
     ├─ wininit.exe       (parent gone)
     │    ├─ services.exe
     │    │    ├─ svchost.exe   (many copies)
     │    │    └─ taskhost.exe
     │    └─ lsass.exe
     └─ winlogon.exe      (parent gone)
          └─ userinit.exe
               └─ explorer.exe
```
Why "parent gone": smss.exe starts these processes and then its helper copy exits, so tools often show no parent. This is normal.

---

## 1. System
- **What it is:** the top of the tree. It manages drivers and kernel-mode threads. It acts as the container for the Windows kernel itself (ntoskrnl.exe).
- **Path:** none (N/A). There is no system.exe file on disk.
- **Parent:** none. It is the root of the tree.
- **Instances:** exactly one.
- **User:** Local System.
- **Start time:** at boot.
- **PID:** always 4.
- **Red flags:** a second System process, or a process named "System" with a file path.

## 2. smss.exe (Session Manager Service)
- **What it is (easy words):** like a project manager for Windows. Its job is to create and set up new user sessions so the user can use the computer.
- **How it works:** the master instance creates a child instance for each new session. The child starts csrss.exe, and then wininit.exe (session 0) or winlogon.exe (session 1 and higher). Then the child exits.
- **Path:** `%SystemRoot%\System32\smss.exe` (usually C:\Windows\System32)
- **Parent:** System
- **Instances:** one master, plus one child per session (children are short-lived).
- **User:** Local System.
- **Start time:** master starts within seconds of boot.

## 3. csrss.exe (Client Server Runtime Subsystem)
- **What it is:** a core user-mode process. It handles most of the Windows API (the functions programs use to talk to Windows) and other essential features listed on the SANS poster.
- **Path:** `%SystemRoot%\System32\csrss.exe`
- **Parent:** started by an smss.exe instance that exits, so tools usually show no parent.
- **Instances:** more than one is normal (one per session).
- **User:** Local System.
- **Red flags:** wrong path, or a misspelled name.

## 4. wininit.exe (Windows Initialization Process)
- **What it is:** starts the key background services in Session 0. It starts **services.exe** (Service Control Manager) and **lsass.exe** (Local Security Authority).
- **Path:** `%SystemRoot%\System32\wininit.exe`
- **Parent:** started by smss.exe (which then exits, so no parent is shown).
- **Instances:** exactly one.
- **User:** Local System.
- **Start time:** within seconds of boot.

## 5. services.exe (Service Control Manager)
- **What it is:** the manager of all system services. It starts, stops, and manages services.
- **Path:** `%SystemRoot%\System32\services.exe`
- **Parent:** wininit.exe
- **Instances:** exactly one.
- **User:** Local System.
- **Start time:** within seconds of boot.

## 6. svchost.exe (Generic Host Process for Windows Services)
- **What it is (easy words):** a container or manager. If every small background task had its own program, it would waste memory. So Windows puts many services inside svchost.exe. That is why you see many copies in Task Manager: each copy hosts a different group of services.
- **Role:** runs service DLLs.
- **Path:** `%SystemRoot%\System32\svchost.exe`
- **Parent:** always services.exe.
- **Instances:** many (5, 10, or more). This is normal.
- **Why malware targets it:** it is ubiquitous, and many legitimate copies already exist, so a fake one blends in.

**The `-k` flag**
- `-k` tells svchost which group of services this copy hosts.
- Normal values: `netsvcs`, `RPCSS`, `DcomLaunch`.
- **Red flag:** no `-k` at all, or unusual values.

**Red flags checklist for svchost.exe**
1. Wrong path (not System32).
2. Parent is not services.exe.
3. Misspelled name, for example `scbhost.exe`.
4. Missing or unexpected `-k` flag.

**What if I end an svchost.exe process?**
It hosts services, so ending it can crash those services (network, audio, updates) or even the system. As an investigator, **investigate first**, do not just kill it.

## 7. lsass.exe (Local Security Authority Subsystem Service)
- **What it is:** authenticates (checks) users when they log on.
- **Path:** `%SystemRoot%\System32\lsass.exe`
- **Parent:** wininit.exe
- **Instances:** **exactly one**. More than one is a major red flag.
- **User:** Local System.
- **Critical:** if it crashes, the whole operating system crashes.
- **Why attackers target it:** it handles logons and holds credentials, so attackers try to dump it to steal passwords.

## 8. taskhost.exe (host for Windows tasks)
- **What it is:** a generic host for Windows tasks (like scheduled tasks). It runs in a loop and waits for **trigger events** such as a schedule, a user logon, or system startup.
- **Path:** `%SystemRoot%\System32\taskhost.exe`
- **Parent:** services.exe
- **Instances:** one or more.
- **User:** can vary (logged-on users or local service accounts).
- **Extra note:** on newer Windows (10 and 11) the name you will usually see is `taskhostw.exe`. Same idea.

## 9. winlogon.exe (Windows Logon Application)
- **What it is:** handles interactive logon and logoff. It starts logonui.exe to take the user's credentials, then passes them to lsass.exe to check.
- **Path:** `%SystemRoot%\System32\winlogon.exe`
- **Parent:** started by smss.exe (which exits, so usually no parent is shown).
- **Instances:** one or more. The first (session 1) starts within seconds of boot. More are created for new sessions, for example Remote Desktop or Fast User Switching.
- **User:** Local System.

## 10. userinit.exe
- **What it is:** by default winlogon.exe runs it. It specifies what runs at logon: logon scripts, reconnecting network connections. When done, it starts **explorer.exe**.
- **Note:** it does not always appear on reference posters.
- **Extra note:** it exits after starting explorer.exe, so tools often show explorer with no parent.

## 11. explorer.exe
- **What it is:** the Windows user interface (desktop, taskbar, file access).
- **Path:** `C:\Windows\explorer.exe` (in the Windows folder, **not** System32).
- **Parent:** started by userinit.exe.
- **Red flag:** explorer.exe running from System32 or any other folder.

---

## Quick summary table
| Process | Parent | Instances | Path |
|---|---|---|---|
| System | none | 1 | none (PID 4) |
| smss.exe | System | 1 master + children | System32 |
| csrss.exe | smss (exits) | 1 per session | System32 |
| wininit.exe | smss (exits) | 1 | System32 |
| services.exe | wininit.exe | 1 | System32 |
| svchost.exe | services.exe | many | System32 |
| lsass.exe | wininit.exe | **1** | System32 |
| taskhost.exe | services.exe | 1 or more | System32 |
| winlogon.exe | smss (exits) | 1 or more | System32 |
| userinit.exe | winlogon.exe | exits after start | System32 |
| explorer.exe | userinit.exe | per user | **C:\Windows** |

## How to spot fake processes
1. **Image path:** is it in System32 (explorer is in C:\Windows)?
2. **Parent:** does the parent match the table (svchost must have services.exe)?
3. **Instances:** more copies than allowed (for example 2 lsass.exe)?
4. **Typos:** `scbhost.exe`, `svch0st.exe`, `lsasss.exe`.
5. **Parameters:** svchost without `-k`.

## Tools
- **Process Hacker** (now called System Informer): shows the process tree and command line (including `-k`).
- **Volatility** (memory forensics):
  - `pslist`: quick list of active processes
  - `pstree`: shows the family tree (parent and child) so a wrong parent stands out
  - `psscan`: deeper search that can find processes that already exited
- **Task Manager (Details tab):** right-click, Open file location, to check the path. Enable the Command line column.
- **Reference:** SANS "Find Evil" poster and the creator's supplementary diagram. They help memorise what normal looks like.

## Mistakes to avoid
- Killing a suspicious svchost.exe without investigating.
- Checking only the name and not the path, parent, and count.
- Forgetting that csrss, wininit, and winlogon show no parent (that is normal).
- Forgetting explorer.exe lives in C:\Windows, not System32.

<img width="1920" height="1080" alt="Screenshot (100)" src="https://github.com/user-attachments/assets/9d07af47-87d2-4644-91ea-d05d73c2b8d0" />


