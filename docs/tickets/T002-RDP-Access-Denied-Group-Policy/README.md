# T002 – Remote Desktop sign-in denied by Group Policy

## Reported issue

In this Windows support lab, a Remote Desktop connection reached the sign-in screen on `TestWin11.lab.local`. Windows then refused the remote sign-in for the `LAB\rdp.test` test account. The workstation ran Windows 11 Pro in a Windows Server 2022 Active Directory domain.

## Investigation

| Check | Finding | Evidence |
| --- | --- | --- |
| Remote Desktop client | The workstation displayed a message about the right to sign in through Remote Desktop Services. | [Sign-in message](W4-S4-06-RDP-Access-Denied.png) |
| Workstation Security log | Event 4625 recorded a failed sign-in for `LAB\rdp.test`. Status `0xC000015B` indicated that Windows had refused the requested logon type. | [Event Viewer details](W4-S4-07-EventViewer-LogonDenied.png) |
| Account membership | Active Directory listed `LAB\rdp.test` as a member of `RDP_Users`. | [Test account group membership](2026-02-20-RDP-group-membership.png) |
| Group Policy scope | `GPO_Local_Admins_IT` had an enabled link to `lab.local/Corp/Computers` and used `Domain Computers` for security filtering. | [GPO scope](W4-S4-03-GPO-Link-And-Filtering.png) |
| User rights assignment | The GPO explicitly assigned **Deny log on through Remote Desktop Services** to `LAB\RDP_Users`. | [Configured deny right](W4-S4-04-Deny-RDP-Configured.png) |

## Diagnosis

The test account belonged to the group explicitly denied remote sign-in. For a member of that group, Windows gives the deny right precedence even if another group grants the corresponding allow right. This explains why the workstation responded over RDP and then refused the sign-in. [Microsoft Learn on Remote Desktop logon rights](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/deny-log-on-through-remote-desktop-services#group-policy)

## Policy change and validation

On 20 February 2026, the policy editor showed the deny list cleared with **Apply** still available. A later capture from `TestWin11` showed successful computer and user policy updates. The `gpresult /r` report at 15:53 was for `LAB\it.admin` on `TESTWIN11` and listed `GPO_Local_Admins_IT` under applied computer policies. [Deny-list edit](2026-02-20-RDP-deny-list-edit.png) · [Client policy refresh](2026-02-20-TestWin11-policy-refresh.png)

A working RDP desktop for the **RDP Test** account on `TestWin11.lab.local` was captured on 12 January 2026. It establishes a baseline before the February exercise. [Working RDP session on 12 January](2026-01-12-RDP-baseline.png)

**Retest status.** The February denial and subsequent policy refresh are documented. Restoration still needs a successful sign-in by `LAB\rdp.test` on `TestWin11` after the change.

For the retest, connect with that account and record the date, the remote desktop, and the results of `whoami` and `hostname` inside the session.
