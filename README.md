
# Active Directory Home Lab

## Enterprise Windows Server 2022 & Windows 11 Environment

A hands-on IT infrastructure project built with Oracle VirtualBox to practice Windows Server administration, Active Directory Domain Services (AD DS), DNS configuration, network troubleshooting, and user management.

## Project Overview

The goal of this project was to build a small enterprise-style Windows environment from the ground up. I configured a Windows Server 2022 virtual machine as a domain controller and prepared a Windows 11 client machine for integration into the domain.

This lab helped me develop practical experience with technologies and troubleshooting processes used in IT support and junior system administration roles.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Server Operating System | Windows Server 2022 Standard Evaluation |
| Client Operating System | Windows 11 Enterprise Evaluation |
| Domain Controller | DC01 |
| Client Computer | PC01 |
| Active Directory Domain | corp.example.test |
| NetBIOS Domain | CORP |
| Virtual Network | CorpLab (Internal Network) |

## Network Configuration

| Device | Hostname | IPv4 Address | DNS Server |
|---|---|---|---|
| Domain Controller | DC01 | 192.168.50.10 | 192.168.50.10 |
| Windows Client | PC01 | 192.168.50.20 | 192.168.50.10 |

- Subnet Mask: 255.255.255.0
- Network Type: VirtualBox Internal Network

## Active Directory Configuration

Created the domain:

`corp.example.test`

Created the following organizational units:

- IT
- Human Resources
- Finance
- Sales
- Workstations

Created sample employee accounts:

- jcarter
- swilson
- mbrown
- edavis
- djohnson

## Tasks Completed

- Installed Windows Server 2022.
- Configured an isolated VirtualBox internal network.
- Configured a static IPv4 address on DC01.
- Renamed the server to DC01.
- Installed Active Directory Domain Services.
- Promoted DC01 to a domain controller.
- Created the corp.example.test domain.
- Created organizational units and sample user accounts.
- Installed Windows 11 Enterprise on PC01.
- Configured PC01 with a static IPv4 address and DNS.
- Tested connectivity between PC01 and DC01.
- Verified DNS resolution and Active Directory service records.

## Troubleshooting Experience

### Duplicate IP Address

Problem: PC01 initially had the same IP address as the domain controller.

Resolution: Assigned PC01 a unique IP address: 192.168.50.20.

Result: Successfully pinged DC01 with 0% packet loss.

### DNS Troubleshooting

Investigated DNS resolution and domain controller discovery.

Verified forward DNS resolution and queried the Active Directory LDAP service record.

## Skills Demonstrated

- Windows Server 2022 administration
- Active Directory Domain Services
- User and organizational unit management
- DNS configuration and troubleshooting
- IPv4 addressing and subnet masks
- Virtual machine deployment
- Windows 11 administration
- Network connectivity testing
- Technical troubleshooting and documentation

## Project Status

Completed: Initial server deployment, domain controller configuration, Active Directory setup, user and OU creation, and basic network/DNS validation.

In Progress: Final verification of Windows 11 domain joining and domain-user authentication, followed by additional enterprise administration exercises.


## Screenshots

The following screenshots document the setup, configuration, and troubleshooting of my Active Directory home lab.

### 1. Virtualization and Server Setup

| Screenshot | Description |
|---|---|
| ![VirtualBox](./screenshots/01-virtualbox-installation.png) | VirtualBox installation |
| ![DC01](./screenshots/02-dc01-configuration1.png) | Domain controller VM configuration |
| ![DC01](./screenshots/02-dc01-configuration2.png) | Domain controller VM configuration |
| ![DC01](./screenshots/02-dc01-configuration3.png) | Domain controller VM configuration |
| ![Server](./screenshots/03-windows-server-installation.png) | Windows Server 2022 installation |

### 2. Network Configuration

| Screenshot | Description |
|---|---|
| ![Network](./screenshots/04-internal-network.png) | Internal network configuration |
| ![Static IP](./screenshots/05-static-ip-configuration.png) | Static IP configuration |
| ![IP verification](./screenshots/06-ipconfig-verification.png) | IP configuration verification |
| ![Server name](./screenshots/07-server-name.png) | Server hostname configuration |

### 3. Active Directory Configuration

| Screenshot | Description |
|---|---|
| ![AD DS](./screenshots/08-active-directory-installation.png) | Active Directory Domain Services installation |
| ![Domain controller](./screenshots/09-domain-controller-configuration.png) | Domain controller promotion |
| ![Domain](./screenshots/10-domain-verification.png) | Domain verification |
| ![OUs](./screenshots/11-organizational-units.png) | Organizational unit creation |

### 4. User Account Management

| Screenshot | Description |
|---|---|
| ![Users](./screenshots/12-employee-accounts1.png) | Employee account management |
| ![Users](./screenshots/12-employee-accounts2.png) | Employee account management |
| ![Users](./screenshots/12-employee-accounts3.png) | Employee account management |
| ![Users](./screenshots/12-employee-accounts4.png) | Employee account management |

### 5. Windows 11 Workstation Configuration

| Screenshot | Description |
|---|---|
| ![Workstation](./screenshots/13-workstation-installation.png) | Windows 11 workstation installation |
| ![Connectivity](./screenshots/14-workstation-connectivity.png) | Workstation network connectivity |
| ![Domain join](./screenshots/15-domain-join.png) | Domain join configuration |
| ![Workstation OU](./screenshots/15b-workstation-ou.png) | Workstation organizational unit |
| ![Employee login](./screenshots/16-employee-login.png) | Employee domain login |

### 6. Troubleshooting

| Screenshot | Description |
|---|---|
| ![Black screen](./screenshots/troubleshooting-01-pc01-black-screen.png) | Workstation startup troubleshooting |
| ![Resolution](./screenshots/troubleshooting-01-pc01-black-screen-success.png) | Successful workstation startup troubleshooting |




## Future Improvements

- Verify successful Windows 11 domain joining and domain-user authentication.
- Configure Group Policy Objects (GPOs).
- Practice password resets and account lockout troubleshooting.
- Create and manage security groups.
- Configure shared folders and NTFS permissions.
- Document simulated IT help-desk tickets.
- Practice Windows Event Viewer investigations.

---

**Project Type:** Personal IT Home Lab

**Focus:** IT Support | Systems Administration | Active Directory | Networking
