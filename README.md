# Windows IT Support Lab

I use a Windows 11 workstation and a Windows Server 2022 domain controller to investigate first-line support requests. Each ticket links to the checks I ran and the evidence I collected.

## Support tickets

| Ticket | Support request | Investigation | Outcome |
| --- | --- | --- | --- |
| T001 | [Workstation name lookup](docs/tickets/T001-DNS-Name-Resolution-Failure/README.md) | Compare the RDP target with the registered hostname and DNS result. | DNS resolved `TestWin11`. The RDP connection still needs a retest. |
| T002 | [Remote Desktop sign-in denied](docs/tickets/T002-RDP-Access-Denied-Group-Policy/README.md) | Trace a denied sign-in to account membership and the applied policy. | The deny-list edit and policy refresh are documented. A new sign-in is pending. |
| T003 | [Group Policy scope](docs/tickets/T003-Group-Policy-Not-Applying/README.md) | Check computer placement and the signed-in user’s applied policies. | The workstation was moved to the correct OU. Two user policies were verified. |
| T004 | [Domain join failure](docs/tickets/T004-Domain-Join-Failure/README.md) | Verify connectivity, the domain join and the computer record. | Windows confirmed the domain join, a domain user signed in and the computer appeared in AD. |
| T005 | [Printer queue error](docs/tickets/T005-Windows-Printer-Queue-Error/README.md) | Investigate a failed test page and explain the next steps to the user. | The test page failed in the queue. The driver was identified. A fresh print test is pending. |


## Lab environment

VMware Workstation hosts a Windows Server 2022 domain controller (`DC01`) and a Windows 11 Pro workstation (`TestWin11`) in the `lab.local` domain.

![Diagram of the Windows support lab](docs/Active-Directory-Homelab-Architecture.svg)

- [Windows lab setup and DNS checks](docs/01-environment-setup.md)
- [Active Directory accounts and computer placement](docs/02-active-directory.md)
- [Group Policy checks and results](docs/03-group-policy.md)

## Planned lab

[Install an approved application for a standard user](docs/labs/software-installation.md). This exercise is ready to run. The installation and user acceptance check are pending.

## Related projects

[Help desk scenarios and CV](https://github.com/Tygun02/help-desk-portfolio) · [Active Directory homelab and PowerShell example](https://github.com/Tygun02/ActiveDirectory-Lab-Homelab)
