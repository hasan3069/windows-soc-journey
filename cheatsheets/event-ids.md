# Windows Event IDs (study on Days 5-6)

Full list: https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/

## Security log: logons
| ID | Meaning | Why SOC cares |
|---|---|---|
| 4624 | Successful logon | Check logon type and source IP |
| 4625 | Failed logon | Many of these means brute force or password spraying |
| 4634 | Logoff | Helps build a timeline |
| 4648 | Logon with explicit credentials | Possible lateral movement |
| 4672 | Special privileges assigned (admin logon) | Watch for unexpected admin logons |

## Logon types (inside 4624 and 4625)
| Type | Meaning |
|---|---|
| 2 | Interactive (at the keyboard) |
| 3 | Network (file shares, many remote actions) |
| 4 | Batch (scheduled tasks) |
| 5 | Service |
| 7 | Unlock |
| 10 | RemoteInteractive (**RDP**) |

## Security log: accounts and groups
| ID | Meaning |
|---|---|
| 4720 | User account created |
| 4722 | User account enabled |
| 4724 | Password reset attempt |
| 4726 | User account deleted |
| 4732 | User added to a security group |
| 4738 | User account changed |

## Process, tasks, services, logs
| ID | Log | Meaning |
|---|---|---|
| 4688 | Security | New process created (needs auditing turned on) |
| 4698 | Security | Scheduled task created |
| 7045 | System | New service installed |
| 1102 | Security | Audit log was cleared (very suspicious) |
| 104 | System | Event log was cleared (very suspicious) |

## Kerberos and NTLM (Day 11)
| ID | Meaning |
|---|---|
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |
| 4776 | NTLM authentication attempt |

## Sysmon event IDs (Day 9)
| ID | Meaning |
|---|---|
| 1 | Process created |
| 3 | Network connection |
| 7 | Image (DLL) loaded |
| 8 | CreateRemoteThread (possible injection) |
| 10 | Process accessed (for example lsass) |
| 11 | File created |
| 13 | Registry value set |
| 22 | DNS query |

Tip: use the Logon ID to link a logon event to the actions that followed it.
