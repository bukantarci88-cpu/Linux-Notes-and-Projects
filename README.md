# 🐧 Linux Notes and Projects

A hands-on Linux learning repository containing practical exercises, command-line examples, system administration tasks, scripting projects, networking configurations, and security-related labs.

This repository serves as a technical reference for Linux administration and security.

## 🎯 Repository Objectives

- Understand Linux distributions, architecture, and core components.
- Develop practical command-line and shell scripting skills.
- Manage users, groups, permissions, and account security.
- Configure local, encrypted, and network storage.
- Automate administrative tasks using Bash, `cron`, and `at`.
- Configure Linux networking and essential network services.
- Manage processes, system logs, software packages, and boot processes.
- Implement Linux security controls, firewalls, and intrusion detection.
- Apply system hardening, backup strategies, and security policies.

## 📚 Table of Contents

### 🐧 1. Linux Distributions and Fundamentals
- [Lab 1: Distributions and Key Components](#lab-1-distributions-and-key-components)
  - Lab 1.1: Installing CentOS
  - Lab 1.2: Installing Ubuntu
  - Lab 1.3: Installing Kali Linux

### 💻 2. Working on the Command Line
- Lab 2.1: Managing Files
- Lab 2.2: Using Shell Features
- Lab 2.3: Compressing Files

### 📖 3. Getting Help
- Lab 3.1: Getting Help with `man`
- Lab 3.2: Getting Help with `info`

### ✏️ 4. Editing Files
- Lab 4.1: Editing Files with the Vim Editor

### 🔧 5. Troubleshooting Linux
- Lab 5.1: Troubleshooting Linux Issues
- Lab 5.2: Configuring User Notifications

### 👥 6. Managing Group Accounts
- Lab 6.1: Managing Group Accounts
- Lab 6.2: Managing Group Administrators

### 👤 7. Managing User Accounts
- Lab 7.1: Managing User Accounts
- Lab 7.2: Securing User Accounts
- Lab 7.3: Configuring `sudo`

### 🔐 8. Developing an Account Security Policy
- Lab 8.1: Testing the Security of Accounts
- Lab 8.2: Developing an Account Security Policy

### 🛡️ 9. File Permissions and Access Control
- Lab 9.1: Managing File Permissions
- Lab 9.2: Managing Special Permissions
- Lab 9.3: Enabling Access Control Lists (ACLs)
- Lab 9.4: Managing File Ownership and Attributes
- Lab 9.5: Monitoring Security Issues with SELinux

### 💾 10. Managing Local Storage: Essentials
- Lab 10.1: Creating Partitions and Filesystems
- Lab 10.2: Mounting Filesystems at Boot
- Lab 10.3: Managing Swap Devices

### 🔒 11. Managing Local Storage: Advanced Features
- Lab 11.1: Managing Encrypted Filesystems
- Lab 11.2: Configuring Logical Volumes (LVM)
- Lab 11.3: Administering Disk Quotas
- Lab 11.4: Managing Hard and Soft Links

### 🌐 12. Managing Network Storage
- Lab 12.1: Configuring Samba
- Lab 12.2: Administering NFS
- Lab 12.3: Managing iSCSI

### 🗄️ 13. Developing a Storage Security Policy
- Lab 13.1: Backing Up a Filesystem
- Lab 13.2: Developing a Backup Security Policy

### ⏰ 14. Crontab and At
- Lab 14.1: Managing `crontab`
- Lab 14.2: Configuring `at` Commands

### 📜 15. Linux Shell Scripting
- Lab 15.1: Script Project #1
- Lab 15.2: Script Project #2

### ⚙️ 16. Common Automation Tasks
- Lab 16.1: Script Project #3
- Lab 16.2: Script Project #4

### 🔐 17. Developing an Automation Security Policy
- Lab 17.1: Securing `crontab` and `at`
- Lab 17.2: Creating an Automation Security Policy

### 🌍 18. Networking Basics
- Lab 18.1: Exploring Networking Components

### 🔌 19. Network Configuration
- Lab 19.1: Understanding Network Configuration on CentOS
- Lab 19.2: Understanding Network Configuration on Ubuntu

### 📡 20. Network Service Configuration: Essential Services
- Lab 20.1: Configuring a BIND Server
- Lab 20.2: Configuring a Postfix Server

### 🌐 21. Network Service Configuration: Web Services
- Lab 21.1: Configuring and Administering an Apache Server
- Lab 21.2: Configuring a Proxy Server

### 🔑 22. Connecting to Remote Systems
- Lab 22.1: Configuring an FTP Server
- Lab 22.2: Administering an SSH Server

### 🛡️ 23. Developing a Network Security Policy
- Lab 23.1: Administering Kernel Security Parameters
- Lab 23.2: Securing a System with TCP Wrappers
- Lab 23.3: Configuring Network Time Protocol (NTP)
- Lab 23.4: Creating a Networking Security Policy

### 🖥️ 24. Process Control
- Lab 24.1: Managing System Processes
- Lab 24.2: Displaying System Information

### 📋 25. System Logging
- Lab 25.1: Managing Log Files
- Lab 25.2: Configuring Log Rotation

### 📦 26. Red Hat-Based Software Management
- Lab 26.1: Managing Software Packages with `rpm`
- Lab 26.2: Managing Software Packages with `yum`

### 📦 27. Debian-Based Software Management
- Lab 27.1: Managing Software Packages with `dpkg`
- Lab 27.2: Managing Software Packages with `apt`

### 🚀 28. System Booting
- Lab 28.1: Configuring GRUB Security
- Lab 28.2: Managing the Startup Process

### 🔍 29. Developing a Software Management Security Policy
- Lab 29.1: Exploring Common Vulnerabilities and Exposure (CVE) Reports
- Lab 29.2: Managing and Securing Legacy Services

### 🕵️ 30. Footprinting
- Lab 30.1: Using Probing Tools
- Lab 30.2: Scanning the Network

### 🔥 31. Firewalls
- Lab 31.1: Creating a Firewall to Protect a System

### 🚨 32. Intrusion Detection
- Lab 32.1: Creating an Intrusion Detection Security Plan

### 🔐 33. Additional Security Tasks
- Lab 33.1: Configuring Fail2ban
- Lab 33.2: Encrypting Files with GPG

---

## 🧰 Technologies and Tools

The repository includes practical work with the following technologies and utilities:

| Category | Technologies / Tools |
|---|---|
| Linux Distributions | CentOS, Ubuntu, Kali Linux |
| Shell & Scripting | Bash, Vim |
| User Management | useradd, usermod, groupadd, sudo |
| File Security | chmod, chown, ACL, SELinux |
| Storage Management | fdisk, mkfs, mount, LVM, LUKS |
| Network Storage | Samba, NFS, iSCSI |
| Automation | cron, crontab, at |
| Networking | TCP/IP, DNS, BIND, NTP |
| Network Services | Apache, Postfix, SSH, FTP |
| System Management | systemctl, ps, top, journalctl |
| Package Management | RPM, YUM, DPKG, APT |
| System Security | Firewalls, Fail2ban, GPG |
| Security Monitoring | System Logs, Intrusion Detection |

## 📂 Repository Structure

```text
Linux-Notes-and-Projects/
│
├── Lab-01-Distributions-and-Key-Components/
├── Lab-02-Working-on-the-Command-Line/
├── Lab-03-Getting-Help/
├── Lab-04-Editing-Files/
├── Lab-05-Troubleshooting-Linux/
├── Lab-06-Managing-Group-Accounts/
├── Lab-07-Managing-User-Accounts/
├── Lab-08-Account-Security-Policy/
├── Lab-09-File-Permissions/
├── Lab-10-Local-Storage-Essentials/
├── Lab-11-Local-Storage-Advanced/
├── Lab-12-Network-Storage/
├── Lab-13-Storage-Security-Policy/
├── Lab-14-Crontab-and-At/
├── Lab-15-Linux-Shell-Scripting/
├── Lab-16-Common-Automation-Tasks/
├── Lab-17-Automation-Security-Policy/
├── Lab-18-Networking-Basics/
├── Lab-19-Network-Configuration/
├── Lab-20-Network-Services-Essential/
├── Lab-21-Network-Services-Web/
├── Lab-22-Remote-Systems/
├── Lab-23-Network-Security-Policy/
├── Lab-24-Process-Control/
├── Lab-25-System-Logging/
├── Lab-26-Red-Hat-Software-Management/
├── Lab-27-Debian-Software-Management/
├── Lab-28-System-Booting/
├── Lab-29-Software-Management-Security/
├── Lab-30-Footprinting/
├── Lab-31-Firewalls/
├── Lab-32-Intrusion-Detection/
└── Lab-33-Additional-Security-Tasks/
```

## 🎯 Learning Outcomes

By working through these labs, the repository aims to build practical knowledge in:

- Linux system administration and troubleshooting.
- Command-line operations and Bash automation.
- Identity and access management.
- Filesystem security and storage administration.
- Network configuration and service administration.
- System monitoring, logging, and process management.
- Linux hardening and security policy development.
- Network defense, firewall configuration, and intrusion detection.

## ⚠️ Disclaimer

This repository is intended for educational purposes, technical reference, and hands-on Linux administration practice. All security-related exercises should be performed in authorized lab environments or on systems you own or have permission to test.

---

**📌 Continuous Learning | Linux Administration | Bash Scripting | System Security | Networking**
