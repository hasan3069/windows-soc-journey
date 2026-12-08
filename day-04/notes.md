# Day 4: Registry Forensics (Hives, MRU, Kovter Demo)

Source: video from my notes https://www.youtube.com/watch?v=wXPW-LRCTxQ (timestamps in brackets)

## Big idea
The Registry is a giant settings database. It also records what users and programs did, and malware can hide inside it. A SOC analyst uses it to prove what happened and to find hidden malware.

---

## 1. Basic Registry structure and terms [01:02]
**Purpose:** a collection of database-like files that store settings for the operating system, hardware, applications, user preferences, and security policies.

**Hierarchy (works like a file system):**
| Part | Like | What it does |
|---|---|---|
| Key | A folder | Holds subkeys and values |
| Subkey | A folder inside a folder | Nested key |
| Value | Data inside a key | Has a **name**, a **data type**, and the **data** |

**Common value data types**
| Type | Meaning |
|---|---|
| REG_SZ | A string (text) |
| DWORD | 32-bit number (often a yes/no toggle, 0 or 1) |
| REG_BINARY | Raw binary data |
| REG_EXPAND_SZ | String with environment variables (like %windir%) |
| REG_MULTI_SZ | Array of several strings |

---

## 2. Core system and user hives [02:36]
**Hive:** a self-contained file of keys, subkeys, and values. It is loaded into memory at boot or at user logon.

| Hive file | Location on disk | What it holds (forensic value) |
|---|---|---|
| SAM | `C:\Windows\System32\config` | Local user accounts, password hashes, group memberships, account metadata |
| SECURITY | `C:\Windows\System32\config` | Security policies, audit settings, cached domain credentials |
| SYSTEM | `C:\Windows\System32\config` | Hardware config, services, boot parameters, **Shimcache** |
| SOFTWARE | `C:\Windows\System32\config` | Installed applications, OS settings, system-wide settings |
| DEFAULT | `C:\Windows\System32\config` | Template profile used when a new user account is created |
| Amcache.hve | `C:\Windows\AppCompat\Programs` | Application execution, installed programs, drivers, shortcuts |
| NTUSER.DAT | `C:\Users\<username>\` | Per-user: programs run, file access, typed paths, preferences |
| UsrClass.dat | `C:\Users\<username>\AppData\Local\Microsoft\Windows\` | **Shellbags** (folders a user opened, even deleted ones) and **MUICache** |

**Easy memory trick**
- Five hives in `System32\config`: SAM, SECURITY, SYSTEM, SOFTWARE, DEFAULT
- Two per-user hives: NTUSER.DAT and UsrClass.dat
- Amcache.hve is separate, in `AppCompat\Programs`

---

## 3. Live vs offline analysis [05:45]
| Type | How | Notes |
|---|---|---|
| **Live system** | Use root handle keys: HKLM (maps to the system hives) and HKCU (maps to NTUSER.DAT). Tools: regedit, reg.exe, PowerShell | Quick, but you can change the system |
| **Offline** | Analyse hive files extracted from a triage image | **Preferred in forensics** because it preserves evidence integrity (the running system is not altered) |

---

## 4. MRU lists, timestamps, and data encoding [07:20]
**MRU (Most Recently Used) lists:** ordered lists of recent user actions. Examples: RecentDocs, typed paths in the Run dialog, search terms.

**Last Write timestamps**
- Stored in **UTC**.
- Stored at the **key level**, not on each value.
- Updated whenever any value inside that key changes.
- Careful: the timestamp tells you the key changed, not which value.

**Encoded data you may need to decode**
| Format | Where you see it |
|---|---|
| Raw hexadecimal | Many binary values |
| Windows FILETIME | 64-bit timestamps |
| ROT13 | UserAssist entries |
| Base64 | App and malware configuration |

Tools like **Registry Explorer** have built-in decoders for these formats.

---

## 5. Practical demo: hunting fileless malware (Kovter) [10:00]
**What Kovter is:** a click-fraud Trojan. It stores its encrypted payload and obfuscated scripts **in the Registry** instead of as normal files on disk. This is called **fileless** malware.

**Step 1: Watch it live with Process Monitor (Procmon) [11:14]**
- Filter for `RegCreateKey` events from the malware.
- It creates randomly named subkeys under `HKLM\SOFTWARE\WOW6432Node`.
- (WOW6432Node is used for 32-bit programs on 64-bit Windows.)

**Step 2: Inspect the payload in Registry Explorer [13:15]**
Inside the random key there are two large `REG_SZ` string values:
1. One holds garbled, **encrypted binary payload** data.
2. One holds heavily **obfuscated JavaScript** (it uses `String.fromCharCode`, `parseInt`, and random variable padding). It decodes and runs the payload using legitimate Windows processes.

**Step 3: Hunt it offline (triage technique) [15:36]**
- Normal registry values are small (file paths, flags, short strings).
- In Registry Explorer, search for a **minimum value data size** (for example, more than 100,000 bytes).
- Together with **random key names under WOW6432Node**, the large malicious blobs stand out immediately.

---

## SOC angle (why this matters)
1. Hives show who ran what (Amcache, Shimcache, NTUSER.DAT) and what folders were opened (Shellbags).
2. SAM and SECURITY hives are attack targets (password hashes and cached credentials).
3. Fileless malware leaves no normal file, so check the Registry for big values and random key names.
4. Last Write time helps build a timeline, but remember it is per key and in UTC.
5. Work on copies (offline) so you do not damage evidence.

## Red flags to remember
- Very large registry values (over 100,000 bytes).
- Randomly named keys under `HKLM\SOFTWARE\WOW6432Node`.
- Obfuscated JavaScript inside a registry string.
- Unexpected changes in Run keys (see Day 2 and Day 12).

## Mistakes to avoid
- Editing the Registry on an evidence machine.
- Thinking Last Write time tells you which value changed.
- Forgetting that timestamps are in UTC, not local time.
- Looking only for files and forgetting the Registry can hold malware.

## Connection to Day 2
Day 2: root keys (HKCR, HKCU, HKLM, HKU, HKCC) and Run keys. Day 4: the hive files behind those root keys and what they can prove.

## My own notes (write here)
- 
