# Security and Safety Controls

## 1. Lab Safety

- I completed all project activities in an authorised Microsoft 365 lab environment.
- I used fictional test accounts instead of real employee details.
- I made changes only using the administrative access provided for the lab.
- Emergency access account configuration was not completed as part of this lab. This remains a security consideration for a production environment.

## 2. Data Protection

- I have not included any passwords, temporary passwords or recovery codes in my documentation.
- I removed sensitive details such as tenant IDs, object IDs and email addresses from the evidence.
- I checked and sanitised screenshots before adding them to GitHub.

## 3. Implementation Approach

- I considered the level of access each user needed before assigning permissions.
- I tested Conditional Access policies in Report-only mode before considering enforcement.
- I recorded any lab limitations instead of claiming that features were configured when they were not.

## 4. Evidence

### Administrative Access – Global Administrator

This screenshot shows the Global Administrator role assigned to the MOD Administrator account. The role is eligible, meaning it can be activated when required. I used the administrative access provided in the lab to complete the configuration activities.

![Global Administrator Eligible Assignment](../screenshots-sanitised/02-MOD-Administrator-Global-Admin-Eligible-Assignment.png)
### Conditional Access – Report-only Mode

This screenshot shows the Conditional Access policy named CA-Require-MFA-SOC-Users. The policy was configured in Report-only mode to review its potential impact without enforcing it. It requires multifactor authentication for the targeted group.

![Conditional Access Report-only Policy](../screenshots-sanitised/28-Conditional-Access-Validation.png)
