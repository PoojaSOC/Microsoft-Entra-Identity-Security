# Implementation Outcome and Validation Summary

## 1. Project Overview

This document summarises the implementation outcomes and validation activities completed for the New Employee Onboarding scenario.

The project used Microsoft Entra ID and Microsoft 365 in an authorised lab environment to demonstrate identity provisioning, group-based access, licence assignment, Conditional Access evaluation, least-privilege role assignment and collaboration access.

The test identity was Daniel Silva, a fictional Cybersecurity Analyst in the Security Operations team.

## 2. Implementation Outcomes

The following activities were completed during the lab:

| Area | Implementation Outcome |
|---|---|
| Employee identity | Daniel Silva's test identity was created in Microsoft Entra ID |
| Security and Microsoft 365 groups | Four groups were created for licensing, Conditional Access targeting, collaboration and read-only security access |
| Group-based licensing | Microsoft 365 licence was assigned through the licensing security group |
| MFA registration | Microsoft Authenticator was registered as Daniel's authentication method |
| Conditional Access | MFA policy was configured and evaluated using What If and Report-only mode |
| Security role | Security Reader was assigned for the read-only security access requirement |
| SharePoint | Security Operations collaboration site was created and reviewed |
| SharePoint access | Daniel's document upload and access were tested |
| OneDrive | Daniel's OneDrive was provisioned and internal sharing was tested |
| Sharing restrictions | Anonymous sharing restrictions were reviewed using the organisation-level configuration |

## 3. Evidence-Based Validation Summary

The following table records the validation results and the available supporting evidence.

| Validation Area | Evidence | Outcome |
|---|---|---|
| Employee identity | `03-Daniel-Silva-Created.png` | Created |
| Group creation | Four group creation screenshots | Completed |
| Group-based licensing | `11-Daniel-Silva-Inherited-Licence.png`, `29-Daniel-Inherited-Licence-Verification.png` | Inherited licence verified |
| MFA registration | `27-Daniel-MFA-Methods.png` | Microsoft Authenticator registration verified |
| MFA sign-in | `28A-Daniel-Sign-In-Logs-Overview.png` and lab sign-in validation | Successful MFA sign-in confirmed |
| Conditional Access evaluation | `13-Conditional-Access-What-If-Test-Passed.png`, `14-Report-Only-Sign-In-Log.png`, `28-Conditional-Access-Validation.png` | Evaluated in Report-only mode |
| Security Reader assignment | `08-Security-Reader-Role-Assignment.png` | Assignment evidenced |
| Administrative role review | `21-Daniel-Security-Reader-No-Admin-Roles.png` | Administrative role status reviewed |
| SharePoint site | `5-Security-Operations-SharePoint-Site.png` | Site available |
| SharePoint collaboration | `17-Daniel-SharePoint-Document-Upload.png`, `18-Daniel-SharePoint-Document-Access.png` | Upload and document access evidenced |
| SharePoint membership | `19-SharePoint-Site-Member-Group-Verification.png` | Membership reviewed |
| OneDrive provisioning | `23-Daniel-OneDrive-Provisioned.png` | Provisioning evidenced |
| OneDrive sharing configuration | `22-OneDrive-Sharing-Configuration.png` | Sharing configuration reviewed |
| OneDrive internal sharing | `24-OneDrive-Internal-Sharing-Test.png` | Internal sharing test evidenced |
| Anonymous sharing restrictions | `25-OneDrive-Anonymous-Sharing-Blocked.png` | Restriction evidenced in organisation-level configuration |

### 3.1 MFA and Conditional Access Result

Daniel's Microsoft Authenticator registration was reviewed in Microsoft Entra ID. Daniel also successfully completed an MFA challenge during sign-in.

The Conditional Access policy `CA-Require-MFA-SOC-Users` remained in Report-only mode during the lab.

This distinction is important:

- MFA registration and successful MFA authentication were validated separately.
- Conditional Access was evaluated using What If and report-only sign-in evidence.
- Report-only mode does not enforce the MFA requirement.

Therefore, the successful MFA sign-in must not be presented as proof that Conditional Access enforced MFA.

### 3.2 OneDrive Validation Result

Daniel's OneDrive was provisioned and the organisation-level sharing configuration was reviewed.

An internal sharing test was performed using a specific-people link with view permission. Anonymous sharing restrictions were also reviewed.

The available screenshots provide evidence of the provisioning, sharing configuration and internal sharing activity.

## 4. Security Decisions and Outcomes

### Centralised Identity Management

Microsoft Entra ID was used to create and manage Daniel's employee identity and related access.

### Group-Based Access Management

Separate groups were used for licensing, Conditional Access targeting, collaboration and read-only security access.

This design supports clearer access management and makes group membership easier to review.

### Least-Privilege Access

Security Reader was selected for the security visibility requirement rather than assigning broad administrative permissions to Daniel.

### Safe Conditional Access Testing

The MFA policy was evaluated using What If and Report-only mode. This allowed policy behaviour to be reviewed without enforcing the policy during the lab.

### Controlled Collaboration and File Sharing

SharePoint and OneDrive were used to demonstrate business collaboration with controlled access and sharing settings.

## 5. Lab Limitations and Further Work

The following items should be considered when interpreting the results:

1. Conditional Access remained in Report-only mode. Enforcement was not demonstrated.
2. An emergency access account was not created, and an emergency account exclusion was not configured or tested.
3. A successful denied administrative-action test should only be reported as complete when supported by specific negative-test evidence.
4. Production deployment would require additional review of policy scope, exclusions, monitoring and access governance.

## 6. Production Recommendations

For a production environment, the organisation should:

- Establish and securely monitor an emergency access account.
- Test Conditional Access policies in Report-only mode before enforcement.
- Review policy exclusions and test access outcomes before deployment.
- Review group membership and licence assignments regularly.
- Apply least-privilege roles based on actual job responsibilities.
- Restrict SharePoint and OneDrive sharing according to organisational requirements.
- Monitor sign-in logs, audit records and access changes.
- Remove unnecessary access promptly when employees change roles or leave the organisation.
- Perform regular access reviews to confirm that permissions remain appropriate.

## 7. Conclusion

This project demonstrates a practical employee onboarding workflow using Microsoft Entra ID and Microsoft 365 in an authorised lab environment.

The implementation covered identity creation, group-based access management, licence assignment, MFA registration and sign-in validation, Conditional Access evaluation, least-privilege role assignment, SharePoint collaboration and OneDrive sharing.

The project demonstrates the importance of validating effective access and recording evidence-based outcomes rather than relying only on configuration screenshots.

The results also identify areas requiring further testing before a similar design could be considered ready for production.
