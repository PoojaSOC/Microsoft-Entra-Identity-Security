# Challenges Faced

During the Microsoft Entra ID lab, I faced several practical challenges:

1. **Skillable Lab Environment:** Some lab attempts and the temporary tenant were lost, requiring a new lab instance.

2. **Group-Based Licensing:** The lab environment had limitations when configuring group-based licence assignments.

3. **Conditional Access:** The MFA policy was configured in Report-only mode, so it could be evaluated but not enforced.

4. **Evidence Collection:** Organising screenshots and documenting the correct evidence in GitHub required careful checking.

5. **Microsoft Authenticator Access and Skillable Lab Recovery:**

**Issue:** I accidentally deleted my lab administrator account from Microsoft Authenticator and could no longer complete MFA sign-in to the Skillable lab tenant.

![MFA Verification Failure](../screenshots-sanitised/mfa-verification-failure-after-account-deletion.png)

[View MFA Verification Failure Screenshot](../screenshots-sanitised/mfa-verification-failure-after-account-deletion.png)

**Troubleshooting Attempts:**
- Tried signing in using Authenticator notifications.
- Received error **50089**.
- Tried using the verification code option.
- Tried accessing Security Info, but it returned me to the MFA sign-in process.
- Tried alternative sign-in methods, but I could not regain access.

**Resolution:** I contacted Skillable support. They confirmed that my previous lab tenant had been removed and the lab instance cancelled. I was advised to launch a new lab instance.

**Learning:** Check available recovery methods before removing an authentication account. Keep administrator authentication methods secure and maintain a recovery option.

### Additional Security Learning: Emergency Access Account

I did not have a separate emergency access account configured in the lab. A properly configured and tested emergency administrator account, with an independent sign-in method, could have provided another way to access the tenant and recover the normal administrator account.

However, an emergency account would not necessarily have prevented Skillable from cancelling or removing the lab tenant.

**Key takeaway:** Organisations should plan and securely maintain emergency access accounts to reduce the risk of administrator lockout.
These challenges helped me improve my troubleshooting skills, understand Microsoft Entra ID limitations and document technical work more accurately.
