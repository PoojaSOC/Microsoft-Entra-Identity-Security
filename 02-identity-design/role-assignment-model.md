# Role Assignment Model

## 1. Purpose of Role Assignment

The purpose of role assignment is to provide Daniel Silva with the security permissions required for his Cybersecurity Analyst responsibilities.

The access model follows the principle of least privilege. This means users should receive only the permissions they need to perform their work.

Daniel requires visibility of security information for monitoring and investigation activities. He does not require full administrative control over the Microsoft 365 tenant.

## 2. Role Selection

The following roles were considered for the Security Operations scenario.

| Role | Purpose | Assignment Decision |
|---|---|---|
| Security Reader | Provides read-only access to security-related information | Selected for the scenario |
| Reports Reader | Provides access to relevant reporting information | Additional role only if required |
| Global Administrator | Provides broad administrative control over the tenant | Not assigned to Daniel |

Security Reader was selected because it supports security visibility without giving Daniel unnecessary administrative permissions.

## 3. Role Assignment Approach

The identity design includes the security group:

`SG-Security-ReadOnly-Access`

The group is intended to support controlled read-only security access.

Using groups for access management can simplify administration, improve consistency and make access reviews easier.

Role assignment through a role-assignable security group can be used where supported by the Microsoft Entra configuration and lab environment.

The actual assignment method and scope should be confirmed against the lab configuration evidence.

## 4. Least Privilege Decision

The following access decisions were made for Daniel's account:

- Provide Security Reader access for security visibility.
- Avoid unnecessary administrative permissions.
- Do not assign Global Administrator to Daniel.
- Keep administrative activities separate from normal employee responsibilities.
- Review role assignments when job responsibilities change.

This approach reduces the risk of accidental or unauthorised changes to security settings.

## 5. Evidence – Role Assignment

### 5.1 Security Reader Role Assignment

This screenshot shows the Security Reader role assignment configured in the Microsoft Entra lab environment.

![Security Reader Role Assignment](../screenshots-sanitised/08-Security-Reader-Role-Assignment.png)

[View Security Reader Role Assignment Screenshot](../screenshots-sanitised/08-Security-Reader-Role-Assignment.png)

### 5.2 Daniel Silva – Administrative Role Verification

This screenshot shows Daniel Silva's role assignment information and provides evidence that Global Administrator privileges were not assigned to his account.

![Daniel Silva Role Verification](../screenshots-sanitised/21-Daniel-Security-Reader-No-Admin-Roles.png)

[View Daniel Silva Role Verification Screenshot](../screenshots-sanitised/21-Daniel-Security-Reader-No-Admin-Roles.png)

## 6. Verification

The role assignment screenshots provide evidence of the Security Reader role and Daniel Silva's administrative role status.

Further access testing, including read-only access and restricted administrative actions, will be documented in the validation section.
