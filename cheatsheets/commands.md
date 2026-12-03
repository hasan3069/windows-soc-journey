# Useful Windows commands and tools

## Run box (press Win + R)
| Type | Opens |
|---|---|
| `cmd` | Command Prompt |
| `powershell` | PowerShell |
| `taskmgr` | Task Manager |
| `eventvwr` | Event Viewer |
| `services.msc` | Services |
| `regedit` | Registry Editor |
| `msconfig` | System Configuration |
| `lusrmgr.msc` | Local Users and Groups |
| `compmgmt.msc` | Computer Management |
| `control` | Control Panel |
| `msinfo32` | System Information |
| `resmon` | Resource Monitor |
| `taskschd.msc` | Task Scheduler |
| `devmgmt.msc` | Device Manager |
| `diskmgmt.msc` | Disk Management |
| `fsmgmt.msc` | Shared Folders |
| `perfmon` | Performance Monitor |

## Command line
| Command | Use |
|---|---|
| `whoami` | Current user |
| `whoami /priv` | Your privileges |
| `hostname` | Computer name |
| `ipconfig /all` | Network details |
| `netstat -ano` | Connections and the process ID using them |
| `tasklist` | Running processes |
| `net user` | List local users |
| `net localgroup administrators` | Who is an admin |
| `schtasks /query` | Scheduled tasks |
| `dir /r` | Show alternate data streams |
| `wevtutil el` | List event logs |

## PowerShell
| Command | Use |
|---|---|
| `Get-Process` | Running processes |
| `Get-Service` | Services |
| `Get-WinEvent -LogName Security -MaxEvents 20` | Read recent security events |
| `Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625}` | Find failed logons |
| `Get-LocalUser` | Local users |
