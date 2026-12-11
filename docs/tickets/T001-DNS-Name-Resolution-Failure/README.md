# T001 – Remote Desktop cannot find the workstation by name

A Remote Desktop connection from the Windows 11 lab client stopped before sign-in. The error named `WIN11-CLIENT.LAB.local`. I checked which hostname was actually registered before changing the client or the DNS server.

| Check | What the capture shows |
| --- | --- |
| [Connection error](01-error.png) | Remote Desktop could not find the computer name entered. |
| [Workstation identity](02-hostname.png) | The `hostname` command returned `TestWin11`. |
| [Adapter settings](03-dns-server-config.png) | The client had the `lab.local` DNS suffix, IP address `192.168.244.128` and DNS server `192.168.244.135`. |
| [Lookup result](04-nslookup.png) | Both `nslookup TestWin11` and `nslookup TestWin11.lab.local` returned `192.168.244.128` after an initial timeout. |

The name in the connection error differed from the workstation’s actual hostname. The lookup confirms the correct name for the client. A connection from another lab machine to `TestWin11.lab.local` would test whether Remote Desktop reaches sign-in. The successful lookup alone does not establish an RDP session.

[Related investigation into a refusal at sign-in](../T002-RDP-Access-Denied-Group-Policy/README.md)
