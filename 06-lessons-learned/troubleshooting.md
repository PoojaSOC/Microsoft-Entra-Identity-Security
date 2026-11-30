**Troubleshooting and Technical Issues**

During the Microsoft Entra ID and Microsoft 365 lab activities, I encountered several technical issues. I investigated these issues, tested available options and identified the causes or limitations where possible.

**Group-Based Licensing Issue**

Issue: I encountered limitations when configuring group-based licence assignments in the lab environment.

Troubleshooting:

Checked the security group membership.

Reviewed the licence assignment configuration.

Checked the test user's assigned licences.

Verified the licence inherited through group membership.

Outcome: I successfully added the test user to the relevant licensing group and verified the licence assignment.

**Conditional Access Policy Evaluation**

Issue: The Conditional Access policy appeared as "Not Applied" when reviewing sign-in activity.

Troubleshooting:

Reviewed the Conditional Access policy configuration.

Checked the selected users and conditions.

Reviewed the policy evaluation results.

Confirmed that the policy was configured in Report-only mode.

Outcome: I understood that Report-only mode evaluates the expected policy impact without enforcing the policy during sign-in.

**Microsoft Defender XDR Loading Issue**

Issue: Microsoft Defender XDR remained on the initial loading screen while preparing the environment and connecting data sources. The loading continued for more than one hour.

Troubleshooting:

Waited for the environment to finish loading.

Checked whether the Defender XDR portal became accessible.

Compared the behaviour with another lab environment where Defender XDR worked successfully.

Outcome: The issue appeared to be specific to the lab environment. A confirmed resolution was not established during this lab activity.

**Evidence:** `36-Microsoft-Defender-XDR-Initial-Loading.png`

![Microsoft Defender XDR Initial Loading](../screenshots-sanitised/36-Microsoft-Defender-XDR-Initial-Loading.png)

**Key Learning**
These troubleshooting experiences improved my ability to investigate authentication problems, check licence assignments, review Conditional Access results and identify environment-related issues. They also reinforced the importance of checking configurations and verifying outcomes rather than assuming that a setting is working.
