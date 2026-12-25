# Windows-Server-and-Windows-Client-Configuration
It is my Practice Lab
Author - Laxman Chaudhary
# Windows Server 2022 & Active Directory Home Lab

**Author:** Laxman Chaudhary  
**Project Type:** IT Infrastructure / System Administration Home Lab  
**Platform:** Kali Linux with QEMU/KVM Virtualization

## 1. Project Overview

This project demonstrates the deployment and configuration of a Windows Server 2022 environment with Active Directory Domain Services (AD DS).

I built this home lab using QEMU/KVM virtualization on a Kali Linux host. The objective was to gain practical experience in Windows Server administration, domain management, DNS configuration, and Windows client integration.

## 2. Lab Architecture

| Component | Configuration |
|---|---|
| Host Operating System | Kali Linux |
| Virtualization | QEMU/KVM |
| VM Management | Virtual Machine Manager |
| Server OS | Windows Server 2022 |
| Server Hostname | LAB-DC01 |
| Domain Name | lab.local |
| Server IP Address | 10.10.10.10 |
| Client OS | Windows 10 Pro |
| Client Hostname | LAB-CLIENT01 |
| Domain User | LAB\jsmith |

## 3. Technologies Used

- Windows Server 2022
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Windows 10 Pro
- Kali Linux
- QEMU/KVM
- Virtual Machine Manager
- TCP/IP Networking
- Virtual Networking

## 4. Project Implementation

### Step 1: Virtualization Environment

- Prepared Kali Linux as the host operating system.
- Installed and configured QEMU/KVM.
- Used Virtual Machine Manager to create and manage virtual machines.
- Created virtual machines for Windows Server 2022 and Windows 10 Pro.

### Step 2: Windows Server 2022 Configuration

- Installed Windows Server 2022.
- Configured the server hostname as LAB-DC01.
- Assigned static IP address 10.10.10.10.
- Installed Active Directory Domain Services.
- Promoted the server to a Domain Controller.
- Created the domain lab.local.

### Step 3: DNS Configuration

- Configured DNS on the Domain Controller.
- Verified forward DNS resolution.
- Configured and verified reverse DNS lookup.
- Tested domain controller discovery.

### Step 4: Windows Client Configuration

- Installed Windows 10 Pro in a virtual machine.
- Configured network connectivity.
- Configured the client to use the Domain Controller for DNS.
- Joined the Windows client to lab.local.
- Successfully logged in using the domain account LAB\jsmith.

## 5. Testing and Verification

The following checks were performed:

| Test | Result |
|---|---|
| Domain Controller configuration | Successful |
| Forward DNS resolution | Successful |
| Reverse DNS lookup | Successful |
| DNS service verification | Successful |
| Domain Controller discovery | Successful |
| Windows client domain joining | Successful |
| Domain user login | Successful |

Commands used for verification:

**Check domain controller discovery:**

```cmd
nltest /dsgetdc:lab.local
```

**Check IP configuration:**

```cmd
ipconfig /all
```

**Test DNS resolution:**

```cmd
nslookup lab.local
```

## 6. Skills Demonstrated

- Windows Server administration
- Active Directory management
- Domain Controller configuration
- DNS administration
- Static IP configuration
- Windows client domain joining
- Domain authentication
- Linux virtualization
- Network troubleshooting
- Virtual machine administration

## 7. Learning Outcomes

Through this project, I gained hands-on experience deploying a Windows Server environment, configuring Active Directory, managing DNS, integrating Windows clients into a domain, and troubleshooting infrastructure issues.

This project helped strengthen my practical understanding of enterprise IT environments and system administration.

## 8. Future Improvements

Planned additions to this lab include:

- Organizational Units (OUs)
- Group Policy Objects (GPOs)
- Group and user management
- Shared folders and NTFS permissions
- PowerShell administration
- Windows security auditing
- Microsoft Sentinel integration

## 9. Repository

GitHub: https://github.com/laxmanchaudhary478/Windows-Server-and-Windows-Client-Configuration

---

**Note:** This is a personal educational home lab. All configurations and domain accounts are for testing and learning purposes.
