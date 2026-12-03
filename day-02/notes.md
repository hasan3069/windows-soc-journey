# Day 2: Windows Fundamentals 2

Room: https://tryhackme.com/room/windowsfundamentals2x0x

## Big idea
Today I learned the built-in Windows tools. A SOC analyst uses these to look inside a machine, find what is running, and see what changed.

## 1. System Configuration (`msconfig`)
- Tabs: General, Boot, Services, Startup, Tools
- Used to control how Windows starts (safe mode, which services and startup items load)
- The Tools tab has shortcuts to other tools (for example UAC settings, Computer Management)
- Be careful. Wrong changes can stop Windows from starting properly.

## 2. UAC settings
- Same UAC as Day 1: asks permission before changes that need admin rights
- Open with `UserAccountControlSettings.exe` or from msconfig, Tools

## 3. Computer Management (`compmgmt.msc`)
One window with many tools:
| Section | What it does | Why SOC cares |
|---|---|---|
| Task Scheduler (`taskschd.msc`) | Runs programs at set times or on events | Attackers use scheduled tasks for persistence |
| Event Viewer (`eventvwr`) | Shows Security, System, Application logs | Main place to read logons and system events |
| Shared Folders (`fsmgmt.msc`) | Shows shares, open sessions, open files | Spot unexpected shares and remote access |
| Local Users and Groups (`lusrmgr.msc`) | Manage local users and groups | Spot new users or users added to Administrators |
| Performance (`perfmon`) | Performance data and monitors | Find strange resource use |
| Device Manager (`devmgmt.msc`) | Hardware and drivers | Spot odd drivers or devices |
| Disk Management (`diskmgmt.msc`) | Drives and partitions | See attached drives |
| Services and Applications (`services.msc`) | Windows services | Spot new or odd services |

## 4. System Information (`msinfo32`)
- Shows hardware, Windows version, system details, and software environment in one place
- Good for a quick overview of a machine during an investigation

## 5. Resource Monitor (`resmon`)
- Live view of CPU, memory, disk, and network per process
- The **Network** tab shows which process talks to which address and port
- Very useful to spot a suspicious process making connections

## 6. Command Prompt (`cmd`)
Useful commands:
- `hostname`: computer name
- `whoami`: current user
- `ipconfig`: network settings
- `netstat -ano`: connections and the PID using them
- `net user`: local users
- `tasklist`: running processes
- `cls`: clear the screen
- Add `/?` to any command to see its help, for example `ipconfig /?`

## 7. Registry Editor (`regedit`)
The Registry is a database of settings for Windows, hardware, and programs.

**Five root keys (hives):**
| Hive | Short | What it holds |
|---|---|---|
| HKEY_CLASSES_ROOT | HKCR | File types and what opens them |
| HKEY_CURRENT_USER | HKCU | Settings for the user logged in now |
| HKEY_LOCAL_MACHINE | HKLM | Settings for the whole computer |
| HKEY_USERS | HKU | Settings for all user profiles |
| HKEY_CURRENT_CONFIG | HKCC | Current hardware profile |

**Persistence places to remember (used on Day 12):**
- `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
- `HKLM\Software\Microsoft\Windows\CurrentVersion\Run`
- Also `RunOnce`

Safety: do not edit the Registry unless you know what you are doing. Back it up first (File, Export).

## 8. Windows security features
| Feature | What it does |
|---|---|
| Windows Update | Installs patches that fix security holes |
| Windows Security (Defender) | Virus and threat protection |
| Firewall | Allows or blocks network traffic in and out |
| BitLocker | Encrypts the whole drive. Stolen data cannot be read without the key |
| Volume Shadow Copy (VSS) | Keeps restore points and copies of files. Ransomware often deletes these |

## SOC angle (why this matters)
1. Resmon Network tab helps find processes with strange connections.
2. Task Scheduler, Run keys, and Services are the common places attackers hide.
3. Event Viewer is where most investigation evidence lives.
4. msinfo32 gives a quick machine summary.
5. Unpatched systems (no Windows Update) are easy targets.

## Mistakes to avoid
- Changing msconfig or the Registry without a backup.
- Turning off the firewall or Defender "just to test".
- Trusting a process name without checking its network activity and path.

