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


## 4. Evidence – User and Group Design

### 4.1 Daniel Silva – User Creation

This screenshot confirms that Daniel Silva's account was created in Microsoft Entra ID and is listed as a Member user.

![Daniel Silva User Creation](../screenshots-sanitised/03-Daniel-Silva-Created.png)


### 4.2 Microsoft 365 Licence Group

This screenshot shows the security group created to manage Microsoft 365 licence assignment.

![Microsoft 365 Licence Group](../screenshots-sanitised/04-SG-LIC-M365-E5-SOC-Group-Creation.png)



### 4.3 Conditional Access Group

This screenshot shows the security group created to target users for the MFA Conditional Access policy.

![Conditional Access Group](../screenshots-sanitised/05-SG-CA-MFA-Required-Group-Creation.png)



### 4.4 Security Operations Group

This screenshot shows the Microsoft 365 group created to support Security Operations collaboration.

![Security Operations Group](../screenshots-sanitised/06-M365-Security-Operations-Group-Creation.png)



### 4.5 Read-Only Security Access Group

This screenshot shows the security group created to support controlled read-only security access.

![Read-Only Security Access Group](../screenshots-sanitised/07-SG-Security-ReadOnly-Access-Group-Creation.png)


## 5. Identity and Access Flow Diagram

The diagram below shows how Daniel Silva's account connects to groups, roles, permissions and Microsoft 365 resources.

![Identity and Access Flow Diagram](access-flow-diagram.png)

[View Access Flow Diagram](access-flow-diagram.png)
