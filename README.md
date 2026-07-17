# Enterprise Active Directory Infrastructure Lab

## Overview

This project demonstrates the deployment of a small enterprise Active Directory environment using Oracle VirtualBox.

The lab simulates a business network consisting of:
- Windows Server 2025 Domain Controller (DC01)
- Windows 11 Client Workstation (PC01)

The purpose of this project was to gain hands-on experience with Active Directory administration, DNS configuration, domain authentication, Windows networking, and troubleshooting skills relevant to system administration and security operations roles.

---

## Project Objectives

- Deploy Active Directory Domain Services (AD DS)
- Configure DNS services
- Promote Windows Server to a Domain Controller
- Create Organizational Units (OUs)
- Create and manage Active Directory users
- Join a Windows 11 client to the domain
- Verify domain authentication
- Troubleshoot DNS and network connectivity

---
## Lab Environment

| Component | Technology |
|-----------|------------|
| Hypervisor | Oracle VirtualBox |
| Server OS | Windows Server 2025 Evaluation |
| Client OS | Windows 11 |
| Directory Services | Active Directory Domain Services |
| DNS | Windows DNS Server |
| Network | VirtualBox NAT |
| Domain | corp.local |

---

## Technologies Used

- Windows Server 2025
- Windows 11
- Oracle VirtualBox
- Active Directory Domain Services (AD DS)
- DNS
- Command Prompt
- PowerShell

---
## Project Walkthrough

### Part 1 – Virtual Machine Deployment

- Installed Windows Server 2025 in Oracle VirtualBox
- Installed Windows 11 client workstation
- Configured virtual networking
- Verified communication between systems

---

### Part 2 – Active Directory Deployment

- Installed the Active Directory Domain Services (AD DS) role
- Promoted Windows Server to a Domain Controller
- Created the `corp.local` domain
- Verified Domain Controller functionality

---

### Part 3 – Active Directory Administration

- Created Organizational Units (OUs)
- Created and managed user accounts
- Organized Active Directory objects
- Configured DNS settings

---

### Part 4 – Client Configuration

- Configured Windows 11 client networking
- Joined PC01 to the `corp.local` domain
- Verified successful domain authentication

---

### Part 5 – Validation and Troubleshooting

- Verified domain login functionality
- Tested DNS resolution using `nslookup`
- Verified user authentication using `whoami`
- Troubleshot DNS and network connectivity issues

---
## Skills Demonstrated

- Active Directory Administration
- Windows Server Administration
- DNS Administration
- Windows Client Management
- Domain Authentication
- User and Organizational Unit Management
- Network Troubleshooting
- Virtualization
- Technical Documentation
- System Administration Practices

---

## Lessons Learned

This project provided hands-on experience deploying and managing an enterprise-style Active Directory environment.

Through this lab, I gained practical experience with Domain Controller deployment, DNS configuration, Active Directory object management, domain authentication, Windows networking, and troubleshooting common enterprise IT issues.

This project also improved my ability to document technical procedures and create organized project documentation for professional use.

---

## Future Improvements

Future enhancements planned for this lab include:

- Configure Group Policy Objects (GPOs)
- Deploy DHCP services
- Add an additional Domain Controller for redundancy
- Create file shares with NTFS permissions
- Implement additional user management scenarios
- Add PowerShell automation for administrative tasks

---
## Project Documentation

The complete project report is available here:

[Enterprise Active Directory Lab Report](./Documents/Enterprise_AD_Infrastructure.pdf)

---

## Screenshots

### Active Directory Domain Environment

![Active Directory Domain](./Screenshots/Chapter_2_Domain_Controller/P1_CH2_02_ADUC_Domain.png)

### Domain Authentication Validation

![Domain Authentication](./Screenshots/Chapter_3_Client_Deployment/P1_CH3_03_PC01_Domain_Authentication.png)

### DNS Validation

![DNS Validation](./Screenshots/Chapter_3_Client_Deployment/P1_CH3_04_PC01_DNS_Validation.png)

---
## Repository Structure

```
Enterprise-Active-Directory-Lab/
│
├── README.md
│
├── docs/
│   └── Enterprise_AD_Infrastructure.pdf
│
├── images/
    ├── CH1/
    ├── CH2/
    ├── CH3/
    ├── CH4/
    └── Network_Diagram.png
```

---

## Author

**Tavarian B**

Bachelor of Science – Information Technology

Certifications:
- CompTIA A+
- CompTIA Network+
- CompTIA Security+
- ISC2 Certified in Cybersecurity (CC)

Currently pursuing a Bachelor of Science in Cybersecurity.

---

## Project Purpose

This project was created as part of my cybersecurity home lab development to build practical experience with enterprise infrastructure, Active Directory administration, Windows Server management, and troubleshooting skills relevant to System Administration, NOC, and Security Operations (SOC) roles.
