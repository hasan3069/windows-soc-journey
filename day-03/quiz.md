# Day 3 Quiz: Core Windows Processes

1. Normal PID of the System process? **4**
2. Normal parent of svchost.exe? **services.exe**
3. How many lsass.exe should run? **Exactly one**
4. Which process starts services.exe and lsass.exe? **wininit.exe**
5. Which argument should a real svchost.exe have? **-k**
6. Which is a red flag? **lsass.exe running from C:\Users\Public\Temp** (wrong path)
7. Why can't you see a parent for csrss.exe? **smss.exe exits after starting it, so the parent is gone**
8. Why do attackers target lsass.exe? **It handles logons and holds credentials, so they try to dump it**

## Extra questions to test yourself
9. What are the 5 points to check for every process? **Image path, parent process, instance count, user account, start time**
10. What is an instance? **One running copy of a program**
11. What is a DLL? **A shared toolbox of code that programs borrow**
12. Why do you see many svchost.exe copies? **Each copy hosts a different group of services**
13. Name normal -k values. **netsvcs, RPCSS, DcomLaunch**
14. Where does explorer.exe live? **C:\Windows (not System32)**
15. What does userinit.exe do? **Runs logon tasks and then starts explorer.exe**
16. What does winlogon.exe do? **Handles logon and logoff, starts logonui.exe, and passes credentials to lsass.exe**
17. Which Volatility plugin shows the process family tree? **pstree**
18. Which Volatility plugin can find processes that already exited? **psscan**
19. What should you do with a suspicious svchost.exe? **Investigate first. Do not just kill it**
20. Spot the typo: svchost, scbhost, lsass. **scbhost**

Score: __ / 20
