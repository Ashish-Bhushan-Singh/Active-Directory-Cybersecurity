# L01 – Introduction to Active Directory

## Overview

This lesson introduces Microsoft Active Directory (AD) and explains its importance in enterprise environments.

The goal was to understand how organizations centrally manage users, computers, groups, and access to resources within a Windows domain.

## Topics Covered

- Introduction to Active Directory
- Domain Controllers
- Active Directory domains
- User and computer accounts
- Security groups
- Authentication vs Authorization
- Principle of Least Privilege
- Active Directory security risks

## Key Concepts Learned

| Concept | Description |
|---|---|
| Active Directory | Microsoft's directory service for centralized identity and resource management |
| Domain Controller | A server running Active Directory Domain Services |
| Domain | A logical administrative environment in Active Directory |
| User Account | Represents a user identity |
| Computer Account | Represents a domain-joined computer |
| Security Group | Helps manage permissions for multiple accounts |
| Authentication | Verifies who someone is |
| Authorization | Determines what someone can access |

## Practical Project – Enterprise AD Architecture

**Scenario:** ABC Technologies

Designed a conceptual Active Directory architecture for a fictional company.

The architecture includes:

- Domain: `abc.local`
- Domain Controller: `DC01`
- HR computer: `HR-PC01`
- Finance computer: `FIN-PC01`
- HR employee: John
- Finance employee: Sarah
- IT Administrator: IT Admin
- HR-GROUP
- FINANCE-GROUP
- DOMAIN ADMINS

The diagram demonstrates the relationship between domain infrastructure, users, computers, and security groups.
## Screenshots

![Active Directory Diagram](../../../screenshots/abc_technologies_ad_diagram.png)
## Security Concept – Principle of Least Privilege

Users should receive only the permissions necessary to perform their job responsibilities.

For example, an HR employee should not automatically receive administrative privileges over the entire domain.

## Security Perspective

An attacker who compromises an Active Directory account may gain access to resources permitted to that account.

Compromising a privileged account can create a much greater security risk, potentially leading to domain-wide compromise.

## Key Takeaways

- Active Directory provides centralized identity management.
- Domain Controllers play an important role in domain operations.
- Authentication and authorization are different security processes.
- Security groups simplify permission management.
- Excessive privileges can increase organizational security risks.

## Evidence

The architecture diagram will be added to this directory after final review.

## Learning Status

- [x] L01 theory
- [x] Knowledge checkpoint
- [x] Initial architecture diagram
- [ ] Final diagram review
- [ ] Evidence uploaded

**Note:** This project is a conceptual learning exercise. The architecture has not yet been deployed as a real Active Directory environment.
