
# Backrooms.local Small Office Project | Active Directory Home Lab

**Project 02 | Home Lab Portfolio**

**Completed:** August 2026

**Focus Areas:** Windows Server Administration · Active Directory · Networking · IT Support · Identity and Access Management · Infrastructure Integration

---

## Project Overview

The Backrooms.local Small Office Project was a self-directed home lab designed to simulate the IT infrastructure and day-to-day technical operations of a small business.

My objective was to build an environment that went beyond basic Active Directory configuration by incorporating centralized identity management, network services, workstation administration, internal communications, help desk operations, and department-based file access.

The simulated organization consisted of two departments: Main Office and IT Department. Each department had its own users, workstation environment, and access requirements.

Throughout the project, I used simulated service requests and support tickets to introduce realistic business requirements, document technical changes, troubleshoot infrastructure issues, and validate completed solutions.

The physical TrueNAS server established in my previous home lab project was incorporated into this environment as a domain-integrated company file server.

---

## Table of Contents

- [Project Objectives](#project-objectives)
- [Infrastructure Architecture](#infrastructure-architecture)
- [Hardware and Virtual Infrastructure](#hardware-and-virtual-infrastructure)
- [Technologies Used](#technologies-used)
- [Phase 1: Virtual Infrastructure Deployment](#phase-1-virtual-infrastructure-deployment)
- [Phase 2: Active Directory and Network Services](#phase-2-active-directory-and-network-services)
- [Phase 3: Organizational Structure and User Administration](#phase-3-organizational-structure-and-user-administration)
- [Phase 4: Help Desk Integration](#phase-4-help-desk-integration)
- [Phase 5: Group Policy and Workstation Administration](#phase-5-group-policy-and-workstation-administration)
- [Phase 6: Internal Mail Server Deployment](#phase-6-internal-mail-server-deployment)
- [Phase 7: TrueNAS Active Directory Integration](#phase-7-truenas-active-directory-integration)
- [Phase 8: Departmental Security Policy Implementation](#phase-8-departmental-security-policy-implementation)
- [Phase 9: File Server Access Management](#phase-9-file-server-access-management)
- [Challenges and Troubleshooting](#challenges-and-troubleshooting)
- [Testing and Validation](#testing-and-validation)
- [Security Considerations](#security-considerations)
- [Skills Demonstrated](#skills-demonstrated)
- [Project Methodology](#project-methodology)
- [Project Conclusion](#project-conclusion)
- [Previous Infrastructure Project](#previous-infrastructure-project)

---

## Project Objectives

- Build a functional small-office IT environment using Microsoft Hyper-V.
- Deploy and configure a Windows Server domain controller.
- Establish centralized identity management through Active Directory Domain Services.
- Configure DNS and DHCP services.
- Organize users into departmental organizational units and security groups.
- Deploy and administer domain-joined Windows 11 workstations.
- Implement centralized workstation security policies through Group Policy.
- Configure Remote Desktop access within the lab.
- Simulate IT support operations using Spiceworks Cloud Help Desk.
- Deploy an internal email server for organizational communication.
- Integrate an existing physical TrueNAS file server with Active Directory.
- Implement department-based file access using security groups and access control lists.
- Apply least-privilege access principles.
- Troubleshoot infrastructure, connectivity, authentication, and authorization issues.
- Validate the completed environment through functional testing.

---

## Infrastructure Architecture

The environment combined virtualized Windows infrastructure with a physical TrueNAS file server and a cloud-based help desk platform.

Microsoft Hyper-V hosted the domain controller, departmental workstations, and internal mail server.

Active Directory provided centralized identity management, while DNS and DHCP supported communication and network configuration throughout the internal environment.

The existing TrueNAS server was integrated into the domain to provide centralized company storage using domain-based authentication and authorization.

<p align="center">
  <img src="Diagrams/01-infrastructure-architecture.png" alt="Logical infrastructure architecture of the Backrooms.local environment">
</p>

*Logical representation of the completed Backrooms.local infrastructure.*

---

## Hardware and Virtual Infrastructure

### Virtualization Host

**Lenovo Legion**

- Windows 11
- Microsoft Hyper-V
- 32 GB RAM
- Multiple virtual machines
- Internal and Default virtual switches

### Virtual Machine Inventory

| Virtual Machine | Operating Environment | Primary Function |
|---|---|---|
| Domain Controller | Windows Server 2022 | AD DS, DNS, DHCP and Group Policy |
| Main Office | Windows 11 | Departmental workstation |
| IT Department | Windows 11 | IT administration and support workstation |
| Mail Server | Windows | Internal email services |

### Physical File Server

**Dell OptiPlex 780**

- TrueNAS Community Edition
- ZFS storage
- Existing RAID-Z1 storage pool
- Active Directory integration
- SMB file sharing
- Domain-based access control

The TrueNAS server was reused from my previous infrastructure project and assigned a new organizational role within the Backrooms.local environment.

### Environment at a Glance

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Virtual Machines</strong>
      <h2>4</h2>
    </td>
    <td align="center" width="50%">
      <strong>Departments</strong>
      <h2>2</h2>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Domain Users</strong>
      <h2>8</h2>
    </td>
    <td align="center">
      <strong>Internal Mailboxes</strong>
      <h2>8</h2>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Physical File Servers</strong>
      <h2>1</h2>
    </td>
    <td align="center">
      <strong>Help Desk Platforms</strong>
      <h2>1</h2>
    </td>
  </tr>
</table>

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Hyper-V | Server and workstation virtualization |
| Windows Server 2022 | Centralized infrastructure administration |
| Windows 11 | Departmental client workstations |
| Active Directory Domain Services | Centralized identity management |
| Active Directory Users and Computers | User, group and OU administration |
| DNS | Internal hostname and domain resolution |
| DHCP | Dynamic IP address allocation |
| Group Policy | Centralized workstation and user configuration |
| Group Policy Management Console | Policy creation, linking and administration |
| Remote Desktop Protocol | Remote workstation administration |
| TCP/IP | Network communication |
| Static Routing | Communication between separate network subnets |
| Windows Defender Firewall | Host-based network access control |
| Spiceworks Cloud Help Desk | Simulated IT service requests and support documentation |
| hMailServer | Internal email hosting |
| Mozilla Thunderbird | Internal email client |
| TrueNAS Community Edition | Centralized company file storage |
| SMB | Network file sharing |
| Kerberos | Domain authentication |
| Winbind | Active Directory identity integration |
| Access Control Lists | Granular file and folder authorization |
| Security Groups | Role-based access management |
| ZFS | File server storage management |

---

## Phase 1: Virtual Infrastructure Deployment

### Establishing the Lab Environment

I began by creating the virtual infrastructure necessary to simulate a small business network.

Microsoft Hyper-V was used to deploy a dedicated Windows Server domain controller and separate Windows 11 client environments representing the Main Office and IT Department.

Rather than performing all administrative and user activities from a single virtual machine, I separated the environment into dedicated systems to better represent an organizational network.

A fourth virtual machine was subsequently introduced to provide internal email services.

### Virtual Network Configuration

The client virtual machines used a dual-network-adapter configuration:

- An internal virtual network adapter for domain communication.
- A Hyper-V Default Switch adapter for internet connectivity.

This configuration allowed the virtual machines to communicate with internal infrastructure while retaining access to external resources when needed.

<p align="center">
  <img src="Diagrams/02-virtual-network-configuration.png" alt="Hyper-V virtual network configuration">
</p>

### Project Screenshots

<p align="center">
  <img src="Screenshots/IMG_4975.png" width="950" alt="Initial virtual infrastructure deployment">
</p>
<p align="center">
  <em>Figure 1: Initial deployment of the virtual lab infrastructure.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4976.png" width="950" alt="Virtual machine configuration">
</p>
<p align="center">
  <em>Figure 2: Virtual machine configuration during the initial environment setup.</em>
</p>

---

## Phase 2: Active Directory and Network Services

### Windows Server Deployment

I deployed Windows Server 2022 as the foundation of the simulated organization.

Active Directory Domain Services was installed and configured, and the server was promoted to a domain controller for the newly created domain.

| Configuration | Value |
|---|---|
| Active Directory Domain | backrooms.local |
| NetBIOS Domain | BACKROOMS |
| Domain Controller Operating System | Windows Server 2022 |
| Internal Network | Dedicated internal subnet |
| Domain Controller Address | 192.168.10.X |
| Internal DNS Server | Domain Controller |
| DHCP Scope Capacity | 100 available IP addresses |

*Internal IP addresses are partially masked for privacy, with the exception of the previously disclosed reserved mail server address.*

### DNS Configuration

DNS was configured to support internal hostname resolution and Active Directory service discovery.

The domain controller served as the internal DNS server, allowing domain clients to locate the infrastructure required for authentication and domain operations.

### DHCP Configuration

DHCP was configured to dynamically allocate IP addresses to client systems within the internal network.

The DHCP scope provided a total of 100 available IP addresses.

This reduced the need to manually configure individual workstation addresses and provided centralized management of network addressing.

The domain controller retained a static IP address to ensure consistent availability of domain services.

### Domain Joining

The Main Office and IT Department Windows 11 virtual machines were joined to backrooms.local.

Domain membership enabled centralized authentication, Group Policy processing, and access to organizational resources.

<p align="center">
  <img src="Diagrams/03-domain-network-services.png" alt="Active Directory and centralized network services workflow">
</p>

### Project Screenshots

<p align="center">
  <img src="Screenshots/IMG_4977.png" width="950" alt="Windows Server domain services">
</p>
<p align="center">
  <em>Figure 3: Windows Server infrastructure and domain services configuration.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4978.png" width="950" alt="DNS and DHCP configuration">
</p>
<p align="center">
  <em>Figure 4: Configuration of centralized network services.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4979.png" width="950" alt="Domain client configuration">
</p>
<p align="center">
  <em>Figure 5: Windows client configuration within the Active Directory environment.</em>
</p>

---

## Phase 3: Organizational Structure and User Administration

### Simulated Organizational Structure

To create a realistic administrative environment, I established two organizational units within Active Directory:

- Main Office
- IT Department

Eight simulated employee accounts were created and distributed across the two departments, with four users assigned to each department.

This structure provided a foundation for departmental administration, security group membership, policy targeting, and resource access.

<p align="center">
  <img src="Diagrams/04-organizational-structure.png" alt="Active Directory organizational units and departmental users">
</p>

### User Account Administration

I configured individual domain user accounts to simulate employees with separate identities rather than relying on shared credentials.

The organizational structure allowed administrative changes to be targeted toward specific departments and groups.

### Security Group Administration

Security groups were introduced to support centralized management of access permissions and policy application.

Instead of repeatedly assigning permissions to individual accounts, group membership could be used to determine which users were eligible to access particular resources.

### Project Screenshots

<p align="center">
  <img src="Screenshots/IMG_4980.png" width="950" alt="Active Directory organizational structure">
</p>
<p align="center">
  <em>Figure 6: Organizational structure and user administration within Active Directory.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4988.png" width="950" alt="Departmental user accounts">
</p>
<p align="center">
  <em>Figure 7: Departmental user accounts within the simulated organization.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4989.png" width="950" alt="Active Directory account administration">
</p>
<p align="center">
  <em>Figure 8: Centralized account administration using Active Directory.</em>
</p>

---

## Phase 4: Help Desk Integration

### Establishing a Simulated IT Support Environment

To make the project more representative of an operational business environment, I introduced Spiceworks Cloud Help Desk.

The help desk platform allowed me to simulate IT support requests, assign work to technical personnel, document troubleshooting steps, and record completed infrastructure changes.

The simulated IT team included personnel operating in administrative, managerial, and technical support roles.

### Help Desk Workflow

Rather than treating infrastructure changes as isolated technical exercises, I used service requests to establish business requirements and provide context for the work being performed.

Tickets were used to document:

- Initial service requests.
- Business and technical requirements.
- Assigned responsibilities.
- Configuration changes.
- Troubleshooting progress.
- Identified issues.
- Corrective actions.
- Functional validation.
- Resolution documentation.

<p align="center">
  <img src="Diagrams/05-help-desk-workflow.png" alt="Spiceworks help desk ticket workflow and resolution process">
</p>

### Operational Context

Spiceworks was subsequently used throughout the project to support infrastructure deployment, internal email implementation, and departmental security policy changes.

This provided practical exposure to the relationship between technical administration and structured IT service management.

### Project Screenshots

<p align="center">
  <img src="Screenshots/IMG_4990.png" width="950" alt="Spiceworks help desk environment">
</p>
<p align="center">
  <em>Figure 9: Spiceworks Cloud Help Desk within the simulated organization.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4991.png" width="950" alt="Help desk ticket administration">
</p>
<p align="center">
  <em>Figure 10: Service request administration and technical documentation.</em>
</p>

---

## Phase 5: Group Policy and Workstation Administration

### Centralized Workstation Management

With the domain infrastructure operational, I began implementing centralized workstation and user configurations through Group Policy.

Group Policy allowed administrative settings to be managed from the domain controller rather than individually configuring each workstation.

### Screen Lock Policy

A centralized screen lock policy was configured with a 600-second inactivity timeout.

The objective was to reduce the risk of unauthorized access to unattended workstations.

| Policy | Configuration |
|---|---|
| Screen Lock Policy | Enabled |
| Inactivity Timeout | 600 seconds |
| Equivalent Duration | 10 minutes |
| Security Objective | Protect unattended workstations |

### Remote Desktop Administration

Remote Desktop access rights were configured within the lab to support remote workstation administration.

This provided additional practice with user rights, remote connectivity, and centralized administration.

### Policy Application and Validation

Group Policy configuration was followed by client-side testing to evaluate whether the intended settings were being applied.

The project introduced the relationship between organizational units, Group Policy links, user permissions, and policy processing.

### Project Screenshots

<p align="center">
  <img src="Screenshots/IMG_4992.png" width="950" alt="Group Policy configuration">
</p>
<p align="center">
  <em>Figure 11: Centralized Group Policy configuration.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4993.png" width="950" alt="Workstation policy administration">
</p>
<p align="center">
  <em>Figure 12: Workstation security and administrative policy configuration.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4997.png" width="950" alt="Workstation policy validation">
</p>
<p align="center">
  <em>Figure 13: Client-side workstation administration and policy testing.</em>
</p>

---

## Phase 6: Internal Mail Server Deployment

### Business Requirement

The simulated organization needed a method of internal communication between the Main Office and IT Department.

A service request was created in Spiceworks to establish the requirement for an internal email system.

The objective was to provide employees with individual email accounts and allow communication within the backrooms.local environment.

### Dedicated Mail Server Deployment

I created a dedicated virtual machine named Mail Server, installed Windows, and joined the system to the Active Directory domain.

The mail server was deployed separately from the domain controller to provide a dedicated environment for internal messaging services.

A reserved IP address was assigned to the mail server to provide consistent network addressing for internal email services.

### Resolving Installation Dependencies

During installation, hMailServer repeatedly encountered .NET Framework download errors.

Instead of relying on the installer to retrieve the required components, I manually enabled the necessary Windows features:

- .NET Framework 3.5
- .NET Framework 4.8

With the required components available, the hMailServer installation completed successfully.

### Mail Domain Configuration

I configured backrooms.local as an internal mail domain within hMailServer.

Although the mail server was joined to Active Directory, the hMailServer mail domain and mailbox accounts were configured separately within the mail application.

Eight individual mailboxes were created using the following naming convention:

`firstname.lastname@backrooms.local`

Two designated IT personnel received domain-level administration privileges within hMailServer, while the remaining accounts received standard user access.

| Mail Server Configuration | Value |
|---|---|
| Virtual Machine | Mail Server |
| Mail Server Application | hMailServer |
| Mail Domain | backrooms.local |
| Reserved IP Address | MAIL_SERVER_RESERVED_IP |
| Internal Hostname | mailserver.backrooms.local |
| Individual Mailboxes | 8 |
| Email Client | Mozilla Thunderbird |

### Thunderbird Client Deployment

Mozilla Thunderbird was installed on both departmental Windows 11 workstations.

The application provided a graphical interface through which employees could access their internal mailboxes, send messages, and receive internal communications.

<p align="center">
  <img src="Diagrams/06-internal-email-workflow.png" alt="Internal email communication between departmental Thunderbird clients and hMailServer">
</p>

### Troubleshooting Client Connectivity

Thunderbird initially failed to automatically discover the internal mail server.

Manual configuration of incoming and outgoing server settings also encountered connectivity issues.

To determine whether the problem was application-specific or infrastructure-related, I began testing basic network connectivity and DNS resolution.

### Domain Controller Resource Issue

A connectivity test from the IT Department workstation returned a hostname resolution failure.

```powershell
ping backrooms.local
```

Further investigation revealed that the domain controller had shut down and could not restart because insufficient memory was available on the Hyper-V host.

I shut down another virtual machine to release resources and successfully restarted the domain controller.

Once the domain controller was operational, internal domain name resolution was restored.

### Isolating Network Connectivity

Despite restoring the domain controller, the IT Department workstation remained unable to communicate directly with the mail server.

I performed direct IP address connectivity tests to remove DNS resolution from the troubleshooting process.

| Connectivity Test | Initial Result |
|---|---|
| IT Department to Domain Controller | Successful |
| Mail Server to Domain Controller | Successful |
| IT Department to Mail Server | Timed out |

These results narrowed the investigation toward connectivity involving the mail server itself.

### Windows Defender Firewall Troubleshooting

The hMailServer application had been added to the Windows Defender Firewall allowed-applications list, but its exception was initially enabled only for the Public network profile.

The internal lab required the appropriate Domain and Private network profiles.

I corrected the application firewall configuration and enabled relevant inbound rules to support connectivity testing.

These included applicable File and Printer Sharing and ICMP Echo Request rules.

The ICMP rules supported ping-based diagnostics and were separate from the mail application traffic itself.

Following these changes, direct network connectivity to the mail server was restored.

### DNS Record Configuration

Further investigation revealed that the necessary mail server DNS records had not been created automatically.

Using DNS Manager, I manually configured the appropriate records within the backrooms.local forward lookup zone.

| Record Type | Purpose |
|---|---|
| Host (A) | Resolve the mail server hostname to its reserved IP address |
| Mail Exchanger (MX) | Identify the server responsible for internal mail delivery |

The internal mail server hostname was configured as:

`mailserver.backrooms.local`

### Troubleshooting Workflow

<p align="center">
  <img src="Diagrams/07-mail-server-troubleshooting.png" alt="Mail server troubleshooting and connectivity restoration workflow">
</p>

### Final Mail Delivery Validation

Following the troubleshooting and configuration process, I successfully verified the functionality of the internal email environment by sending and receiving email messages.

This confirmed that the deployed email system was capable of supporting internal communication rather than merely establishing basic network connectivity.

The completed environment included:

- A dedicated domain-joined mail server.
- A reserved mail server IP address.
- Eight individual internal mailboxes.
- Thunderbird email clients.
- Internal DNS records.
- Configured firewall access.
- Successful email transmission.
- Successful email reception.

The internal email system was operational by the completion of the project.

### Project Screenshots

<p align="center">
  <img src="Screenshots/IMG_4998.png" width="950" alt="Internal mail server deployment">
</p>
<p align="center">
  <em>Figure 14: Internal mail server deployment and associated Spiceworks documentation.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5027.png" width="950" alt="hMailServer account configuration">
</p>
<p align="center">
  <em>Figure 15: Internal mail domain and mailbox configuration.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5028.png" width="950" alt="Mail server ticket documentation">
</p>
<p align="center">
  <em>Figure 16: Mail server administration and documented implementation progress.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5029.png" width="950" alt="Thunderbird server configuration">
</p>
<p align="center">
  <em>Figure 17: Thunderbird client configuration and connection troubleshooting.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5030.png" width="950" alt="Internal email account administration">
</p>
<p align="center">
  <em>Figure 18: Internal email accounts configured for the simulated organization.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5031.png" width="950" alt="Departmental email client">
</p>
<p align="center">
  <em>Figure 19: Departmental Thunderbird email client configuration.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5044.png" width="950" alt="Mail server network troubleshooting">
</p>
<p align="center">
  <em>Figure 20: Mail server connectivity and network configuration troubleshooting.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5045.png" width="950" alt="Internal mail service configuration">
</p>
<p align="center">
  <em>Figure 21: Internal mail service configuration and implementation progress.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5046.png" width="950" alt="Internal email environment">
</p>
<p align="center">
  <em>Figure 22: Additional documentation of the internal email implementation.</em>
</p>

---

## Phase 7: TrueNAS Active Directory Integration

### Extending the Organizational Infrastructure

With the core Windows infrastructure established, I integrated the physical TrueNAS server from my previous home lab project into backrooms.local.

The objective was to transition the server into a centralized company file server capable of recognizing Active Directory identities and enforcing domain-based access permissions.

The existing storage infrastructure provided the physical foundation, while this project focused on enterprise-style authentication, authorization, and resource management.

### Network Connectivity Challenge

The TrueNAS server and the virtualized Active Directory environment operated on separate network subnets.

This introduced a connectivity challenge because the NAS needed to communicate with the domain controller and resolve internal Active Directory services before it could successfully join the domain.

### Troubleshooting Cross-Subnet Communication

I investigated the network configuration, routing, and DNS settings associated with the TrueNAS server.

The troubleshooting process included:

- Reviewing IP addressing and subnet configuration.
- Testing connectivity between the NAS and domain controller.
- Investigating routing between the physical and virtual networks.
- Configuring the necessary static routing.
- Configuring the NAS to use the appropriate internal DNS services.
- Reviewing domain authentication and integration requirements.

The routing and DNS configuration changes resolved the cross-subnet connectivity issue and allowed the TrueNAS server to join the Active Directory domain.

<p align="center">
  <img src="Diagrams/08-truenas-cross-subnet-connectivity.png" alt="TrueNAS cross-subnet routing and Active Directory connectivity">
</p>

### Domain Integration

Following successful domain integration, the TrueNAS server could work with Active Directory identities rather than relying exclusively on locally managed NAS accounts.

The integration involved the relationship between:

- Active Directory Domain Services.
- DNS resolution.
- Kerberos authentication.
- Winbind identity integration.
- SMB file sharing.
- Domain users and security groups.

This established the foundation for implementing centralized company storage and department-based access control.

### Authentication and Authorization Model

<p align="center">
  <img src="Diagrams/09-authentication-and-authorization.png" alt="TrueNAS domain authentication and group-based authorization model">
</p>

### Project Screenshots

<p align="center">
  <img src="Screenshots/IMG_5047.png" width="950" alt="TrueNAS domain integration">
</p>
<p align="center">
  <em>Figure 23: TrueNAS integration with the Active Directory environment.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5048.png" width="950" alt="Domain integrated storage configuration">
</p>
<p align="center">
  <em>Figure 24: Domain-integrated storage and network configuration.</em>
</p>

---

## Phase 8: Departmental Security Policy Implementation

### Business Requirement

A simulated service request was submitted through Spiceworks to restrict standard Main Office employees from accessing Control Panel and Windows Settings.

The objective was to reduce unnecessary system configuration changes by standard users while preserving administrative access for IT support and troubleshooting.

The restriction needed to apply specifically to the intended Main Office users without unnecessarily affecting domain administrator accounts.

### Service Request

| Ticket Attribute | Details |
|---|---|
| Ticket Number | 6 |
| Request | Implement Control Panel and Settings Restriction for Main Office Standard Users |
| Requested By | Ivan Beck |
| Assigned To | Anthony Dawkins |
| Organization | Backrooms IT |
| Priority | Low |
| Objective | Restrict standard user access while preserving administrative access |

### Security Group Creation

I created a dedicated Active Directory security group named:

`Main Office End Users`

The group was configured as a Global Security group and populated with the appropriate Main Office user accounts.

This provided a centralized mechanism for determining which users should receive the restriction.

### Group Policy Configuration

A Group Policy Object named `Main Office- Control Panel Restriction` was created and linked to the Main Office organizational unit.

The following policy setting was enabled:

**User Configuration → Policies → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings**

| Configuration | Value |
|---|---|
| Policy Name | Main Office Control Panel Restriction |
| Policy Type | User Configuration |
| Linked Organizational Unit | Main Office |
| Security Group | Main Office End Users |
| Policy Setting | Prohibit access to Control Panel and PC settings |
| Configuration State | Enabled |

### Initial Policy Application Failure

During initial testing, the newly configured Group Policy Object did not apply to the intended test user.

The policy did not appear in the Group Policy results as either an applied or filtered policy.

I reviewed several potential causes:

- GPO link status.
- Organizational unit placement.
- Policy configuration.
- Security group membership.
- Domain connectivity.
- DNS resolution.
- Group Policy security filtering.
- Delegation permissions.

The GPO link, policy configuration, group membership, and domain connectivity were functioning as expected.

### Identifying the Root Cause

Further investigation revealed that the issue was related to Group Policy delegation and security filtering.

When Authenticated Users was removed from security filtering, the necessary Read permission was also removed.

This prevented the client computer from properly retrieving and evaluating the user policy.

### Correcting Group Policy Delegation

I restored Read permission for Authenticated Users through GPO delegation while retaining Apply Group Policy permission for the intended Main Office security group.

This preserved the ability of domain clients to read the policy without expanding its application to unintended users.

| Security Principal | Read | Apply Group Policy |
|---|:---:|:---:|
| Authenticated Users | Yes | No |
| Main Office End Users | Yes | Yes |

<p align="center">
  <img src="Diagrams/10-group-policy-delegation.png" alt="Group Policy delegation and security filtering permission model">
</p>

### Policy Refresh and Functional Testing

After correcting the delegation permissions, I refreshed Group Policy using:

```powershell
gpupdate /force
```

I subsequently performed a full logoff and logon with the test account.

The policy successfully applied to the standard Main Office user, and access to Control Panel and Windows Settings was blocked as intended.

The configuration was designed to preserve administrative access for accounts outside the targeted security group.

### Final Policy Outcome

<table>
  <tr>
    <th>Standard Main Office Users</th>
    <th>Domain Administrators Outside Target Group</th>
  </tr>
  <tr>
    <td align="center">Control Panel Restricted</td>
    <td align="center">Administrative Access Retained</td>
  </tr>
  <tr>
    <td align="center">Windows Settings Restricted</td>
    <td align="center">Administrative Access Retained</td>
  </tr>
  <tr>
    <td align="center">Targeted by Security Filtering</td>
    <td align="center">Outside Targeted Security Filtering</td>
  </tr>
</table>

### Ticket Documentation

The original Spiceworks ticket was updated throughout the implementation process to document the initial request, configuration changes, troubleshooting findings, corrected delegation permissions, and successful policy validation.

### Project Screenshots

<p align="center">
  <img src="Screenshots/IMG_5049.png" width="950" alt="Control Panel restriction policy">
</p>
<p align="center">
  <em>Figure 25: Enabled Group Policy setting prohibiting access to Control Panel and PC settings.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5050.png" width="950" alt="Main Office GPO scope">
</p>
<p align="center">
  <em>Figure 26: Group Policy Object linked to the Main Office organizational unit.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5051.png" width="950" alt="Main Office security group creation">
</p>
<p align="center">
  <em>Figure 27: Creation of the Main Office End Users Global Security group.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5052.png" width="950" alt="Group Policy security filtering">
</p>
<p align="center">
  <em>Figure 28: Security filtering configured for the intended Main Office user group.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5053.png" width="950" alt="Group Policy refresh">
</p>
<p align="center">
  <em>Figure 29: Successful computer and user policy refresh using gpupdate /force.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5054.png" width="950" alt="Control Panel access denied">
</p>
<p align="center">
  <em>Figure 30: Windows restriction message confirming successful application of the policy.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5079.png" width="950" alt="Spiceworks security policy request">
</p>
<p align="center">
  <em>Figure 31: Original Spiceworks service request establishing the departmental security requirement.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5080.png" width="950" alt="Group Policy implementation documentation">
</p>
<p align="center">
  <em>Figure 32: Documentation of the security policy implementation and troubleshooting process.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5081.png" width="950" alt="Group Policy delegation troubleshooting">
</p>
<p align="center">
  <em>Figure 33: Documentation of the policy application failure and delegation-related corrective actions.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5082.png" width="950" alt="Group Policy final validation">
</p>
<p align="center">
  <em>Figure 34: Documented successful application and validation of the Main Office restriction policy.</em>
</p>

---

## Phase 9: File Server Access Management

### Company File Server Deployment

The final major phase of the project focused on implementing centralized company storage using the domain-integrated TrueNAS file server.

The objective was to create a shared storage environment that reflected the organizational structure and enforced appropriate departmental access restrictions.

Rather than assigning permissions individually to every employee, I used Active Directory security groups to manage access to company resources.

### Company-Shared Folder Structure

A centralized SMB share named `Company-Shared` was established on the TrueNAS server.

The company folder structure included shared resources for all employees, departmental resources, and restricted business areas.

```text
Company-Shared/
│
├── Public/
│
├── Main Office/
│   ├── Finances/
│   ├── Operations/
│   ├── Human Resources/
│   └── Management/
│
└── IT-Department/
```

<p align="center">
  <img src="Diagrams/11-company-shared-folder-structure.png" alt="Company-Shared departmental folder hierarchy">
</p>

### Active Directory Security Groups

The primary security groups used to establish the organizational access model included:

| Security Group | Intended Purpose |
|---|---|
| Main Office End Users | Main Office user classification and policy targeting |
| SG-ITDept-RW | Read/write access to IT Department resources |
| SG-Public-RW | Read/write access to shared public resources |
| SG-HRManagement-RW | Restricted access to Human Resources and Management |

The file server also displayed a Main Office read/write group in its parent-level ACL configuration.

The use of security groups provided a scalable approach to resource administration by separating user identities from resource permissions.

### Least-Privilege Access Design

The file server was configured to provide employees with access to the resources required for their assigned responsibilities.

The intended departmental access model was:

- All designated employees could access Public resources.
- Main Office employees could access Finances and Operations.
- Only designated Main Office personnel could access Human Resources and Management.
- IT Department employees could access IT Department resources.
- Standard departmental users were restricted from accessing resources outside their assigned permissions.

### Departmental Access Matrix

The following matrix represents the intended standard-user access model rather than an exhaustive export of every historical ACL entry.

| Resource | Main Office Standard Users | Authorized HR/Management Users | IT Department Users |
|---|:---:|:---:|:---:|
| Public | Read/Write | Read/Write | Read/Write |
| Finances | Read/Write | Read/Write | Denied |
| Operations | Read/Write | Read/Write | Denied |
| Human Resources | Denied | Read/Write | Denied |
| Management | Denied | Read/Write | Denied |
| IT Department | Denied | Denied | Read/Write |

Administrative accounts and infrastructure-level privileges are separate from this standard-user access matrix.

### Access Control Visualization

<p align="center">
  <img src="Diagrams/12-departmental-access-control.png" alt="Departmental group-based resource access visualization">
</p>

### Access Control List Configuration

I configured Windows-compatible SMB access control lists on the TrueNAS file server to enforce group-based authorization.

Although permissions were administered and evaluated through a Windows-oriented access model, the underlying storage filesystem was ZFS rather than native NTFS.

The implementation required consideration of:

- Active Directory security group membership.
- File and folder permissions.
- Parent directory permissions.
- Permission inheritance.
- Directory traversal.
- Read and write authorization.
- Restricted departmental access.
- Administrative permissions.

### Parent Directory and Traverse Permissions

One of the challenges encountered during implementation was ensuring that users could reach their authorized folders without receiving unnecessary access to other organizational resources.

The parent-level Company-Shared ACL included Traverse permissions for relevant domain security groups.

This allowed authorized users to navigate through the directory structure while resource-level ACLs determined which folders and files they were permitted to access.

<p align="center">
  <img src="Diagrams/13-directory-traverse-permissions.png" alt="Parent directory traversal and resource-level authorization workflow">
</p>

### Permission Troubleshooting

Implementing the intended access model required multiple rounds of configuration and testing.

During the process, I investigated issues involving inheritance, directory traversal, folder access, file access, and security group assignments.

Rather than assuming that a configured permission was functioning correctly, I tested the resulting behavior from the perspective of actual domain user accounts.

### Final Access Validation

I logged into the departmental workstations using different domain user accounts and tested access to the company file server.

The validation process included both positive and negative access testing.

**Positive testing** confirmed that authorized users could access their assigned organizational resources.

**Negative testing** confirmed that users were denied access to resources outside their assigned permissions.

This was the final functional validation of the small-office infrastructure.

### Project Screenshots

<p align="center">
  <img src="Screenshots/IMG_5084.png" width="950" alt="Company file server access testing">
</p>
<p align="center">
  <em>Figure 35: Company file server access testing within the virtualized domain environment.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5085.png" width="950" alt="Company shared folder structure">
</p>
<p align="center">
  <em>Figure 36: Departmental folder structure accessed through Windows File Explorer.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5086.png" width="950" alt="Unauthorized departmental access denied">
</p>
<p align="center">
  <em>Figure 37: Access denial during negative permission testing.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5087.png" width="950" alt="TrueNAS Company Shared access control list">
</p>
<p align="center">
  <em>Figure 38: TrueNAS Company-Shared ACL displaying domain security groups and parent-level Traverse permissions.</em>
</p>

---

## Challenges and Troubleshooting

Throughout the project, I encountered infrastructure and configuration issues that required investigation, corrective action, and functional testing.

### 1. Virtual Network Connectivity

**Problem:** Establishing reliable communication between virtual machines while maintaining internet access introduced additional network configuration requirements.

**Approach:** Reviewed virtual switch configuration, network adapters, IP addressing, DNS, and internal network connectivity.

**Outcome:** Established functional internal domain communication and external connectivity for the required client systems.

### 2. Mail Server Installation Dependencies

**Problem:** The hMailServer installer repeatedly encountered .NET Framework download errors.

**Resolution:** Manually enabled .NET Framework 3.5 and 4.8 through Windows Features.

**Outcome:** Successfully completed the hMailServer installation.

### 3. Domain Controller Resource Availability

**Problem:** The domain controller became unavailable and could not restart because insufficient host memory was available.

**Resolution:** Released host resources by shutting down another virtual machine and restarted the domain controller.

**Outcome:** Restored domain services and internal DNS resolution.

### 4. Mail Server Network Connectivity

**Problem:** The IT Department workstation could communicate with the domain controller but could not directly reach the mail server.

**Resolution:** Investigated direct IP connectivity and corrected the relevant Windows Defender Firewall profiles and inbound rules.

**Outcome:** Restored network connectivity to the mail server.

### 5. Missing Mail Server DNS Records

**Problem:** Thunderbird encountered mail server discovery and connection difficulties, and the necessary DNS records were missing.

**Resolution:** Manually created Host (A) and Mail Exchanger (MX) records within the internal DNS zone.

**Outcome:** Established the internal mail server hostname and mail routing information. Subsequent functional testing confirmed successful email transmission and reception.

### 6. TrueNAS Cross-Subnet Domain Integration

**Problem:** The physical TrueNAS server and virtualized domain infrastructure operated on separate subnets, preventing successful domain integration.

**Resolution:** Investigated routing, connectivity, and DNS configuration and implemented the necessary static routing and DNS changes.

**Outcome:** Successfully joined the TrueNAS server to backrooms.local.

### 7. Group Policy Security Filtering and Delegation

**Problem:** The Main Office Control Panel restriction policy did not apply to the intended user account.

**Root Cause:** Removing Authenticated Users from security filtering also removed the Read permission required for policy retrieval and evaluation.

**Resolution:** Restored Read-only delegation for Authenticated Users while limiting Apply Group Policy permission to Main Office End Users.

**Outcome:** Successfully applied and validated the departmental restriction policy.

### 8. File Server Permissions and Inheritance

**Problem:** Configuring department-based access required careful management of parent permissions, inheritance, traversal, and resource-level authorization.

**Resolution:** Reviewed security group assignments and ACL configurations and performed repeated testing using different domain user accounts.

**Outcome:** Confirmed authorized access to assigned resources and denial of unauthorized departmental access.

### Troubleshooting Methodology

<p align="center">
  <img src="Diagrams/14-troubleshooting-methodology.png" alt="Structured infrastructure troubleshooting and resolution methodology">
</p>

---

## Testing and Validation

The completed environment was evaluated through infrastructure configuration checks, client-side testing, service validation, and access control testing.

| Validation Area | Result |
|---|:---:|
| Hyper-V virtual infrastructure deployment | Successful |
| Windows Server deployment | Successful |
| Active Directory domain creation | Successful |
| Organizational unit configuration | Successful |
| Domain user account creation | Successful |
| DNS configuration and internal resolution | Successful |
| DHCP configuration | Successful |
| Windows client domain membership | Successful |
| Domain user authentication | Successful |
| Group Policy configuration | Successful |
| Screen lock policy implementation | Successful |
| Spiceworks help desk deployment | Successful |
| Internal mail server deployment | Successful |
| Internal mailbox creation | Successful |
| Thunderbird client deployment | Successful |
| Internal email transmission | Successful |
| Internal email reception | Successful |
| TrueNAS Active Directory integration | Successful |
| Company-Shared SMB deployment | Successful |
| Security group-based authorization | Successful |
| Control Panel restriction policy | Successful |
| Windows Settings restriction policy | Successful |
| Group Policy delegation correction | Successful |
| Authorized departmental folder access | Successful |
| Unauthorized departmental access denial | Successful |
| Final domain-user access validation | Successful |

### Final Infrastructure Capabilities

<table>
  <tr>
    <td align="center" width="33%">
      <h3>Identity</h3>
      Active Directory
    </td>
    <td align="center" width="33%">
      <h3>Networking</h3>
      DNS and DHCP
    </td>
    <td align="center" width="33%">
      <h3>Administration</h3>
      Group Policy
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>IT Support</h3>
      Spiceworks
    </td>
    <td align="center">
      <h3>Communication</h3>
      Internal Email
    </td>
    <td align="center">
      <h3>Storage</h3>
      TrueNAS SMB
    </td>
  </tr>
  <tr>
    <td align="center" colspan="3">
      <h3>Security and Access Management</h3>
      Centralized Authentication · Security Groups · ACLs · Least-Privilege Access
    </td>
  </tr>
</table>

---

## Security Considerations

Security was incorporated throughout the project through centralized identity management, targeted policies, and resource-level authorization.

The primary security considerations included:

- Individual domain user accounts.
- Separation of standard user and administrative responsibilities.
- Organizational units for structured administration.
- Security group-based policy targeting.
- Centralized workstation security policies.
- Automatic workstation locking.
- Restricted access to Control Panel and Windows Settings.
- Appropriate Group Policy delegation permissions.
- Host-based firewall configuration.
- Internal email account administration.
- Domain-integrated SMB authentication.
- Group-based file and folder authorization.
- Parent directory traversal permissions.
- Least-privilege departmental access.
- Positive and negative authorization testing.

### Infrastructure Documentation and Privacy

Internal IP addresses have been partially masked throughout this written documentation.

The DHCP scope is represented by its available address capacity rather than its exact starting and ending addresses.

The previously disclosed reserved mail server IP address is the sole exception to the IP address masking convention.

The project was designed as a controlled educational environment rather than a production business deployment.

The implemented configurations demonstrate practical infrastructure administration and security principles without representing a fully hardened production architecture.

---

## Skills Demonstrated

### Windows Server and Active Directory Administration

- Windows Server deployment and configuration.
- Active Directory Domain Services administration.
- Domain controller configuration.
- Organizational unit management.
- Domain user account administration.
- Security group management.
- Windows client domain joining.
- Centralized identity management.
- Group Policy configuration.
- Group Policy security filtering.
- Group Policy delegation troubleshooting.
- Remote Desktop access administration.

### Networking and Infrastructure

- Microsoft Hyper-V administration.
- Virtual machine deployment.
- Virtual switch configuration.
- TCP/IP configuration.
- Static and dynamic IP addressing.
- DNS administration.
- DHCP administration.
- DHCP address reservations.
- Host and MX record configuration.
- Cross-subnet connectivity.
- Static routing.
- Network connectivity troubleshooting.
- Windows Defender Firewall administration.

### IT Support and Service Management

- Spiceworks Cloud Help Desk administration.
- Simulated service request management.
- Ticket assignment and progress tracking.
- Technical issue documentation.
- Structured troubleshooting.
- Root cause identification.
- Corrective action implementation.
- Functional validation.
- Resolution documentation.

### Internal Communications

- Dedicated mail server deployment.
- hMailServer installation and administration.
- Internal mail domain configuration.
- Mailbox administration.
- Thunderbird client configuration.
- Mail server connectivity troubleshooting.
- Application dependency troubleshooting.
- Email transmission and reception testing.

### Storage and Access Management

- TrueNAS Active Directory integration.
- Domain-integrated SMB file sharing.
- Centralized company storage administration.
- Active Directory identity integration.
- Security group-based authorization.
- File and folder ACL configuration.
- Permission inheritance troubleshooting.
- Directory traversal permissions.
- Least-privilege access implementation.
- Positive and negative authorization testing.

---

## Project Methodology

This project was a self-directed learning initiative designed to develop practical IT infrastructure, systems administration, and technical support skills.

Throughout the project, I used technical documentation, online resources, and AI as a technical assistant and learning guide to support research, implementation, troubleshooting, project documentation, and progress tracking.

My contributions included infrastructure planning, design decisions, hands-on configuration, deployment, integration, troubleshooting, testing, and validation.

The organization, employee identities, and business service requests were simulated for educational purposes. The infrastructure deployment, configuration changes, technical troubleshooting, and functional testing were performed within my home lab.

---

## Project Conclusion

The Backrooms.local Small Office Project successfully established a functional simulated business IT environment incorporating centralized identity management, networking, workstation administration, internal communications, IT support operations, and organizational file storage.

By combining virtualized Windows infrastructure with an existing physical TrueNAS server, I expanded my home lab beyond standalone systems and developed an integrated environment in which multiple infrastructure services worked together.

The project provided practical experience with Active Directory administration, DNS, DHCP, Group Policy, virtualization, help desk workflows, internal email services, domain integration, and security group-based access management.

Throughout the implementation, I encountered and resolved issues involving network connectivity, application dependencies, virtualization resources, firewall configuration, DNS records, Group Policy delegation, cross-subnet domain integration, and file server permissions.

The final environment was validated through domain authentication, successful internal email transmission and reception, workstation security policy testing, and departmental file access testing.

The project was officially completed on August 31, 2026.

---

## Previous Infrastructure Project

The physical TrueNAS server integrated into this environment was originally deployed during my first home lab project.

That project established the storage infrastructure that was subsequently incorporated into Backrooms.local as a domain-integrated company file server.

[View Project 01: Secure TrueNAS Home NAS Deployment](https://github.com/whoami-tylerjackson01/Secure-TrueNAS-Home-NAS-Deployment/blob/main/README.md)

---

## Project Navigation

<p align="center">
  <a href="https://github.com/whoami-tylerjackson01/Backup-Linux-File-Server">Next Project: Backup Linux File Server ➡</a>
</p>

<p align="center">
  <a href="https://github.com/whoami-tylerjackson01/whoami-tylerjackson01/blob/main/README.md">⬅ Return to Main Portfolio</a>
</p>
