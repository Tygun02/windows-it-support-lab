# Windows lab environment

I use VMware Workstation to run a Windows Server 2022 domain controller and a Windows 11 Pro client. The controller hosts Active Directory Domain Services and DNS for `lab.local`.

| Component | Evidence |
| --- | --- |
| Virtual machine settings | [VMware configuration](https://github.com/Tygun02/ActiveDirectory-Lab-Homelab/blob/main/docs/img/vm-settings-summary.png) |
| Domain controller | [Server IP configuration](https://github.com/Tygun02/ActiveDirectory-Lab-Homelab/blob/main/docs/img/static-ip.png) and [AD DS installation](https://github.com/Tygun02/ActiveDirectory-Lab-Homelab/blob/main/docs/img/ad-installation.png) |
| Windows 11 client | [Workstation hostname](tickets/T001-DNS-Name-Resolution-Failure/02-hostname.png) and [DNS client settings](tickets/T001-DNS-Name-Resolution-Failure/03-dns-server-config.png) |
| Domain membership | [Join confirmation, sign-in check and AD computer record](tickets/T004-Domain-Join-Failure/README.md) |

[Lab architecture](Active-Directory-Homelab-Architecture.svg)
