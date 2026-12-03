## Certified
### Info:
- Name: **Certified**
- OS: **Windows**
- Type: **Assumed Compromise**
- Difficulty: **Medium**
- Status: **Retired**

### Content:
- [**`testing.md`**](https://github.com/cac3r/htb_machines/blob/main/certified/testing.md)                - Raw notes / working log
- [**`report.pdf`**](https://github.com/cac3r/htb_machines/blob/main/certified/report.pdf)                - Professional report
- [**`attack_chain.png`**](https://github.com/cac3r/htb_machines/blob/main/certified/attack_chain.png)   - Attack chain diagram
- `screenshots/`           - Supporting screenshots

---
---
### Brief:
#### Recon & Enum
Starting the test against the target system `DC01.certified.htb` authenticated as `judith.mader` as this is an assumed breach engagement. After network reconnaissance and basic SMB, LDAP authenticated enumeration, start collecting domain data via LDAP and using BloodHound. Analyzing BloodHound graphs discover a chain of ACEs that enable to escalate and pivot to higher privilege accounts within the domain.
#### Chain of ACEs
##### `judith.mader` > WriteOwner > `Management` group: Add self to group
First, abuse `judith.mader` WriteOwner outbound control over `Management` group by making `judith.mader` the owner of the group, granting full control and finally adding the account to the group, now gaining the target group privileges.
##### `Management` group > GenericWrite > `management_svc`: Shadow Credentials
Now as a member of `Management` group, `judith.mader` holds GenericWrite ACE over `management_svc`, abusing it by employing Shadow Credentials technique, generating key pair, writing public key to `management_svc` account atribute (`msDS-KeyCredentialLink`) and using private key to authenticate as target account using Kerberos passwordless login (PKINIT) to recover a certificate (`.pfx`). Authenticating via ADCS with the certificate return the account NTLM hash. As `management_svc` is a member of Remote Management Users, Pass-the-Hash to connect to the target system via WinRM. (user.txt)
##### `management_svc` > GenericAll > `ca_operator`: Reset Password
As `management_svc` abuse `GenricAll` outbound control over `ca_operator` by simply changing the target account password.
#### ADCS abuse: GenericAll > `ca_operator` + Enrollment rights > ESC9 Client Auth template
##### Analysis
With BloodHound find `ca_operator` has enrollment rights over a certificate template `CertifiedAuthentication`. Analyzing vulnerable certificate templates with `certipy` discover that the template `CertifiedAuthentication` is vulnerable to ESC9, the template is configured to omit SID security extension. Lacking that extension, the domain controller falls back from strong (SID-based) certificate mapping to weak UPN mapping. 
##### Abuse
Having GenericAll permission as `management_svc` over `ca_operator` with enrollment rights to a ESC9 vulnerable template used for Client Authentication, can abuse both conditions by writing administrator UPN to the target account `ca_operator` and, as this written account, request a certificate for the vulnerable template that now points at administrator UPN, returning a certificate for administrator. Once having the certificate, revert targeted account UPN back to normal to avoid UPN duplication conflict, if not done, the legitimate administrator and targeted account (now with written UPN) would have same UPN, causing errors. Then authenticate with certificate and return the administrator NTLM hash. Pass-the-Hash to connect to target system via WinRM as administrator. (root.txt)
#### Post-Exploitation & Persistence
As a Domain Admin abuse domain replication rights to return `krbtgt` NTLM hash and Kerberos keys. After KDC rejecting a RC4 encrypted golden ticket for `Administrator` forged with `krbtgt` NT hash, forge a new one using the `krbtgt` aes256 key instead and KDC accepts it, connecting via WinRM (Pass-the-Ticket), gaining persistent access over the domain as a Domain Administrator.

---
---
### Techniques:
- ACL abuses:
	- **WriteOwner** over group -> Grant ownership, Full control and Add to group)
	- **GenericWrite** over user -> Shadow Credentials
	- **GenericAll** over user -> Change password
- **ESC9** UPN mapping + Write control (example: **GenericAll**) over account with Client Auth template enrollment rights:
	1. Set Admin UPN to target account with Client Auth enrollment rights
	2. Request cert for Client Auth template (now with UPN pointing to Admin)
	3. Revert modified account UPN back to normal
	4. Authenticate using admin cert -> Admin NTLM hash
- Post-exploitation & persistance, forgging a golden ticket for DA using `krbtgt` aes256 key. (Target KDC rejects RC4 encrypted tickets forged with NT hash)

---
---
### Lesson:
#### Shadow credentials using `pywhisker` instead of `certipy`. Get pfx and pass it to certipy to get the account NTLM

If `certipy` shadow fails: Use `pywhisker` to get certificate

```
python3 pywhisker.py -d "certified.htb" -u "judith.mader" -p "judith09" --target "management_svc" --action "add" -v
```

![](screenshots/12.png)

Got cert `biGJzTRR.pfx`

Get the NTLM Hash passing the produced pfx cert

```
certipy auth -domain certified.htb -username 'management_svc' -pfx biGJzTRR.pfx -password 'LOfB4GKYzIYvMspugN02' -dc-ip 10.129.231.186
```

![](screenshots/13.png)

---
#### Forge golden tickets using `krbtgt` aes256 Key instead of NT hash

![](screenshots/27.png)

`TGT has been revoked`. KDC is rejecting the forged ticket

Error after passing ticket forged with `krbtgt` NT hash

If domain disables RC4 encrypted tickets, forge golden tickets using the `krbtgt` aes256 key

Example:

`krbtgt` aes256 key:
```
cb9001c5adc47b87a45b7eaf0e9cdd207a8fe7224007fde96bb55ee9063c5b89
```

```
impacket-ticketer -aesKey 'cb9001c5adc47b87a45b7eaf0e9cdd207a8fe7224007fde96bb55ee9063c5b89' -domain-sid S-1-5-21-729746778-2675978091-3820388244 -domain certified.htb Administrator
```

Exporting new ticket and trying to connect again

```
export KRB5CCNAME=Administrator.ccache
evil-winrm -r certified.htb -K Administrator.ccache -i DC01.certified.htb
```

![](screenshots/28.png)

Why the golden ticket forged with aes256 key works and the one forged with NT hash dont? *(Claude Opus 4.8 response)*

Why NT hash forced an RC4 ticket:
- When you forge with `-nthash`, you're handing the tool the **NT hash — which _is_ the RC4 key**. That's the only key it can make a ticket with, so ticketer produces an **RC4-encrypted** golden ticket. You physically can't produce an AES ticket from the NT hash, because the AES key can't be derived from it — AES derivation needs the plaintext password (or the already-computed AES key). That's exactly why DCSync dumps the stored `aes256-cts-hmac-sha1-96` key separately: so you _can_ forge AES tickets. Feeding ticketer `-aesKey` made an AES256 ticket.

Why the DC rejected the RC4 one:
- The target domain has **RC4 disabled** — hardened via the GPO "Network security: Configure encryption types allowed for Kerberos" (or the account's `msDS-SupportedEncryptionTypes` flags) set to AES-only. On an AES-only KDC, a TGT encrypted with RC4 uses an etype the DC simply won't accept, so it refuses it — and evil-winrm's GSSAPI layer surfaced that refusal as the generic "TGT has been revoked." The key was correct; the _cipher_ wasn't allowed. Switch to AES256 and the ticket is in an accepted etype → it works.
