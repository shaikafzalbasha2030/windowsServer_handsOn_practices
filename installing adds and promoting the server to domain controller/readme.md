Building My Active Directory Home Lab | Windows Server 2022

Today, I successfully installed and promoted a Windows Server 2022 machine to a Domain Controller in VMware Workstation.

This hands-on project helped me understand how to configure a Windows Server, install Active Directory Domain Services (AD DS), and create a new domain from scratch.

Here is the step-by-step process I followed:

Step 1: Set up the virtual machines

Created a Windows Server 2022 VM named "server1" in VMware Workstation, alongside three client VMs: "pc1", "pc2", and "pc-3".

Step 2: Configure the server

Set a static IP address: "10.0.0.1".

- Configured the Ethernet0 network adapter.

- Verified the server was initially in WORKGROUP mode.

Step 3: Install the AD DS role

- Opened Server Manager and selected Add Roles and Features.

- Selected role-based installation and chose "server1". - Installed Active Directory Domain Services, Group Policy Management, and the AD DS/AD LDS management tools.

Step 4: Promote the server to a Domain ControllerStep 4: Promote the server to a Domain Controller

- Launched the AD DS Configuration Wizard.

- Created a new forest: "afzal.com".

Configured the NetBIOS domain name: "AFZAL".

- Enabled DNS Server and Global Catalog.

- Configured the Directory Services Restore Mode (DSRM) password and default database and SYSVOL paths.

- Completed prerequisite checks and restarted the server.

Step 5: Verify the domain

After the restart, I confirmed that the server was operating under the "afzal.com" domain and verified that AD DS and DNS were running in Server Manager.

Next steps in my lab:

- Create Organizational Units (OUs), domain users, and security groups.

- Join client machines to the domain.

-

Configure and test Group Policy Objects (GPOs).

- Document the complete implementation on GitHub.

This project is helping me build practical skills in Windows Server administration, Active Directory, DNS, and centralized IT infrastructure management.

#ActiveDirectory #WindowsServer2022 #ADDS #SystemAdministration #VMwareWorkstation #DNS #ITInfrastructure #HomeLab
