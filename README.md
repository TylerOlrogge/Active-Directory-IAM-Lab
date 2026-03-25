# Active Directory IAM Lab

## Overview
This lab simulates Identity and Access Management (IAM) operations in a Windows Active Directory environment. The objective was to implement role-based access control (RBAC), manage user lifecycle processes, and enforce least privilege access to organizational resources.

## Objectives
- Create and manage Active Directory users and groups  
- Implement role-based access control (RBAC)  
- Simulate user lifecycle (provisioning, role changes, deprovisioning)  
- Assign and validate permissions to shared resources  
- Apply least privilege principles  

## Environment Setup
- Windows Server (Active Directory Domain Services)  
- Domain: lab.local  
- Tools: Active Directory Users and Computers (ADUC)  
- Client Machine: Windows 10  

## Key Concepts
- **Identity and Access Management (IAM):** Framework for managing digital identities and controlling access to resources  
- **Role-Based Access Control (RBAC):** Assigning permissions based on job roles rather than individual users  
- **Least Privilege:** Granting users only the minimum access required to perform their tasks  
- **User Lifecycle Management:** Managing user provisioning, modification, and deprovisioning  

## Lab Walkthrough

### User Provisioning
- Created Organizational Units (OUs) for departments (HR, IT, Finance)  
- Created user accounts and assigned them to appropriate groups  
- Configured initial login credentials and enforced password policies  

### RBAC Implementation
- Created security groups based on job roles  
- Assigned NTFS permissions to shared folders  
- Added users to role-based groups instead of assigning direct permissions  

### Access Validation
- Logged in as different users to verify access levels  
- Confirmed permissions aligned with assigned roles  
- Identified and corrected over-permissioned access  

### Deprovisioning
- Disabled user accounts to simulate employee offboarding  
- Removed group memberships  
- Simulated account termination procedures  

## Security Considerations
- Over-permissioned accounts increase risk of unauthorized access and lateral movement  
- Failure to properly deprovision users can result in orphaned accounts  
- Group-based access control improves scalability and auditability  
- Misconfigured permissions can expose sensitive data  

## Results / Findings
This lab demonstrated how RBAC simplifies access management and reduces security risks. Enforcing least privilege ensured users only accessed necessary resources, while lifecycle management highlighted the importance of timely deprovisioning.

## Skills Demonstrated
- Active Directory Administration  
- Identity and Access Management (IAM)  
- Role-Based Access Control (RBAC)  
- User Provisioning & Deprovisioning  
- Access Control & Permission Management  
- Security Best Practices (Least Privilege)  
