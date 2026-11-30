# Lab 4: Active Directory FSMO Roles & Failover Guide  
**Authors:** Group 22  
**Date:** November 30, 2026  

## Introduction
This document explains how the five Flexible Single Master Operations (FSMO) roles work in an Active Directory forest. The goal is to deploy a second Domain Controller and a second domain in our forest, test what happens when each FSMO role holder goes offline, and write a clear procedure to transfer FSMO roles between Domain Controllers.  

## **Prerequisites & Environment Preparation**
To test role transfers and multi-domain operations, we need more than one Domain Controller and more than one domain in our forest.  

### **Deploying a Second Domain Controller (DC2202)**
We can reuse our second Windows Server 2025 virtual machine (previously the client workstation) to become a second Domain Controller in group22.lab:  
1. **Network Configuration:** Place DC2202 in the server subnet (VLAN 220) with a static IP address (e.g., 10.22.0.11/24, Gateway 10.22.0.254, Preferred DNS 10.22.0.10 pointing to DC2201).  
2. **Install AD DS & DNS:** Open Server Manager > Manage > Add Roles and Features and install Active Directory Domain Services and DNS Server.  
3. **Promote to Domain Controller:** Click the notification flag and select Promote this server to a domain controller.  
    - Choose Add a domain controller to an existing domain and select group22.lab.  
    - Keep DNS Server and Global Catalog (GC) checked, set the DSRM password, and finish the installation.  
4. **Verify Roles:** After rebooting, open  on DC2201 and run netdom query fsmo to confirm that DC2201 initially holds all five FSMO roles.  

### **Creating a Second Domain in the Forest**  
To test the Infrastructure Master role later, we need a second domain in the same forest (for example, a child domain sub.group22.lab or a tree domain):  
1. Deploy a third lightweight Windows Server VM (DC2203, e.g., 10.22.0.12/24, DNS 10.22.0.10) or use a dedicated lab VM.  
2. Install the AD DS role and promote the server by selecting Add a new domain to an existing forest (e.g., Child Domain sub.group22.lab).  
3. Ensure DC2202 in group22.lab is not a Global Catalog server when testing the Infrastructure Master role (or test cross-domain references properly), because a Global Catalog already holds a partial replica of all forest objects.  

### **FSMO Role Failure Scenarios & Observations**
In each scenario below, DC2201 (which holds all five FSMO roles) is shut down while DC2202 stays online.  

### **Schema Master**  
- **Scenario:** DC2201 (Schema Master) is turned off.  
- **Steps:**  
    - Shut down DC2201.
    - On DC2202, open mmc.exe, add the ADSI Edit snap-in, connect to the Schema naming context, and try to create or modify an attribute.  
- **Observations:** ADSI Edit displays an error message stating that the Schema Master server is unavailable or that modifications cannot be performed (The specified domain either does not exist or could not be contacted / Server unwilling to perform).  
- **Explanation:** The Active Directory schema defines all object classes and attributes for the entire forest. Only the Schema Master has read/write access to the schema partition; all other Domain Controllers only have a read-only copy to prevent conflicting database structures.  

### **Domain Naming Master**  
- **Scenario:**  DC2201 (Domain Naming Master) is turned off.  
- **Steps:**  
    - Keep DC2201 powered off.  
    - On DC2202, open Server Manager > Tools > Active Directory Domains and Trusts and attempt to add or configure a new domain in the forest
- **Observations:** The wizard fails with an error saying that the Domain Naming Master cannot be contacted.  
- **Explanation:** The Domain Naming Master controls the addition and removal of domains and application partitions in the forest. Without it, Active Directory cannot guarantee that a new domain name is unique across the forest, so the operation is blocked.  

### **RID Master**  
- **Scenario:** DC2201 (RID Master) is turned off.  
- **Steps:**  
    - Keep DC2201 powered off.  
    - On DC2202, open Active Directory Users and Computers (ADUC) and try to create ten new user accounts.  
- **Observations:** If DC2202 still has unused Relative IDs (RIDs) left in its local pool (usually 500 RIDs per block), the ten users are created normally.However, once DC2202 runs out of its local RID pool, creating new users fails with an error: 
    ```
    Windows cannot create the object because the Directory Service was unable to allocate a relative identifier
    ``` 
- **Explanation:** Every security principal (user, group, computer) needs a unique Security Identifier (SID), made of the Domain SID + a unique RID. The RID Master distributes blocks of RIDs to each DC. When the RID Master is offline, a DC can continue creating objects only until its current RID pool is empty.  

### **PDC Emulator**  
- **Scenario:** DC2201 (PDC Emulator) is turned off.  
- **Steps:**  
    - Keep DC2201 powered off.  
    - On DC2202, reset a user's password in ADUC, or try changing a user password from a client machine and check authentication/replication  
- **Observations:** 
    - When changing a password on DC2202, the GUI shows a warning that the PDC Emulator could not be contacted, although the change is saved locally on DC2202.  
    - Urgent password replication does not happen immediately, and clients authenticating against another DC may still have to use the old password until normal replication runs. Also, time synchronization across the domain stops working properly.  
- **Explanation:** The PDC Emulator is the primary authority for password changes, account lockouts, GPO editing, and NTP time synchronization. When a password fails on another DC, that DC forwards the check to the PDC Emulator in case the password was just changed. Without the PDC Emulator, urgent password updates and domain time sync are disrupted.  

### **Infrastructure Master**  
- **Scenario:** DC2201 (Infrastructure Master) is turned off.  
- **Steps:**  
    - Keep DC2201 powered off.  
    - Move a user object from group22.lab to sub.group22.lab (or rename a user referenced by a group in another domain).  
    - Open ADSI Edit on DC2202 and inspect the group's member attribute (cross-domain reference).  
- **Observations:** The group in the first domain still shows the old Distinguished Name (DN) or outdated reference of the moved user instead of updating automatically.  
- **Explanation:** The Infrastructure Master is responsible for updating cross-domain object references (such as when a user from Domain A is a member of a group in Domain B and gets moved or renamed). If the Infrastructure Master is offline, those cross-domain links become stale.  

### **Procedure: Switching FSMO Roles Between Domain Controllers**  
This standard operating procedure explains how an IT administrator can safely transfer FSMO roles from one online Domain Controller (DC2201) to another (DC2202).  

(**Note:** Use Transfer when both DCs are online and healthy. Only use Seize if the original role holder has permanently crashed and will never come back online.)  

### **Method A: Using the Graphical User Interface (GUI)**
Turn both DC2201 and DC2202 back on, log in to DC2202 as a Domain/Enterprise Admin, and transfer the chosen roles:  
- Transferring RID Master, PDC Emulator, and Infrastructure Master:  
    - Open Server Manager > Tools > Active Directory Users and Computers  
    - Right-click the domain (group22.lab) and select Change Domain Controller, then choose DC2202.  
    - Right-click the domain again and select Operations Masters.Select the tab for the role you want to move (RID, PDC, or Infrastructure), click Change, and confirm with Yes.  
- Transferring Domain Naming Master:  
    - Open Server Manager > Tools > Active Directory Domains and Trusts.  
    - Right-click Active Directory Domains and Trusts at the top, click Change Active Directory Domain Controller, and select DC2202.  
    - Right-click Active Directory Domains and Trusts again, select Operations Master, click Change, and confirm.  
- Transferring Schema Master:  
    - Open Command Prompt as Administrator and register the schema DLL: regsvr32 schmmgmt.dll.  
    - Open mmc.exe, go to File > Add/Remove Snap-in, and add Active Directory Schema.  
    - Right-click Active Directory Schema, click Change Active Directory Domain Controller, and select DC2202.  
    - Right-click Active Directory Schema again, select Operations Master, click Change, and confirm.  

### **3.2 Method B: Using Powershell**
You can transfer specific roles (for example, PDCEmulator and RIDMaster) in one command from DC2202:  
```
Move-ADDirectoryServerOperationMasterRole -Identity "DC2202" -OperationMasterRole PDCEmulator, RIDMaster
```  
(Role names: PDCEmulator, RIDMaster, InfrastructureMaster, SchemaMaster, DomainNamingMaster)

### **Verification**
Run the following command in PowerShell or CMD to confirm that DC2202 is now the owner of the transferred roles:  
```
netdom query fsmo
```  

### Lab Questions   
1. **What are the impacts of each FSMO role crashing?**  

If the Schema Master crashes, administrators cannot modify the Active Directory schema or install applications that need to extend it, although daily user logins still work normally. If the Domain Naming Master crashes, it becomes impossible to add or remove domains in the forest. If the RID Master crashes, Domain Controllers can only create new users, groups, or computers until their current local pool of Relative IDs runs out. If the PDC Emulator crashes, domain-wide time synchronization stops, urgent password changes are not replicated immediately across servers, and editing GPOs causes errors. Finally, if the Infrastructure Master crashes, cross-domain references for users or objects moved between different domains are not updated properly.  
2. **What strategies could you put in place to minimize these impacts in an organization?**  

To minimize these impacts, an organization should always deploy at least two Domain Controllers per domain across different hosts or sites so authentication continues if one server fails. Administrators should also set up a monitoring system with alerts to detect immediately when a FSMO role holder goes offline, and schedule regular System State backups to restore a failed server quickly. Finally, keeping clear documentation and a recovery procedure allows IT staff to safely transfer or seize FSMO roles to another healthy Domain Controller during an emergency.