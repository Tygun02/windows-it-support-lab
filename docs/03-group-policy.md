# Group Policy checks on TestWin11

I checked policy scope separately for the workstation and the signed-in user.

- **Computer policy.** I checked the [GPO link and security filtering](tickets/T002-RDP-Access-Denied-Group-Policy/W4-S4-03-GPO-Link-And-Filtering.png), then compared the [Remote Desktop deny assignment](tickets/T002-RDP-Access-Denied-Group-Policy/W4-S4-04-Deny-RDP-Configured.png) with the affected account’s group membership. After the edit, the [client policy report](tickets/T002-RDP-Access-Denied-Group-Policy/2026-02-20-TestWin11-policy-refresh.png) listed the GPO under applied computer policies.
- **User policy.** After a policy refresh, I checked the **User Settings** section of `gpresult /r`. The [applied policy list](tickets/T003-Group-Policy-Not-Applying/03-applied-user-policies.png) shows both the Control Panel restriction and drive mapping for the IT user.

[Remote Desktop diagnosis and retest status](tickets/T002-RDP-Access-Denied-Group-Policy/README.md) · [Workstation placement and user policy checks](tickets/T003-Group-Policy-Not-Applying/README.md)
