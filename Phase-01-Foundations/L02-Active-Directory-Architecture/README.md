# L02 – Active Directory Architecture and Foundations

## Overview

This lesson explores the architecture and core components of Active Directory Domain Services (AD DS). It covers domains, Organizational Units (OUs), directory objects, attributes, computer accounts, security groups and group membership.

Practical exercises were performed in a personal Active Directory lab using Windows Server 2022 and Windows 10.

## Lab Environment

| Component | Details |
|---|---|
| Domain | `alphatest.com` |
| Domain Controller | `WIN-ESKCASCKBM8` |
| Server OS | Windows Server 2022 |
| Domain Client | `JOHN-PC` |
| Client OS | Windows 10 Pro |
| Management Tool | Active Directory Users and Computers (ADUC) |
| PowerShell | Active Directory module |

## 1. Active Directory Architecture

Topics covered:

- Domain Controllers and AD DS
- Domains, trees and forests
- Organizational Units
- Active Directory objects
- Distinguished Names (DN)
- Attributes and schema
- Default AD containers

### Default Containers Observed

The following default containers were visible in ADUC:

- Builtin
- Computers
- ForeignSecurityPrincipals
- Managed Service Accounts
- Users

**Key learning:** Builtin and Users are containers, not Organizational Units. Unlike OUs, containers cannot have Group Policy Objects directly linked to them.

## 2. Organizational Unit Practical

Created a test OU in the `alphatest.com` domain.

**OU name:** `L02-Test-OU`

**Description:** Test OU created for Active Directory L02 practical exercises.

Verified its Distinguished Name using PowerShell:

```powershell
Get-ADOrganizationalUnit -Filter 'Name -eq "L02-Test-OU"' |
Select-Object Name, DistinguishedName
```

**Observed output:**

```text
Name        DistinguishedName
L02-Test-OU OU=L02-Test-OU,DC=alphatest,DC=com
```

This confirmed the OU's location in the domain.

## 3. User Account Enumeration

Inspected the `johnsmith` account using Active Directory Users and Computers and PowerShell.

Command:

```powershell
Get-ADUser johnsmith -Properties * |
Select-Object Name, SamAccountName, UserPrincipalName, DisplayName, Department, Description
```

**Observed results:**

| Attribute | Value |
|---|---|
| Name | johnsmith |
| SamAccountName | johnsmith |
| UserPrincipalName | johnsmith@alphatest.com |
| DisplayName | johnsmith |
| Department | Empty |
| Description | Empty |

**Key learning:** Active Directory stores user information in attributes. Optional attributes such as Department and Description may be empty.

## 4. Computer Account Enumeration

Command:

```powershell
Get-ADComputer -Filter * |
Select-Object Name, SamAccountName, DistinguishedName
```

**Observed computer accounts:**

| Computer | SamAccountName | AD location |
|---|---|---|
| WIN-ESKCASCKBM8 | WIN-ESKCASCKBM8$ | Domain Controllers OU |
| JOHN-PC | JOHN-PC$ | Computers container |

**Key learning:** Computer accounts have identities in Active Directory. Their traditional `sAMAccountName` normally ends with `$`.

The output also demonstrated the difference between an OU and a container:

- `OU=Domain Controllers` identifies an Organizational Unit.
- `CN=Computers` identifies a container.

## 5. Security Group Enumeration

Command:

```powershell
Get-ADGroup -Filter * |
Select-Object Name, GroupCategory, GroupScope
```

The output contained security groups with three scopes:

- Global
- Domain Local
- Universal

Examples observed:

| Group | Category | Scope |
|---|---|---|
| Domain Admins | Security | Global |
| Domain Users | Security | Global |
| Administrators | Security | DomainLocal |
| Backup Operators | Security | DomainLocal |
| Schema Admins | Security | Universal |
| Enterprise Admins | Security | Universal |

**Key learning:** Security groups can be used to assign permissions. Group scope determines membership and where permissions can be assigned.

## 6. Group Membership Investigation

### Domain Admins

Command:

```powershell
Get-ADGroupMember "Domain Admins" |
Select-Object Name, SamAccountName, ObjectClass
```

**Observed direct member:**

```text
Administrator
```

The result was also checked in ADUC under the Domain Admins group's Members tab.

### Domain Users

Command:

```powershell
Get-ADGroupMember "Domain Users" |
Select-Object Name, SamAccountName, ObjectClass
```

**Observed direct members:**

- Administrator
- krbtgt
- wick
- johnsmith
- david

### johnsmith Group Membership

Command:

```powershell
Get-ADPrincipalGroupMembership johnsmith |
Select-Object Name, GroupCategory, GroupScope
```

**Observed result:**

| Group | Category | Scope |
|---|---|---|
| Domain Users | Security | Global |

These commands provided evidence of the group memberships returned by the queries. They do not establish every effective permission or possible nested-group relationship.

## 7. Security Concepts Learned

### Principle of Least Privilege

Users should receive only the permissions required to perform their responsibilities.

Ordinary employees generally need standard domain access, while Domain Admin privileges should be restricted to authorized administrators.

### Red Team Perspective

- Identify domain users, computers and groups.
- Examine privileged group membership.
- Understand account relationships and directory structure.
- Identify potential security weaknesses during authorized assessments.

### Blue Team Perspective

- Review privileged group membership.
- Monitor changes to sensitive groups.
- Protect privileged accounts.
- Apply least privilege.
- Investigate unexpected account or group changes.

## 8. Lesson Progress

- [x] Understand Active Directory architecture.
- [x] Learn domains, trees, forests and OUs.
- [x] Understand AD objects, attributes and schema.
- [x] Identify default AD containers.
- [x] Create and inspect a test OU.
- [x] Verify a Distinguished Name using PowerShell.
- [x] Inspect user attributes.
- [x] Enumerate computer accounts.
- [x] Enumerate security groups and scopes.
- [x] Inspect group membership.
- [x] Understand the Principle of Least Privilege.

## Conclusion

This lesson provided practical experience exploring Active Directory architecture and directory objects. Using ADUC and PowerShell, I inspected user accounts, computer accounts, Organizational Units and security groups in my own lab.

These fundamentals provide the foundation for studying Active Directory authentication, enumeration, security assessments and defensive monitoring in future lessons.

**Status:** GitHub documentation draft – pending commit and final lesson assessment.
