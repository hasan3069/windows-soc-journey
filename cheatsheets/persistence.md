# Persistence: where attackers hide to survive a reboot (study on Day 12)

| Place | Details |
|---|---|
| Registry Run keys | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` and `HKLM\...\Run`. Also `RunOnce` |
| Startup folder | `C:\Users\<name>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup` |
| Scheduled tasks | Event 4698. View with `schtasks` or Task Scheduler |
| Services | Event 7045. View with `services.msc` or `sc query` |
| New user accounts | Events 4720 and 4732 |
| Winlogon registry keys | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon` |
| WMI event subscriptions | Harder to see. Advanced topic |

Tool to check many of these at once: **Sysinternals Autoruns**.

MITRE ATT&CK: T1547 (Boot or Logon Autostart), T1053 (Scheduled Task), T1543 (Create or Modify System Process), T1136 (Create Account).
