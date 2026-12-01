# Implementation Summary – Daniel Silva
## Project Overview

| Detail | Information |
|---|---|
| Organisation | Contoso Professional Services |
| Platform | Microsoft Entra ID and Microsoft 365 |
| Scenario | New Employee Onboarding |
| Test Identity | Daniel Silva |
| Job Title | Cybersecurity Analyst |
| Department | Security Operations |
| Office Location | Melbourne |
| Environment | Authorised Microsoft 365 lab |

The purpose of this project was to onboard a new Cybersecurity Analyst into the Security Operations team.

The implementation demonstrates identity provisioning, group design, group-based licence assignment, Conditional Access evaluation, least-privilege role assignment and SharePoint collaboration.

All activities were completed in an authorised Microsoft 365 lab environment using fictional test identities.

---

# Phase 1 – Employee Identity Provisioning
## 1. Business Requirement

Contoso Professional Services required a centrally managed identity for Daniel Silva, a new Cybersecurity Analyst joining the Security Operations team.

The account needed the correct business attributes and an appropriate standard-user identity without unnecessary administrative permissions.

## 2. Platform and Navigation

**Platform:** Microsoft Entra Admin Center

**Navigation:**

`Microsoft Entra Admin Center → Identity → Users → All users`

## 3. Implementation Steps

1. Open Microsoft Entra Admin Center.
2. Navigate to **Identity**.
3. Select **Users**.
4. Open **All users**.
5. Select **New user**.
6. Choose **Create new user**.
7. Enter Daniel Silva's display name and username.
8. Configure the required business attributes.
9. Set the user type to **Member**.
10. Review the configuration and create the account.

## 4. User Configuration

| Attribute | Configuration |
|---|---|
| Display name | Daniel Silva |
| Department | Security Operations |
| Job title | Cybersecurity Analyst |
| Office location | Melbourne |
| Usage location | Australia |
| User type | Member |

## 5. Security Considerations

- Use a fictional test identity.
- Avoid unnecessary administrative permissions.
- Use groups to manage access where supported.
- Do not publish temporary passwords or credentials.
- Review the first-sign-in password-change requirement.

## 6. Validation

The user creation screenshot provides evidence that Daniel Silva's test identity was created.

The screenshot supports the account creation activity. Account status and the first-sign-in password-change setting should only be reported as verified if separately confirmed in the lab.

## 7. Implementation Evidence

**Evidence 1 – Daniel Silva user creation**

![Daniel Silva user creation](../screenshots-sanitised/03-Daniel-Silva-Created.png)

[Open Daniel Silva user creation screenshot](../screenshots-sanitised/03-Daniel-Silva-Created.png)

---

# Phase 2 – Security and Microsoft 365 Group Creation

## 1. Business Requirement

The organisation wanted to manage Daniel's access through clearly named groups rather than relying on repeated individual assignments.

Different groups were designed for licensing, Conditional Access targeting, collaboration and read-only security access.

## 2. Platform and Navigation

**Platform:** Microsoft Entra Admin Center

**Navigation:**

`Microsoft Entra Admin Center → Identity → Groups → All groups`

## 3. Groups Created

The following groups were created for the onboarding scenario.

| Group Name | Group Type | Purpose |
|---|---|---|
| SG-LIC-M365-E5-SOC | Security | Microsoft 365 licence assignment |
| SG-CA-MFA-Required | Security | Conditional Access MFA targeting |
| M365-Security-Operations | Microsoft 365 | Teams, SharePoint and collaboration |
| SG-Security-ReadOnly-Access | Security | Read-only security access design |

## 4. Implementation Steps

1. Open Microsoft Entra Admin Center.
2. Navigate to **Identity**.
3. Select **Groups**.
4. Open **All groups**.
5. Select **New group**.
6. Choose the appropriate group type.
7. Enter the group name.
8. Configure the group description where required.
9. Review the settings.
10. Create the group.
11. Repeat the process for the remaining groups.

## 5. Security Design Decisions

Each group has a separate purpose.

- The licensing group manages the intended licence entitlement.
- The Conditional Access group provides a specific policy-targeting method.
- The Microsoft 365 group supports collaboration resources.
- The read-only security group represents a controlled access design.

Separating these responsibilities makes access easier to understand, review and manage.

## 6. Validation

The group creation screenshots provide evidence that the four groups were created in the lab.

Group creation alone does not prove that every permission or entitlement is working. Membership and effective access are documented separately where evidence is available.

## 7. Implementation Evidence

**Evidence 2 – Licensing security group**

![Licensing group creation](../screenshots-sanitised/04-SG-LIC-M365-E5-SOC-Group-Creation.png)

**Evidence 3 – Conditional Access security group**

![Conditional Access group creation](../screenshots-sanitised/05-SG-CA-MFA-Required-Group-Creation.png)

**Evidence 4 – Security Operations Microsoft 365 group**

![Security Operations group creation](../screenshots-sanitised/06-M365-Security-Operations-Group-Creation.png)

**Evidence 5 – Read-only security group**

![Read-only security group creation](../screenshots-sanitised/07-SG-Security-ReadOnly-Access-Group-Creation.png)

---

# Phase 3 – Microsoft 365 Group-Based Licence Assignment

## 1. Business Requirement

Daniel required Microsoft 365 services to perform his work in the Security Operations team.

The intended design was to assign the available Microsoft 365 licence through the licensing security group.

## 2. Platform and Navigation

**Platform:** Microsoft 365 Admin Center and Microsoft Entra Admin Center

**Navigation:**

`Microsoft Entra Admin Center → Identity → Groups → All groups`

Then:

`SG-LIC-M365-E5-SOC → Licences`

## 3. Implementation Steps

1. Review the available Microsoft 365 licences in the tenant.
2. Open Microsoft Entra Admin Center.
3. Navigate to **Identity → Groups → All groups**.
4. Open `SG-LIC-M365-E5-SOC`.
5. Open the group's licence settings.
6. Select the available Microsoft 365 licence.
7. Review the enabled service plans.
8. Save the licence assignment.
9. Check the assignment status.
10. Open Daniel Silva's user account.
11. Review the licence status to confirm whether it was inherited through group membership.

## 4. Troubleshooting

During the lab, the group-based licence assignment process displayed assignment and processing information.

The licensing status and errors were reviewed. The available licence was subsequently assigned through the licensing group, and Daniel's inherited licence status was checked.

## 5. Validation

The inherited licence screenshot provides evidence that Daniel received the Microsoft 365 licence through the group-based assignment workflow.

The licensing error-check screenshot also records the troubleshooting process.

## 6. Implementation Evidence

**Evidence 6 – Available Microsoft 365 licences**

![Microsoft licence overview](../screenshots-sanitised/02-Microsoft-Licence-Overview.png)

**Evidence 7 – Group licence assignment**

![Group licence assignment](../screenshots-sanitised/09-M365-E5-Group-Licence-Assignment-Queued.png)

**Evidence 8 – Licence error review**

![Microsoft licensing errors check](../screenshots-sanitised/10-M365-Licensing-Errors-Check.png)

**Evidence 9 – Daniel's inherited licence**

![Daniel inherited licence](../screenshots-sanitised/11-Daniel-Silva-Inherited-Licence.png)

---

# Phase 4 – MFA and Conditional Access Evaluation

## 1. Business Requirement

The organisation wanted to protect Security Operations users by using Conditional Access to target the appropriate group and require multifactor authentication.

The policy needed to be tested safely before enforcement.

## 2. Platform and Navigation

**Platform:** Microsoft Entra Admin Center

**Navigation:**

`Microsoft Entra Admin Center → Protection → Conditional Access → Policies`

## 3. Implementation Steps

1. Open Microsoft Entra Admin Center.
2. Navigate to **Protection**.
3. Select **Conditional Access**.
4. Open **Policies**.
5. Create or open the MFA policy configured for the lab.
6. Select the intended users or groups.
7. Add `SG-CA-MFA-Required` as the target group.
8. Configure the intended target resources.
9. Select the grant control to require multifactor authentication.
10. Review exclusions and other policy settings.
11. Keep the policy in **Report-only** mode during initial testing.
12. Use the **What If** tool to evaluate the policy for Daniel.
13. Review the report-only sign-in results.

## 4. Security Considerations

Conditional Access policies can affect administrator access if configured incorrectly.

For this reason, report-only mode was used for evaluation before considering enforcement.

The lab evidence does not establish that a separate emergency access account was configured and excluded. This remains an important production safety requirement.

## 5. Validation

The Conditional Access What If test provides evidence of policy evaluation for Daniel Silva.

The report-only sign-in log provides evidence of Conditional Access evaluation in the sign-in records. As the policy was configured in Report-only mode, it was not enforcing the MFA requirement.

### MFA Registration and Sign-in Validation

Daniel Silva's authentication methods were reviewed in Microsoft Entra ID. Microsoft Authenticator was listed as a usable authentication method and the default sign-in method.

Daniel's sign-in was also reviewed to validate MFA authentication. 
**Supporting Evidence:**

![Daniel's MFA Methods](../screenshots-sanitised/27-Daniel-MFA-Methods.png)

![Conditional Access MFA Policy](../screenshots-sanitised/28-Conditional-Access-Validation.png)

## 6. Implementation Evidence

**Evidence 10 – Conditional Access What If test**

![Conditional Access What If test](../screenshots-sanitised/13-Conditional-Access-What-If-Test-Passed.png)

**Evidence 11 – Report-only sign-in log**

![Conditional Access report-only sign-in log](../screenshots-sanitised/14-Report-Only-Sign-In-Log.png)

![Daniel Silva sign-in logs](../screenshots-sanitised/28A-Daniel-Sign-In-Logs-Overview.png)
---

# Phase 5 – Read-Only Security Role Assignment

## 1. Business Requirement

Daniel works in Security Operations and requires visibility into security information and dashboards.

He does not require broad administrative permissions or the ability to change tenant-wide security settings.

## 2. Platform and Navigation

**Platform:** Microsoft Entra Admin Center

**Navigation:**

`Microsoft Entra Admin Center → Identity → Roles & admins`

## 3. Role Selection

The Security Reader role was selected for the read-only security access requirement.

| Role | Purpose |
|---|---|
| Security Reader | View security-related information |
| Reports Reader | View reports where suitable |
| Global Administrator | Not required for Daniel |

## 4. Implementation Steps

1. Open Microsoft Entra Admin Center.
2. Navigate to **Identity**.
3. Select **Roles & admins**.
4. Search for **Security Reader**.
5. Open the role.
6. Review the role description and permissions.
7. Open the assignment option.
8. Select the intended test identity or assignment method used in the lab.
9. Review the assignment.
10. Complete the assignment.
11. Review Daniel's administrative role status.

## 5. Least-Privilege Decision

Security Reader provides a more appropriate level of access for a security analyst who needs visibility rather than administrative control.

Daniel was not intended to receive Global Administrator permissions.

## 6. Validation

The role assignment screenshot provides evidence of the Security Reader assignment.

The administrative role status screenshot provides evidence used to review Daniel's administrative role access.

A successful read-only action and a denied modification action should be recorded separately if those tests are completed.

## 7. Implementation Evidence

**Evidence 12 – Security Reader role assignment**

![Security Reader role assignment](../screenshots-sanitised/08-Security-Reader-Role-Assignment.png)

**Evidence 13 – Daniel's administrative role status**

![Daniel administrative role status](../screenshots-sanitised/21-Daniel-Security-Reader-No-Admin-Roles.png)

---

# Phase 6 – SharePoint Security Operations Collaboration

## 1. Business Requirement

Daniel needed access to the Security Operations collaboration area to work with team documents.

The intended design was to provide access through the `M365-Security-Operations` Microsoft 365 group.

## 2. Platform and Navigation

**Platform:** SharePoint Online

**Navigation:**

`Microsoft 365 Admin Center → SharePoint`

The Security Operations site was then accessed through SharePoint.

## 3. Implementation Steps

1. Open the SharePoint environment.
2. Open the Security Operations team site.
3. Review the site and its existing permissions.
4. Open the site membership settings.
5. Review the Microsoft 365 group associated with the site.
6. Verify the intended member group.
7. Confirm Daniel's membership where supported by the lab.
8. Sign in or access the site using the test identity.
9. Open the relevant document library.
10. Upload a test document.
11. Reopen the document to check access.

## 4. Access Design

| Access Level | Intended Responsibility |
|---|---|
| Site Owners | Site administration |
| Site Members | Team collaboration and document editing |
| Site Visitors | Read-only access where required |
| External Users | Not intended for this lab scenario |

Daniel's intended access was as a team member, not as a site administrator.

## 5. Validation

The available screenshots provide evidence of:

- The Security Operations SharePoint site.
- Daniel's document upload.
- Daniel's document access.
- The site member group verification.

These screenshots support the collaboration activity and the membership review.

They do not, by themselves, prove that every site-owner or external-sharing restriction was tested.

## 6. Implementation Evidence

**This screenshot shows the Security Operations SharePoint team site, including its navigation and document library, which supports the team's collaboration activities**

![Security Operations SharePoint site](../screenshots-sanitised/5-Security-Operations-SharePoint-Site.png)

This screenshot confirms that Daniel Silva is listed as a member of the M365-Security-Operations group.
**Evidence 15 – Daniel's document upload**

![Daniel SharePoint document upload](../screenshots-sanitised/17-Daniel-SharePoint-Document-Upload.png)

**Evidence 16 – Daniel's document access**

![Daniel SharePoint document access](../screenshots-sanitised/18-Daniel-SharePoint-Document-Access.png)

**Evidence 17 – SharePoint site member group verification**

![SharePoint site member group verification](../screenshots-sanitised/19-SharePoint-Site-Member-Group-Verification.png)

---
# Phase 7 – OneDrive Access and Sharing

## 1. Business Requirement

The onboarding scenario required Daniel to have access to OneDrive for business file storage and controlled internal sharing.

The security objective was to allow approved internal sharing while restricting anonymous and unapproved external access.

## 2. Security Configuration

| Setting | Configuration |
|---|---|
| OneDrive provisioning | Daniel's OneDrive was provisioned |
| Internal sharing | Allowed using specific people |
| External sharing | Restricted at the organisation level |
| Anonymous links | Restricted |
| Default sharing link | Specific people |
| Default permission | Can view |

## 3. Implementation and Evidence

### 3.1 OneDrive Sharing Configuration

The organisation-level sharing settings were reviewed. OneDrive sharing was restricted to people within the organisation. The default file and folder link setting was configured for specific people, with view permission.

**Evidence:**

![OneDrive Sharing Configuration](../screenshots-sanitised/22-OneDrive-Sharing-Configuration.png)

### 3.2 Daniel's OneDrive Provisioning

Daniel's OneDrive environment was provisioned and made available for business file storage.

**Evidence:**

![Daniel OneDrive Provisioned](../screenshots-sanitised/23-Daniel-OneDrive-Provisioned.png)

### 3.3 Internal Sharing Test

An internal sharing test was performed using the test document `OneDrive-Internal-Sharing-Test.docx`. The sharing option was set to specific people, with view permission. MOD Administrator was invited to view the document.

**Evidence:**

![OneDrive Internal Sharing Test](../screenshots-sanitised/24-OneDrive-Internal-Sharing-Test.png)

### 3.4 Anonymous Sharing Restrictions

The organisation-level OneDrive sharing settings showed restrictions on anonymous sharing. The evidence supports the configured restriction.

**Evidence:**

![OneDrive Anonymous Sharing Blocked](../screenshots-sanitised/25-OneDrive-Anonymous-Sharing-Blocked.png)

## 4. Validation Outcome

The OneDrive provisioning, internal sharing configuration and sharing restrictions were reviewed using the available lab evidence.

The screenshots demonstrate that Daniel's OneDrive was provisioned, specific-people sharing was used for the test document, and anonymous sharing was restricted by the organisation-level configuration.

## 5. Security Outcome

This phase demonstrates how OneDrive can support business file storage while applying controlled sharing permissions. Using specific-people links, view permissions and organisation-level sharing restrictions helps reduce the risk of unauthorised access to company information.
## 6. Conclusion

This project demonstrates a practical employee onboarding workflow using Microsoft Entra ID and Microsoft 365 in an authorised lab environment.
It shows how identity creation, group design, licence assignment, Conditional Access evaluation, role selection and SharePoint collaboration contribute to identity and access management.
The project also highlights the importance of validating effective access rather than relying only on configuration screenshots.

