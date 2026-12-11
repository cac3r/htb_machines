## Knife
### Info:
- Name: **Knife**
- OS: **Linux**
- Type: **Unauthenticated**
- Difficulty: ***(Very)* Easy**
- Status: **Retired**

### Content:
- [**`testing.md`**](https://github.com/cac3r/htb_machines/blob/main/knife/testing.md)                - Raw notes / working log
- [**`report.pdf`**](https://github.com/cac3r/htb_machines/blob/main/knife/report.pdf)                - Professional report
- [**`attack_chain.png`**](https://github.com/cac3r/htb_machines/blob/main/knife/attack_chain.png)   - Attack chain diagram
- `screenshots/`           - Supporting screenshots

---
---
### Brief:
#### Recon & Enum
Starting the test against the target system unauthenticated. After host reconnaissance enumerate the exposed website at port 80 and find is running PHP 8.1.0-dev which is backdoored, someone managed to introduce malicious code into the PHP source code repository as a hidden backdoor to achieve RCE.
#### PHP 8.1.0-dev backdoor -> Shell as `james`
The backdoor is abused sending commands via `User-Agentt` header. This enables RCE as `james`. Execute a base64 encoded Bash reverse shell to obtain a shell as `james`.
#### `knife` sudo privilege abuse -> Shell as `root`
Enumerating sudo privileges as `james` find permission to execute `/usr/bin/knife` as root without providing password. This is abused by employing `knife` function to execute Ruby code (present in GTFObins). Executing `/bin/bash` with sudo via Ruby `exec` function obtain a shell as `root`.

---
---
### Techniques:
- Exploiting Backdoored PHP 8.1.0-dev -> RCE
- Abusing `knife` sudo privilege, execute `/bin/bash`-> Shell as root

---
---
### Lesson:
##### 1. "Backdoored `<tech>`" meaning and example for PHP 8.1.0-dev

Searching for PHP version find RCE vulnerability: https://www.exploit-db.com/exploits/49933. PHP 8.1.0-dev version was released with a backdoor. An attacker can execute arbitrary code by sending the `User-Agentt` header. The  exploit uses the backdoor to provide a pseudo shell on the host.

A backdoored technology happens when the source code is affected by malicious code. PHP development version `8.1.0-dev` was temporarily compromised in 2021. Someone managed to introduce malicious code into the PHP source code repository as a hidden backdoor to achieve RCE.

This is an example of a software supply-chain attack.

---
##### 2. Why sometimes need password to enum sudo privs and sometimes dont?

Have no password but can enumerate sudo privileges any ways

```
sudo -l
```

![](screenshots/08.png)


The sudoers option: `listpw` controls when `sudo -l` requires authentication.

| Value    | Behavior                                                               |
| -------- | ---------------------------------------------------------------------- |
| `never`  | Never requires a password to list privileges.                          |
| `always` | Always requires a password.                                            |
| `any`    | Requires authentication if any matching sudo rule requires a password. |
| `all`    | Requires authentication if all matching sudo rules require a password. |

---
##### 3. `knife` binary sudo privilege

What is `knife` used for?

`Chef Infra` is a configuration-management platform used to automate server configuration and infrastructure management. `knife` is its command-line interface (CLI).

Administrators use it to interact with Chef infrastructure, manage nodes, configure environments, and execute administrative operations.

Knife is written in Ruby and provides functionality to execute Ruby code with `knife exec`.

In this test:

Can run `/usr/bin/knife` as root without providing password

Searching on GTFObins: https://gtfobins.org/gtfobins/knife/#inherit

```
sudo /usr/bin/knife exec -E '/bin/bash'
```

Error

As `knife` is a Ruby tool, the `exec -E `argument needs valid ruby code. To execute system commands with Ruby: `exec "<cmd>"`

```
sudo /usr/bin/knife exec -E 'exec "/bin/bash"'
```

Works, shell as root.
