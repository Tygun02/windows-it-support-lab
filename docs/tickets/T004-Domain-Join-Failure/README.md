# T004 – Windows 11 cannot join the lab.local domain

The workstation reported that it could not contact the domain. I checked which DNS server the client was using and whether it could resolve and reach the domain controller before retrying the join.

1. In the client’s IPv4 settings, I set the preferred DNS server to the lab DNS address, `192.168.244.135`. [Client settings, page 7](https://github.com/Tygun02/help-desk-portfolio/blob/main/portfolio/Help-Desk-Scenario-Portfolio.pdf)
2. I checked the domain controller’s record with `nslookup dc01.lab.local` on the server. An initial timeout was followed by the expected address. I then ran `ping dc01.lab.local` on the Windows 11 client and received four replies. [Server lookup and client connectivity, page 9](https://github.com/Tygun02/help-desk-portfolio/blob/main/portfolio/Help-Desk-Scenario-Portfolio.pdf)
3. I retried the domain join. Windows displayed **Welcome to the lab.local domain**. A later `whoami` on the workstation returned `lab\it.admin`. [Join confirmation and sign-in, page 10](https://github.com/Tygun02/help-desk-portfolio/blob/main/portfolio/Help-Desk-Scenario-Portfolio.pdf)
4. I checked Active Directory Users and Computers for the `TESTWIN11` computer record. [Computer record](../T003-Group-Policy-Not-Applying/01-default-computers.png)

![Windows confirms “Welcome to the lab.local domain”](domain-join-confirmation.png)

**Outcome.** The workstation joined the domain and a domain user signed in. DNS was the focus of the repair. The available client screenshot shows the final DNS setting.
