# Provision User Accounts

A CompTIA Security+ course lab (4.3.17 Applied Live Lab: Provision User Accounts) completed in a provided virtual environment. I created an organizational unit in Active Directory for contractors, added security groups and Group Policy Objects for it, joined a workstation to the domain directly into that OU, and created a user account in it.

## Summary

The lab network is a fictional company called Structureality. It has a Windows domain controller (which also runs DHCP and DNS), a VyOS router for the local network, and an OPNsense border router. The scenario was that third-party contractors would work on a project, so their accounts and computers needed to be kept in their own container where policy and permissions could be applied to them without touching the rest of the domain.

I started with a demo of how the domain is organized. In Active Directory Users and Computers, Builtin, Computers, and Users are plain containers that hold default objects and cannot have Group Policy linked to them. Admins and Nonadmins are organizational units for user accounts and security groups, and Clients and Servers are organizational units for computer accounts. Those OUs can take Group Policy Objects and delegated permissions. In Group Policy Management, the Clients OU showed the domain-wide policies and one policy linked only to that OU.

Task 1 was to create the account containers. I created a Contractors OU, then created two Global security groups inside it, `sec-glo-contractors-admin` and `sec-glo-contractors-nonadmin`. In Group Policy Management I created a GPO named `cc-contractors-policy` (computer settings) and one named `uu-contractors-policy` (user settings), and linked both to the Contractors OU.

Task 2 was to create a domain computer account. On the CONTRACTOR workstation I opened an elevated PowerShell window and joined the domain with the Contractors OU as the destination, so the computer account was created in the right place from the start:

```
Add-Computer -DomainName ad.structureality.com -OUPath "OU=Contractors,DC=ad,DC=structureality,DC=com" -Credential structureality\Jaime -Restart
```

My first attempt failed because I typed `-RestartA` instead of `-Restart`. PowerShell said the parameter could not be found, so I fixed the typo and ran it again. After the restart I checked Active Directory Users and Computers on ADMIN and found the CONTRACTOR computer account in the Contractors OU.

Task 3 was to create a domain user account. In the Contractors OU I created a user with the first name ContractorA, the last name Admin, and the logon name ContractorA. I set the password the lab provided and left User must change password at next logon checked. I then added the account to `sec-glo-contractors-admin`. Domain Users membership is automatic. I checked the Member Of tab and the Account tab to confirm the group membership and the password setting.

## My Role

I completed this hands-on in CompTIA's lab on December 8, 2026. I did every task myself on the ADMIN and CONTRACTOR virtual machines, working as the lab's domain administrator. Task 1 passed on my first Evaluate attempt with no hints. Tasks 2 and 3 are completed and verified in the console as shown below. ADMIN, CONTRACTOR, the domain controller, and the Structureality names in this write-up are part of the course lab, not a real workplace or my own network. The write-up is my own.

## Evidence

### Demo: the existing domain layout

In Active Directory Users and Computers on ADMIN, the domain ad.structureality.com showed the Builtin, Computers, and Users containers next to the Admins, Clients, Nonadmins, and Servers OUs.

![Active Directory Users and Computers showing the containers and OUs in ad.structureality.com](screenshots/01-aduc-containers.png)

### Demo: policy linked to the Clients OU

In Group Policy Management, the Clients OU had one linked GPO, `cc-clients-adminpolicy`. The domain-level policies `cc-domain-default` and `uu-domain-default` sit above it.

![Group Policy Management with the Clients OU selected, showing cc-clients-adminpolicy linked](screenshots/02-gpm-clients-ou-policy.png)

### Task 1: GPOs linked to the Contractors OU

After creating the Contractors OU and the two GPOs, the Contractors OU showed `cc-contractors-policy` (link order 1) and `uu-contractors-policy` (link order 2), both with the link enabled.

![Group Policy Management with the Contractors OU selected, showing cc-contractors-policy and uu-contractors-policy linked](screenshots/03-contractors-ou-gpos-linked.png)

### Task 1: the two security groups in the Contractors OU

In Active Directory Users and Computers, the Contractors OU held two security groups. The names are cut off in this view, and they are `sec-glo-contractors-admin` and `sec-glo-contractors-nonadmin`.

![Active Directory Users and Computers with the Contractors OU selected, showing two security groups](screenshots/05-contractors-ou-groups.png)

### Task 1: Evaluate result

The lab confirmed that the OU, the global security groups, and the linked GPOs were all correct. It also awarded the bonus marks for no hints and for passing on the first attempt. I cropped this screenshot to the result box only.

![Lab evaluation result showing success for the OU, groups, and GPOs, with bonus marks for no hints and first attempt](screenshots/04-task1-evaluate-result.png)

### Task 2: join CONTRACTOR to the domain into the Contractors OU

On CONTRACTOR I ran `Add-Computer` in an elevated PowerShell window and PowerShell asked for credentials for `structureality\Jaime`. The window behind the prompt still shows my earlier failed attempts, one with the OU path typed wrong and one with the `-RestartA` typo. The command at the bottom is the corrected one.

![PowerShell on CONTRACTOR with the Add-Computer command and the Windows PowerShell credential request for structureality\Jaime](screenshots/06-add-computer-credential-prompt.png)

### Task 2: CONTRACTOR in the Contractors OU

After the restart, Active Directory Users and Computers on ADMIN showed the CONTRACTOR computer account in the Contractors OU, next to the two groups.

![Active Directory Users and Computers with the Contractors OU selected, showing the CONTRACTOR computer account and two security groups](screenshots/07-contractors-ou-contractor-computer.png)

### Task 3: create the ContractorA user

I right-clicked the Contractors OU and chose New, then User. The dialog shows it will be created in ad.structureality.com/Contractors with the first name ContractorA, the last name Admin, and the logon name ContractorA.

![New Object - User dialog with first name ContractorA, last name Admin, and logon name ContractorA in ad.structureality.com/Contractors](screenshots/08-new-user-contractora.png)

### Task 3: new user summary

The summary page listed the full name ContractorA Admin, the logon name ContractorA@ad.structureality.com, and the line "The user must change the password at next logon."

![New Object - User summary showing ContractorA Admin and that the user must change the password at next logon](screenshots/09-new-user-summary.png)

### Task 3: group membership

On the Member Of tab, ContractorA Admin belongs to Domain Users and `sec-glo-contractors-admin`. The primary group is Domain Users.

![ContractorA Admin Properties, Member Of tab, listing Domain Users and sec-glo-contractors-admin](screenshots/10-contractora-member-of.png)

### Task 3: password change at next logon

On the Account tab, User must change password at next logon is checked, so the contractor has to choose their own password the first time they sign in.

![ContractorA Admin Properties, Account tab, with User must change password at next logon checked](screenshots/11-contractora-account-tab.png)

## Skills Demonstrated

- Using Active Directory Users and Computers and Group Policy Management on a domain controller
- Creating an organizational unit and Global security groups
- Creating and linking Group Policy Objects to an OU
- Joining a Windows computer to a domain into a specific OU with the PowerShell Add-Computer cmdlet
- Creating a domain user account with a forced password change at first logon
- Assigning a user to a security group and verifying membership and account options

## Key Concepts

- Organizational units are containers that hold users, groups, and computers. Unlike the default containers, an OU can have Group Policy linked to it and can have administration delegated to it.
- Naming an OU when a computer joins the domain puts the computer account where the right policies apply from the first startup, instead of leaving it in the default Computers container.
- Separate admin and nonadmin groups for a set of users support least privilege, because people get only the permissions their role needs.
- Requiring a password change at next logon means the person who knows the starting password is not the person who keeps using it.

## Tools Used

- Active Directory Users and Computers
- Group Policy Management
- Server Manager
- Windows PowerShell (Add-Computer)
- ADMIN and CONTRACTOR lab virtual machines

## Disclaimer

This is a CompTIA Security+ course lab in a provided virtual environment. ADMIN, CONTRACTOR, the domain controller, Structureality LLC, and the Structureality host, group, and user names are part of the training lab. The screenshots and write-up document my own work in that lab; they do not represent a real production network or employer.
