# Day 1: Windows Fundamentals 1

Room: https://tryhackme.com/room/windowsfundamentals1xbx

## Big idea
A SOC analyst must know what is NORMAL on Windows, so they can spot what is ABNORMAL.

## 1. Windows editions
- Home: for normal users
- Pro: for small business and power users
- Enterprise: for big companies (most SOC work is here)
- Server: runs services (Active Directory, file shares, web)

## 2. The desktop (GUI)
- Desktop, Start Menu, Taskbar
- System tray (notification area, bottom right): shows background apps
- Recycle Bin

## 3. File systems
| File system | Notes |
|---|---|
| FAT16 / FAT32 | Old. No file permissions. FAT32 max file size is 4 GB |
| exFAT | For USB drives and SD cards. Larger files than FAT32 |
| NTFS | Default for Windows. Used for the main drive |

**NTFS features (remember these):**
- Permissions on files and folders (who can read, write, run)
- Journaling (helps recover after a crash)
- Encryption (EFS)
- Compression
- Volume Shadow Copy (backups and restore points)
- Alternate Data Streams (ADS): hidden data attached to a file. Attackers can hide data here. Check with `dir /r` or Sysinternals `streams`.

## 4. Important folders
| Folder | What it holds |
|---|---|
| `C:\Windows` | The operating system |
| `C:\Windows\System32` | Core system programs and DLLs (cmd.exe, svchost.exe, lsass.exe) |
| `C:\Program Files` | 64-bit programs |
| `C:\Program Files (x86)` | 32-bit programs |
| `C:\ProgramData` | Hidden. Shared app data (malware sometimes hides here) |
| `C:\Users\<name>` | A user's profile: Desktop, Documents, Downloads, AppData |
| `C:\Users\<name>\AppData` | Hidden. App settings. Malware often runs from here |
| `C:\Windows\Temp` and `%temp%` | Temporary files. Malware often drops files here |

**SOC red flag:** a system program (like svchost.exe) running from `Temp`, `Downloads`, or `AppData` instead of `System32`.

## 5. Environment variables
| Variable | Usually means |
|---|---|
| `%windir%` or `%systemroot%` | C:\Windows |
| `%userprofile%` | C:\Users\<name> |
| `%appdata%` | C:\Users\<name>\AppData\Roaming |
| `%temp%` | The user's temp folder |
| `%programfiles%` | C:\Program Files |

## 6. User accounts
- **Administrator:** can change anything on the system
- **Standard user:** limited, needs admin approval for system changes
- **Principle of least privilege:** give users only the access they need
- Manage with `lusrmgr.msc` (Local Users and Groups) or `net user`
- Every account has a SID (Security Identifier). The built-in Administrator SID ends in **-500**.

## 7. UAC (User Account Control)
- Asks for permission before changes that need admin rights
- Stops malware from changing the system silently
- 4 levels, from "Always notify" to "Never notify". Never notify is dangerous.
- Open with `UserAccountControlSettings.exe`

## 8. Control Panel vs Settings
- Settings is the new modern app. Control Panel is the old one and still has many tools.
- Open Control Panel with `control`

## 9. Task Manager (open with Ctrl + Shift + Esc)
| Tab | What it shows |
|---|---|
| Processes | Running apps and background processes |
| Performance | CPU, memory, disk, network use |
| Startup | Programs that start with Windows (malware loves this) |
| Users | Who is logged in |
| Details | Process IDs (PID) and more detail |
| Services | Background services |

Tip: right-click a process and choose **Open file location** to check where it really runs from.

## SOC angle (why this matters)
1. Know normal folders, so you spot files in strange places.
2. Know user rights, so you spot an attacker using admin accounts.
3. Know Task Manager and Startup, so you can find odd processes and persistence.
4. NTFS permissions and ADS matter in investigations.

## Mistakes to avoid
- Thinking an `.exe` named like a Windows file is safe. Always check its path.
- Setting UAC to never notify.
- Ignoring hidden folders (AppData, ProgramData).

