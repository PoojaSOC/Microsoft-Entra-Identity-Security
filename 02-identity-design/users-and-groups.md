# Users and Groups

## 1. User Identity

Daniel Silva joins Contoso Professional Services as a Cybersecurity Analyst in the Security Operations team.

| Attribute | Details |
|---|---|
| Display Name | Daniel Silva |
| Department | Security Operations |
| Job Title | Cybersecurity Analyst |
| Office Location | Melbourne |
| Usage Location | Australia |
| Account Type | Member user |

## 2. Group Design

The following groups form the identity and access structure for Daniel's role.

| Group Name | Group Type | Purpose |
|---|---|---|
| SG-LIC-M365-E5-SOC | Security group | Microsoft 365 licence assignment |
| SG-CA-MFA-Required | Security group | Conditional Access policy targeting |
| M365-Security-Operations | Microsoft 365 group | Teams, SharePoint and collaboration access |
| SG-Security-ReadOnly-Access | Role-assignable security group, where supported | Controlled read-only security access |

## 3. Access Management Approach
Groups are used to organise access based on Daniel's job responsibilities within the Security Operations team. Each group has a specific purpose, such as managing licence access, targeting users for security policies, providing collaboration access or supporting read-only security permissions.

Using groups instead of managing every permission individually makes access easier to control and maintain. It also helps the organisation apply consistent permissions, review group membership regularly and remove access when an employee changes roles or leaves the organisation.

This approach supports the principle of least privilege by ensuring that users receive only the access needed to perform their work.

The group design described in this document provides the foundation for the implementation. Actual configuration, group membership and access-testing results are documented in their respective project sections.
