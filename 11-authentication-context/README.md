# 11 - Authentication context

**What it is:**
CA controls access to whole apps at sign-in. CA can't see what the user does inside the app. Authentication Context is a tag (c1-c99) - the app or service sends it when the user does something sensitive (activates an admin role, opens a sensitive site). A CA policy targeting c1 decides what to require, e.g. MFA every time.

Three parts:
- **c1** - created in Entra ID > Conditional Access > Authentication contexts
- **CA policy** targeting c1 - what to require
- **the service** that asks for c1 - PIM, SharePoint (via a sensitivity label)

**Setup:**
1. Entra ID > Conditional Access > Authentication contexts > + New authentication context
- name and description (visible and providing explanation to users) - Sensitive sites
- give a tag e.g. c1
- checkbox 'publish to apps'

2. Conditional Access:
    1. New policy (CA004 - Require MFA every time - Sensitive sites (c1))
    2. specify users that it applies to (Include TestUser3, Exclude CA-Exclude-BreakGlass)
    3. target resources - select the context (c1)
    4. Access controls - set the action (grant access + require MFA)
    5. session - control how often it is required (Sign-in frequency - every time)
    6. state - on

![CA004 policy details](ca004-policy-details.png)
![CA004 users include](ca004-users-include.png)
![CA004 users exclude](ca004-users-exclude.png)

3. PIM (Entra ID > Privileged Identity Management > Microsoft Entra roles):
    1. Roles > **Helpdesk Administrator** > Add assignments > TestUser3, scope: Directory, type: **Eligible** - not an admin all the time, has to activate the role when needed
    2. Settings > Helpdesk Administrator > Edit > Activation > **On activation, require: authentication context c1** - activating the role is the sensitive action that sends c1

**Test** (TestUser3 activates Helpdesk Administrator in PIM):
1. Click Activate - banner "A Conditional Access policy is enabled and may require additional verification". The Reason field is greyed out until verified - PIM asked for c1.

![PIM additional verification](pim-additional-verification.png)

2. Click the banner - MFA prompt (number matching) - step-up MFA from CA004

![Step-up MFA](pim-stepup-mfa.png)

3. After MFA: enter a reason and duration - role activated

![Activation status](pim-activation-status.png)

4. Sign-in logs: **70046** (Failure) - the old session was rejected because of "Every time", then a new sign-in with MFA - **CA004: Success**

![CA004 success](ca004-success-signin-log.png)

5. A normal sign-in to the portal: **CA004: Not applied** - nobody asked for c1, so no extra MFA

![Ca004 not applied](ca004-not-applied-normal-signin.png)

**Observation:**
- **Why "every time":** with MFA alone, the MFA from the normal sign-in would count ("previously satisfied") and c1 would change nothing. Every time forces fresh MFA for the sensitive action.
- **First attempt didn't ask for c1:** the log showed only Azure Resources Manager, no authentication context (Not matched). A clean retest later worked - most likely the PIM setting needed time to take effect.

![No c1 requested](ca004-not-matched-no-c1.png)

- **SharePoint path not finished:** the sensitivity label with c1 was created in Purview, but it didn't show on the site - label sync (PowerShell) failed on my Mac. Tested the same mechanism with PIM instead.

![SharePoint label missing](sharepoint-label-missing.png)