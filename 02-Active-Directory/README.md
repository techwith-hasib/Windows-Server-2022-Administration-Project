# Phase 2: Active Directory User and Group Management

## Project Overview
This phase demonstrates practical Active Directory administration using Windows Server 2022.

The objective was to create and organize employee accounts, manage department-based security groups, and verify group membership using PowerShell.

## Lab Environment
- Operating System: Windows Server 2022
- Domain Controller: LAB1
- Active Directory Domain: hasib.local
- Domain Services: Active Directory Domain Services (AD DS)

## Tasks Completed

### 1. Organizational Unit Management
Organized employee accounts into department-based Organizational Units (OUs).

### 2. User Account Management
Created and configured 15 fictional employee accounts across four departments.

| Department | User Accounts |
|---|---:|
| HR | 4 |
| IT | 5 |
| Management | 3 |
| Finance | 3 |
| **Total** | **15** |

Configured user properties, including Department and Job Title.

### 3. Security Group Management
Created four Global Security Groups:

- GG-HR
- GG-IT
- GG-Management
- GG-Finance

Assigned each employee to the appropriate department group.

### 4. PowerShell Administration
Used PowerShell and the Active Directory module to:

- Retrieve AD group membership.
- Verify expected and actual group members.
- Identify missing and unexpected group memberships.
- Export group membership information to CSV.

### 5. Verification Results

| Group | Expected Members | Result |
|---|---:|---|
| GG-HR | 4 | PASS |
| GG-IT | 5 | PASS |
| GG-Management | 3 | PASS |
| GG-Finance | 3 | PASS |

All 15 employee accounts were assigned to the correct groups.

## Evidence

- `Screenshots/01-AD-Organizational-Units.png`
- `Screenshots/02-AD-User-Accounts.png`
- `Screenshots/03-AD-Security-Groups.png`
- `Screenshots/04-PowerShell-Group-Verification.png`
- `AD-Group-Membership-Report.csv`

## Skills Demonstrated

- Active Directory User Administration
- Organizational Unit Management
- Global Security Group Management
- PowerShell Administration
- Group Membership Verification
- CSV Reporting

**Note:** This is a simulated lab environment using fictional employee accounts.
