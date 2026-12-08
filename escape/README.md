## Escape
### Info:
- Name: **Escape**
- OS: **Windows**
- Type: **Unauthenticated**
- Difficulty: **Medium**
- Status: **Retired**

### Content:
- [**`testing.md`**](https://github.com/cac3r/htb_machines/blob/main/escape/testing.md)                - Raw notes / working log
- [**`report.pdf`**](https://github.com/cac3r/htb_machines/blob/main/escape/report.pdf)                - Professional report
- [**`attack_chain.png`**](https://github.com/cac3r/htb_machines/blob/main/escape/attack_chain.png)   - Attack chain diagram
- `screenshots/`           - Supporting screenshots

---
---
### Brief:
#### Recon & Enum
Starting the test against the target system `DC.SEQUEL.HTB` unauthenticated. After host reconnaissance discover common services for a Domain Controller inside an Active Directory domain (DNS, Kerberos, LDAP, and other). Checking unauthenticated access, find `guest` account is enabled and have access to read `Public` SMB share.
#### Credential Harvesting
##### Exposed PDF file disclosing credential for MSSQL access
Accessing the `Public` share as `guest` find a PDF file `SQL Server Procedures.pdf` that discloses potential users and a credential to access MSSQL. (`PublicUser:GuestUserCantWrite1`).
##### Abuse MSSQL `xp_dirtree` to capture service account hash and crack it
As `PublicUser` access MSSQL and after finding no interesting DBs or privileges, abuse `xp_dirtree` function to point at a resource in the attacker system which, with a running rogue SMB server (Responder), is able to capture the inbound SMB authentication from MSSQL to fetch the resource, disclosing the service account (`sql_svc`) Net-NTLMv2 hash. This hash is cracked with mode `5600` and rockyou password list, recovering plaintext password: `REGGIE1234ronnie`. Validating credential across services find `sql_svc` have WinRM access. Connected as `sql_svc` via WinRM.
#### SQLserver logs disclosing user credential via auth errors
Navigating target system as `sql_svc` can read logs under `C:\SQLserver\Logs\`. Reading logs (`ERRORLOG.BAK`) find auth errors (Logon failed for user "x") disclosing 2 usernames. As the second one does not match a domain user and first does, plus it looks like a password, assume it conforms a credential and find out is valid (`Ryan.Cooper:NuclearMosquito3`). The user typed the password as username.
#### Enrollment rights over ESC1 vulnerable template for Client Auth -> Administrator
Enumerating with BloodHound find ADCS is present and use certipy to enumerate vulnerable templates as `Ryan.Cooper`. Find a certificate template `UserAuthentication` vulnerable to ESC1, used for Client Authentication and with enrollment rights as a Domain Users. This ESC1 vulnerable template (where enrollee supplies subject) is abused as `Ryan.Cooper` (Domain User) by requesting a certificate supplying administrator UPN, returning a certificate for administrator (`administrator.pfx`). Pass this certificate to return the administrator NTLM hash, enabling to Pass-the-Hash to connect to target system via WinRM.
#### Post- Exploitation & Persistence
Abuse Domain Admin replication rights to disclose `krbtgt` account secrets. Use it's aes256 key to forge a Golden Ticket for administrator and Pass-the-Ticket to connect via WinRM again, now ensuring persistent access as a Domain Administrator. 

---
---
### Techniques:
- Capture SQL service account hash via MSSQL `xp_dirtree` pointing at attacker system running rogue SMB server (responder) 
- Reading SQLserver logs -> Disclose credential in history log
- Abusing ESC1 template -> Administrator
- Post exploitation & persistence, Golden Ticket
