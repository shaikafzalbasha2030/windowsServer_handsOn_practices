Continuing my Active Directory home lab in VMware Workstation-I just migrated the Windows 10 client machines (DESKTOP-P7J3SN7) from a standalone WORKGROUP into the afzal.com domain controller (10.0.0.1).

Here is the exact workflow I completed to join the clients to the domain:

* DNS & Connectivity Check: Pointed the client's preferred DNS server to the Domain Controller (10.0.0.1) so it could resolve afzal.com SRV records cleanly.

* System Properties (sysdm.cpl): Opened System Properties via Run, switched membership from WORKGROUP to the afzal.com domain under Computer Name/Domain Changes. * Domain Authentication: Authenticated using domain administrator credentials (administrator@afzal.com) to

authorize creating the computer object in Active Directory.

* Domain Join & Reboot: Confirmed the "Welcome to the afzal.com domain" prompt and restarted the workstation to apply domain membership and Group Policy. Moving endpoints from local workgroup accounts to centralized AD management makes authentication,

permissions, and policy enforcement consistent across the entire lab.

Next up: organizing the computer and user objects into Organizational Units (OUs) and testing Group Policy Objects (GPOs) on the domain-joined PCs.

#ActiveDirectory #WindowsServer #SystemAdministration #ITInfrastructure #Windows10 #HomeLab #VMware #TechCareer
