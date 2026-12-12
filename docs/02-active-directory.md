# Active Directory checks

I used Active Directory Users and Computers to check which groups a user belonged to and where Windows had placed a workstation in the domain.

| Support question | What I checked |
| --- | --- |
| Does the affected user belong to the group named in the RDP policy? | The [account’s Member Of tab](tickets/T002-RDP-Access-Denied-Group-Policy/2026-02-20-RDP-group-membership.png) lists `RDP_Users`. The [Remote Desktop ticket](tickets/T002-RDP-Access-Denied-Group-Policy/README.md) shows how the deny policy affected that group. |
| Where is the workstation’s computer record? | I found `TESTWIN11` in the [default Computers container](tickets/T003-Group-Policy-Not-Applying/01-default-computers.png), then checked its [placement in the Corp/Computers OU](tickets/T003-Group-Policy-Not-Applying/02-corp-computers.png). |
| Did the workstation join successfully? | The [domain-join ticket](tickets/T004-Domain-Join-Failure/README.md) records the Windows confirmation and the subsequent domain sign-in. |

[Read-only PowerShell group-membership example](https://github.com/Tygun02/ActiveDirectory-Lab-Homelab/blob/main/scripts/Get-LabUserGroup.ps1)
