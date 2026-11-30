Implementation Summary – Daniel Silva

Project Overview

Organisation: Contoso Professional Services
Platform: Microsoft Entra ID and Microsoft 365
Scenario: New Employee Onboarding
Test identity: Daniel Silva
Environment: Authorised Microsoft 365 lab environment

The purpose of this project was to onboard a new Cybersecurity Analyst into the Security Operations team. The implementation demonstrates identity provisioning, group-based access, licence management, Conditional Access evaluation, role assignment and SharePoint collaboration.

The work was completed in phases, with configuration evidence and validation results recorded throughout the project.

Phase 1 – Employee Identity Provisioning

1. Business Requirement

Contoso Professional Services required a centrally managed identity for Daniel Silva, a new Cybersecurity Analyst joining the Security Operations team.

The account needed the correct business attributes and an appropriate standard-user identity.

2. Platform and Navigation

Platform: Microsoft Entra Admin Center

Navigation used:

Microsoft Entra Admin Center → Identity → Users → All users

3. Implementation Steps

Open Microsoft Entra Admin Center.

Navigate to Identity.

Select Users and open All users.

Select New user and choose Create new user.

Enter the employee's display name and username.

Configure the required business attributes.

Set the user type to Member.

Review the account configuration and create the user.

4. User Configuration

Attribute

Configuration

Display name

Daniel Silva

Department

Security Operations

Job title

Cybersecurity Analyst

Office location

Melbourne

Usage location

Australia

User type

Member

5. Security Considerations

Use a fictional test identity.

Avoid unnecessary administrative privileges.

Apply group-based access in subsequent implementation phases.

Do not publish passwords or temporary credentials.

Review the first-sign-in password-change requirement.

6. Validation

The user creation screenshot provides evidence that Daniel Silva's account was created.

Additional checks should confirm the account status, business attributes and first-sign-in password-change setting before those items are reported as fully verified.

## 7. Implementation Evidence

**Evidence 1 – Daniel Silva user creation**

![Daniel Silva user creation](../screenshots-sanitised/03-Daniel-Silva-Created.png)

[Open Daniel Silva user creation screenshot](../screenshots-sanitised/03-Daniel-Silva-Created.png)

**Evidence explanation:** This screenshot supports the creation of Daniel Silva's test identity in the Microsoft Entra lab environment.

