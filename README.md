# Active Directory Home Lab

**Hands-on IT infrastructure, Windows Server administration, and help desk troubleshooting**

A virtualized enterprise-style IT environment built to develop practical skills in Active Directory, Windows Server 2022, Windows 11, DNS, networking, user management, and technical troubleshooting.

---

## Project Overview

This project simulates a small business IT environment using Oracle VirtualBox. It includes a Windows Server domain controller and a Windows 11 workstation connected through an isolated virtual network.

The goal is to gain hands-on experience with common IT support and system administration responsibilities.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Domain Controller | DC01 |
| Server OS | Windows Server 2022 Standard Evaluation |
| Workstation | PC01 |
| Workstation OS | Windows 11 Enterprise Evaluation |
| Domain | corp.example.test |
| NetBIOS Name | CORP |
| Virtual Network | CorpLab |
| Network Type | Internal Network |

## Network Configuration

| Device | IP Address | DNS Server |
|---|---|---|
| DC01 | 192.168.50.10 | 192.168.50.10 |
| PC01 | 192.168.50.20 | 192.168.50.10 |

Both virtual machines operate on an isolated internal network.

## Active Directory Configuration

The domain controller was configured with Active Directory Domain Services and promoted to a domain controller for `corp.example.test`.

### Organizational Units

- IT
- Human Resources
- Finance
- Sales
- Workstations

### Sample Domain User Accounts

- jcarter
- swilson
- mbrown
- edavis
- djohnson

## Completed Lab Tasks

- Installed and configured Oracle VirtualBox.
- Created an isolated internal virtual network.
- Installed Windows Server 2022.
- Configured DC01 with a static IP address.
- Installed Active Directory Domain Services.
- Promoted DC01 to a domain controller.
- Created organizational units and sample employee accounts.
- Installed Windows 11 on PC01.
- Configured PC01 with a static IP address and domain DNS.
- Verified network connectivity between PC01 and DC01.
- Verified DNS resolution for the Active Directory domain.
- Verified domain controller discovery.
- Verified the workstation's domain secure channel.
- Successfully authenticated to PC01 using a domain user account.

## Help Desk Troubleshooting

This section documents simulated IT support scenarios investigated in the lab.

| Ticket | Issue | Status |
|---|---|---|
| HD-001 | Domain user unable to sign in | Closed — authentication verified |
| HD-002 | Account locked out | Planned |

[View Help Desk Ticket Documentation](./help-desk-tickets/README.md)

[View HD-001: User Unable to Sign In](./help-desk-tickets/HD-001-user-unable-to-sign-in.md)

## Technical Skills Demonstrated

- Active Directory administration
- Windows Server configuration
- User and organizational unit management
- DNS troubleshooting
- TCP/IP networking fundamentals
- Static IP configuration
- Domain joining and authentication
- Secure channel verification
- Command-line troubleshooting
- Technical documentation

## Screenshots

The screenshots folder contains visual documentation of the lab setup, server configuration, Active Directory deployment, workstation connectivity, domain configuration, and troubleshooting.

[View All Project Screenshots](./screenshots/)


## Featured Lab Screenshots

### 1. Domain Controller Configuration
![Domain Controller Configuration](./screenshots/09-domain-controller-configuration.png)

### 2. Active Directory Domain Verification
![Domain Verification](./screenshots/10-domain-verification.png)

### 3. Active Directory Organizational Units
![Organizational Units](./screenshots/11-organizational-units.png)

### 4. Successful Domain User Login
![Successful Domain Login](./screenshots/16-employee-login.png)

## Future Improvements

- Complete additional help desk ticket simulations.
- Practice account lockout and password reset procedures.
- Configure Group Policy Objects (GPOs).
- Create and test security groups and permissions.
- Practice workstation troubleshooting.
- Expand the lab with additional users and workstations.

## Project Status

**Active — Continuously developing and documenting hands-on IT skills.**
