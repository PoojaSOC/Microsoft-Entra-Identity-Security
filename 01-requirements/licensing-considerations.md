# Licensing Considerations

## 1. Purpose

This project uses Microsoft Entra ID and Microsoft 365 to set up a new employee account and provide access to the services needed for the role.

## 2. Services Used

The following services were used or considered during the lab:

- Microsoft Entra ID
- Microsoft 365 admin centre
- Microsoft Teams
- SharePoint Online
- OneDrive for Business
- Exchange Online
- Conditional Access policies
- Microsoft 365 licence assignment through security groups

## 3. Licence Assignment

Instead of assigning a licence directly to each user, I used a security group to manage licence assignment.

| Security Group | Purpose |
|---|---|
| SG-LIC-M365-E5-SOC | Assigns the Microsoft 365 E5 licence |

Using a group makes it easier to manage licences when new employees join or leave the team.

## 4. Microsoft 365 Licensing Assessment

**Environment:** Contoso Electronics lab tenant

**Subscriptions identified:**
- Microsoft 365 E5 (no Teams): Initially 20/20 licences assigned.
- Microsoft Teams Enterprise: 20/20 licences assigned.

### Licensing Issue

Initially, there were no free Microsoft 365 E5 licences available for Daniel's account.

### Action Taken

I removed the E5 licence from an existing test user to make one licence available.

I then added Daniel to the `SG-LIC-M365-E5-SOC` security group to assign the licence through group-based licensing.

### Verification

Daniel's Microsoft 365 E5 licence was successfully assigned through the security group. The assignment showed as **Inherited**, with no licensing errors.

### Outcome

The licensing issue was resolved, and Daniel received the required Microsoft 365 E5 licence for the lab activities.

## 5. Licence Availability Evidence

The screenshot below shows the licence usage in the lab tenant before the licence was reassigned to Daniel.

### Evidence 1: Microsoft 365 Licence Overview

![Microsoft 365 Licence Overview](../screenshots-sanitised/02-Microsoft-Licence-Overview.png)

### Evidence 2: Daniel's Inherited Licence Assignment
![Daniel's Inherited Licence](../screenshots-sanitised/11-Daniel-Silva-Inherited-Licence.png)
