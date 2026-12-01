## Sauna
### Info:
- Name: **Sauna**
- OS: **Windows**
- Type: **Unauthenticated**
- Difficulty: **Easy**
- Status: **Retired**

### Content:
- [**`testing.md`**](https://github.com/cac3r/htb_machines/blob/main/sauna/testing.md)                - Raw notes / working log
- [**`report.pdf`**](https://github.com/cac3r/htb_machines/blob/main/sauna/report.pdf)                - Professional report
- [**`attack_chain.png`**](https://github.com/cac3r/htb_machines/blob/main/sauna/attack_chain.png)   - Attack chain diagram
- `screenshots/`           - Supporting screenshots

---
---
### Brief:
#### Recon & Enum
Starting the test against the target system `SAUNA.EGOTISTICAL-BANK.LOCAL` unauthenticated. After host reconnaissance find DNS, Kerberos, LDAP and more services revealing the target system is a Windows server running as a Domain Controller inside an Active Directory environment. After enumerating services unauthenticated, brute force usernames via Kerberos to discover any valid domain account (using kerbrute tool, automatically requesting authentication for each entry in a wordlist and comparing Kerberos responses status to determine if an entry is valid), finding two valid accounts, `hsmith` and `fsmith`.
#### Credential harvesting and account pivoting
##### User with No Pre-auth enabled: Pivot to `fsmith` account
Checking whether any of the valid accounts have No Pre-auth attribute set detect `fsmith` does, enabling to request authentication without providing a password and capture the AS-REP hash for the account. The hash is cracked with hashcat mode 18200 and rockyou.txt password list, recovering plaintext password: `Thestrokes23`. After analyzing now owned user `fsmith` privileges and memberships using BloodHound, discover it is a member of Remote Management Users group, enabling to connect to the target system via WinRM. (user.txt)
##### Winlogon autologon credential: Pivot to `svc_loanmgr` account
Since no special token privileges or group membership are found for user `fsmith`, run WinPEAS (automated Local Privilege Escalation enumeration tool for Windows systems) to find any potential path to escalate privileges. After a reading of the first few sections of output, under "Additional Winlogon Credentials Check" section, identify a plaintext autologon credential stored in the Winlogon registry key (`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`). The credential discovered `svc_loanmanager`: `Moneymakestheworldgoround!` is not valid, but comparing account name to previously discovered accounts, it matches `svc_loanmgr` (shorten name) and the password is valid for this account *(more on why in Additional section below)*.
##### DCSync: Pivot to `Administrator` (DA) account + persistence
Analyzing the new controlled account using BloodHound, discover `svc_loanmgr` has replication rights over the target domain `EGOTISTICAL-BANK.LOCAL`. Abuse this permission to DCSync, replicating the Domain and with it recover all accounts NTLM hashes. Use `Administrator` (DA) NT hash to Pass-the-Hash to connect via WinRM and `krbtgt` NT hash to request a golden ticket for `Administrator` (DA), enabling persistence, and proving it by connecting again to the target system now doing Pass-the-Ticket using Kerberos authentication. (root.txt)

Additional: 

After discussing with Claude Opus 4.8, concluded that: The autologon `DefaultUserName` is just a static string written into the registry at the moment autologon was configured. It does not auto-update if the account is later renamed. So after the account is renamed, previous account name stays in registry, while new real account name is updated (`svc_loanmanager` -> `svc_loanmgr`).

---
---
### Techniques:
- Enumerating domain accounts unauthenticated by brute forcing usernames via kerberos authentication (using kerbrute)
- AS-REP roasting, cracking AS-REP hash recovered due to user account with No Pre-auth enabled (using impacket GetNPUsers)
- Enumerating Privilege Escalation paths with WinPEAS
	- Plaintext credential under Winlogon credentials check 
- DCSync, abusing replication rights -> All domain accounts NTLM
- Post-exploitation & persistence, getting Golden ticket using `krbtgt` account and passing it (PtT) to connect via WinRM

---
---
### Lesson:
#### Winlogon Autologon check

WinPEAS calls this out. Having access to system, can also manually check for autologin enabled and entries:

```
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
```

![](screenshots/29.png)

Why would a Domain Controller or any Server / Client in AD have autologon enabled? *(Claude Opus 4.8 response)*
- **Convenience during setup/testing that never got cleaned up.** Someone was building or troubleshooting the DC, got sick of typing the password on every reboot, flipped on autologon "temporarily"… and then it shipped to production like that. This is the most common one. It's not malice, it's a temporary hack that outlived its purpose.
- **A scheduled task or script "needed" an interactive session.** Admins sometimes wire up some job — a backup, a monitoring agent, a crusty legacy app — that they _think_ needs a logged-in desktop session to run, so they autologon the service account to keep a session alive. This is both lazy _and_ wrong: that's what service accounts, scheduled tasks running whether-or-not-logged-in, and gMSAs are for. It usually signals the admin didn't know the proper mechanism.
