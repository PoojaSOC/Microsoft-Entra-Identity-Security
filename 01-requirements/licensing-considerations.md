Licensing Considerations
Purpose
This project uses Microsoft Entra ID and Microsoft 365 to set up a new employee account and manage access to the services needed for the role.
Services Used
The lab required access to the following services:
Microsoft Entra ID,Microsoft 365 admin centre,Microsoft Teams,SharePoint Online,OneDrive for Business,Exchange Online
Conditional Access policies, based on the features available in the lab tenant.
Assigning Microsoft 365 licences through security groups
Licence Assignment
Instead of assigning a licence directly to each user, I used a security group to manage licence assignment.
For example:Security Group(SG-LIC-M365-E5-SOC)
Purpose(Assigns the Microsoft 365 licence)Using a group makes it easier to manage licences when new employees join or leave the team.

Microsoft 365 Licensing Assessment
Environment: Contoso Electronics lab tenant
Subscriptions identified: Microsoft 365 E5 (no Teams): Initially 20/20 licences assigned.
                          Microsoft Teams Enterprise: 18/20 licences assigned.
Licensing issue:
Initially, there were no free Microsoft 365 E5 licences available for Daniel's account.
Action taken:
I removed the E5 licence from an existing test user to make one licence available. I then added Daniel to the SG-LIC-M365-E5-SOC security group to assign the licence through group-based licensing.
I then added Daniel to the SG-LIC-M365-E5-SOC security group to assign the licence through group-based licensing
Verification:
Daniel's Microsoft 365 E5 licence was successfully assigned. The assignment showed as inherited from the security group, with no licensing errors.

Outcome:
The licensing issue was resolved, and Daniel received the required Microsoft 365 E5 licence for the lab activities.
### Licence Availability Evidence

The screenshot below shows the licence usage in the lab tenant before the licence was reassigned to Daniel.

![Microsoft 365 Licence Overview](../screenshots-sanitised/02-Microsoft-Licence-Overview(1).webp)

![Daniel's inherited licence assignment](../screenshots-sanitised/your-image-filename.png)
