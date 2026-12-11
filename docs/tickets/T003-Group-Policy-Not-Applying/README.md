# T003 – Checking Group Policy scope on TestWin11

An expected setting was missing on the Windows 11 lab workstation. I checked the computer’s organisational unit (OU), then checked the policies that applied to the signed-in IT user.

| Check | Result |
| --- | --- |
| Computer placement before the move | Active Directory showed `TESTWIN11` in the default Computers container. [Original placement](01-default-computers.png) |
| Computer placement after the move | The computer record appeared in the Computers OU under Corp. [Updated placement](02-corp-computers.png) |
| Policy refresh | I ran `gpupdate /force` on the workstation. The client reported successful computer and user updates. [Refresh and OU evidence, pages 11–12](https://github.com/Tygun02/help-desk-portfolio/blob/main/portfolio/Help-Desk-Scenario-Portfolio.pdf) |
| Effective user policy | I ran `gpresult /r` and read the **User Settings** for `LAB\it.admin`. The applied list included **IT - Restrict Control Panel** and **IT - Drive Mapping**. [User policy report](03-applied-user-policies.png) |

**What the checks establish.** Moving the workstation corrected its location for computer policy. The user report and Resultant Set of Policy separately confirm the IT user’s policy settings. The evidence leaves the original contribution of security filtering unresolved. [Control Panel policy, page 5](https://github.com/Tygun02/help-desk-portfolio/blob/main/portfolio/Help-Desk-Scenario-Portfolio.pdf)
