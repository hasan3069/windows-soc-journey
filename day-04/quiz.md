# Day 4 Quiz: Registry Forensics

1. How is the Registry structured? **Keys and subkeys are like folders. Values inside them hold the data**
2. Which value type is a 32-bit number or toggle? **DWORD**
3. Which hive holds local user accounts and password hashes? **SAM**
4. Which hive file stores Shellbags? **UsrClass.dat**
5. Why is offline analysis preferred? **It preserves evidence integrity**
6. Where are Last Write timestamps stored? **At the key level, in UTC**
7. Which encoding is used in UserAssist? **ROT13**
8. How do you hunt Kovter-style malware? **Search for unusually large registry values and random key names under WOW6432Node**

## Extra questions to test yourself
9. Name the five hives in C:\Windows\System32\config. **SAM, SECURITY, SYSTEM, SOFTWARE, DEFAULT**
10. Where is NTUSER.DAT? **C:\Users\<username>\**
11. Which hive holds Shimcache? **SYSTEM**
12. Where is Amcache.hve? **C:\Windows\AppCompat\Programs**
13. What does MRU stand for? **Most Recently Used**
14. What is a hive? **A self-contained file of keys, subkeys, and values, loaded at boot or logon**
15. What is fileless malware? **Malware that stores its payload in places like the Registry instead of normal files**
16. Which tool watches registry activity live? **Process Monitor (Procmon)**
17. Which tool is used to inspect hives offline? **Registry Explorer**
18. HKCU maps to which hive file? **NTUSER.DAT**
19. Which value data type holds raw binary data? **REG_BINARY**
20. Which tool filter shows key creation in Procmon? **RegCreateKey**

Score: __ / 20
