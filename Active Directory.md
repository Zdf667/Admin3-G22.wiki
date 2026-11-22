# Lab 3: Active Directory & Domain Management Guide  
**Authors:** Group 22  
**Date:** November 22, 2026  

## Introduction
This document explains how to set up and manage an Active Directory domain using Windows Server 2025. The goal is to change our Proxmox storage to host large ISO files, deploy a Domain Controller (DC) and a client computer in two different subnets, organize users and computers in Active Directory, and apply common settings across the domain using Group Policy Objects (GPOs).  
## 1. Prerequisites & Storage Change
Windows Server ISO files are very large, so we need to prepare more space on the local disks of our Proxmox servers (hyps2201 / hyps2202) before creating the virtual machines.  
### 1.1 Removing ZFS & Creating Directory Storage  
**Empty Existing Storage:** Delete or move any virtual machines stored on the local ZFS pool so the disks are completely empty.  
**Remove ZFS:** On each Proxmox node, go to Disks > ZFS and delete the ZFS storage pool (also remove it from Datacenter > Storage if needed).  
**Create Directory on the Hypervisor:** Select your hypervisor node, go to Disks > Directory > Create: Directory, and create a new directory storage on the free disk (e.g., local-iso).  
**Create Directory at Datacenter Level:** Go to Datacenter > Storage > Add > Directory (or edit your new storage) and make sure the ISO image content option is selected.  
### 1.2 Downloading ISOs
Upload the required installation images to your new ISO storage:  
- Windows Server 2025 ISO (used for both the server and the client machine).  
- VirtIO Drivers ISO: Download virtio-win.iso via URL  
```
https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso 
```
Windows needs these drivers to recognize VirtIO disks and network cards during installation.
## 2. Deploying the Windows Virtual Machines
We need two Windows Server 2025 VMs placed in two separate subnets (for example, VLAN 220 10.22.0.0/24 for servers and VLAN 221 10.22.1.0/24 for clients on pfSense, with routing enabled between them).  
### 2.1 VM Creation & Installation
1. **Disk Settings:** Create both VMs with a maximum disk size of 50 GB using VirtIO Block. Attach virtio-win.iso as a second CD/DVD drive so you can load the drivers.  
2. **Network Settings:** Connect the VMs to the vmNet bridge, disable the firewall, and set the right VLAN tag for each subnet (VLAN 220 for the server, VLAN 221 for the client).  
3. **Install VirtIO Drivers:** During the Windows setup, click Load driver and select the disk (viostor) and network (NetKVM) drivers from virtio-win.iso.  
## 3. Domain Controller Configuration
On the first Windows VM (DC2201), configure the server to become the Domain Controller:  
### 3.1 Basic Setup
1. **Server Name:** Rename the machine using a clear naming convention (e.g., DC2201) and restart it.  
2. **Time Zone:** Set the correct time zone ((UTC+01:00) Brussels, Copenhagen, Madrid, Paris).  
3. **Static IP:** Configure a static IP address in the server subnet (e.g., 10.22.0.10/24, Gateway 10.22.0.254, Preferred DNS 127.0.0.1).  
### 3.2 Installing Roles & Promoting the Server
1. **Install Roles:** Open Server Manager > Manage > Add Roles and Features and install:
    - Active Directory Domain Services (AD DS)
    - DNS Server
    - DHCP Server
    - File and Storage Services (File Server)
2. **Promote to Domain Controller:** Click the yellow warning flag in Server Manager and click Promote this server to a domain controller.
    - Select Add a new forest and choose a domain name ending with .lab (e.g., group22.lab).
    - Enter a DSRM password, finish the setup wizard, and restart the server.
3. **DHCP Configuration:** Open the DHCP console from Tools, authorize the server, and create an IP scope for the client network (if pfSense handles DHCP on the client VLAN, disable it on pfSense or configure a DHCP Relay pointing to 10.22.0.10).  
### 3.3 Testing the Installation
Open Command Prompt (cmd) on the server and run these two commands to check if Active Directory and DNS work properly:  
```
dcdiag
dcdiag /test:DNS  
```
## 4. Managing Active Directory (ADUC)
Open Server Manager > Tools > Active Directory Users and Computers (ADUC). Instead of using the default flat containers, we create Organizational Units (OUs) to organize objects in a clean hierarchy:  
1. **Create OUs:** Right-click on the domain (group22.lab) > New > Organizational Unit and create three OUs:  
    - users
    - Groups
    - Computers
2. **Create User & Group:**  
    - In the users OU, create a user account with your own name.  
    - In the Groups OU, create a group named students.
    - Add your new user account to the students group.  

## 5. Client Workstation Configuration
Go to the second Windows VM (CLI2201) in the client subnet:  
1. **Configure DNS:** Open the network adapter settings and set the Preferred DNS server to the IP address of your Domain Controller (10.22.0.10).  
2. **Join the Domain:** Open System Properties (sysdm.cpl), click Change, select Domain, type group22.lab, enter the domain administrator credentials, and reboot the machine.  
3. **Move Computer Object:** On DC2201, open ADUC, find your client VM inside the default Computers container, and move it to your custom Computers OU.  
4. **Test Login:** Log in to the client workstation using your domain user account (GROUP22\<username>) to verify that everything works.  

## 6. Domain Management with GPOs
Open Server Manager > Tools > Group Policy Management to apply centralized rules across the domain:  
1. **Password Complexity Policy:**  
    - Edit the Default Domain Policy linked to the domain.  
    - Go to Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy.  
    - Enable Password must meet complexity requirements (and set the minimum password length if needed).  
2. **NTP Settings (Time Synchronization):**  
    - Create a new GPO (e.g., GPO_NTP) linked to the domain.  
    - Go to Computer Configuration > Policies > Administrative Templates > System > Windows Time Service > Time Providers.  
    - Enable Configure Windows NTP Client (using an NTP server like 0.be.pool.ntp.org,0x9) and Enable Windows NTP Client.  
3. **Allow RDP for the "Students" Group:**  
    - Create a new GPO (e.g., GPO_RDP_Students) and link it to the Computers OU.  
    - Go to Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections and enable Allow users to connect remotely by using Remote Desktop Services.  
    - Go to Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment, open Allow log on through Remote Desktop Services, and add the students group (plus Administrators).  
    - Allow inbound RDP traffic (port 3389) in Windows Defender Firewall with Advanced Security inside the GPO.   Apply & Test: Run gpupdate /force on the client workstation and test connecting to it via Remote Desktop (RDP) with your student user account.
## 7. Lab Questions  
1. **What does "FSMO" stand for, and what is the concept behind it?**  

FSMO stands for Flexible Single Master Operations. While Active Directory normally allows changes on any Domain Controller through multi-master replication, some critical tasks would create conflicts if they happened on two servers at the same time. To prevent database errors, these five specific roles (Schema Master, Domain Naming Master, RID Master, PDC Emulator, and Infrastructure Master) are each assigned to only one Domain Controller at a time.

2. **What is a GPO and what is it for?**  

 GPO stands for Group Policy Object. It is a set of configuration rules in Active Directory used to centrally manage and secure users and computers across the domain. By linking a GPO to a domain or an Organizational Unit (OU), administrators can automatically apply settings like password policies, NTP time sync, or RDP permissions to all targeted machines without configuring them one by one.

3. **What is the difference between a Security Group and a Distribution Group, and what are the Security Group scopes?**  

A Security Group has a Security Identifier (SID) and is used to assign access permissions to network resources (such as shared folders or RDP), while a Distribution Group is only used by email applications to send messages to several users at once. A Security Group can have three scopes: Domain Local (used to grant permissions to resources within the same domain where the group is created), Global (used to group users from a single domain so they can be assigned permissions in any domain of the forest), and Universal (used to group users and Global groups across multiple domains within the same forest).