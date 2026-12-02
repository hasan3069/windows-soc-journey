# Core Windows Processes (study on Days 3-4)

Rule: know the NAME, PATH, PARENT, and NUMBER OF COPIES. If one is wrong, investigate.

| Process | Parent | Notes |
|---|---|---|
| System | (none) | PID is always 4. Runs in kernel mode |
| smss.exe | System | Session manager. Starts csrss and wininit. Exits after starting them |
| csrss.exe | smss.exe (gone) | Parent is not visible because smss exits. Several copies is normal |
| wininit.exe | smss.exe (gone) | Starts services.exe and lsass.exe. One copy |
| services.exe | wininit.exe | Service Control Manager. One copy |
| svchost.exe | services.exe | Hosts services. Many copies is normal. Real ones use `-k` in the command line |
| lsass.exe | wininit.exe | Checks logons, creates access tokens. **One copy only.** Attackers dump it to steal passwords |
| winlogon.exe | smss.exe (gone) | Handles the logon screen |
| explorer.exe | userinit.exe (gone) | The user's desktop and taskbar |

Path for all of these: `C:\Windows\System32\` (explorer.exe is in `C:\Windows\`).

## Red flags
- Misspelled names: `svch0st.exe`, `scvhost.exe`, `lsasss.exe`
- Wrong path (running from Temp, Downloads, AppData)
- Wrong parent (for example svchost.exe not started by services.exe)
- Two copies of lsass.exe
- svchost.exe with no `-k` argument
