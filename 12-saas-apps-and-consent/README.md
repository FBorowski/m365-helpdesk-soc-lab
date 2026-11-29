# 12 - SaaS apps and consent

**Setup:** 
1. User consent settings (Entra ID > Enterprise Apps > Security > Consent and permissions > User consent settings):
    - **Chose this** - Allow user consent for apps from verified publishers, for selected permissions
    conditions: verified publisher + only low-impact permissions
    - Do not allow user consent - I want users to consent apps within the conditions themselves
    - Let MS manage your consent settings - I want to step away from MS's automatic approach and decide which permissions are low-impact
![User consent settings](user-consent-settings.png)

2. Permission classifications within the 'Low-impact permissions' I added:
    - User.Read - to sign in and read user profile
    - email - view user's email address
    - offline_access - maintain access to data I have given it access to
    - profile - view user's basic profile
    - openid - sign users in
    These permissions only share basic info about the user and don't grant access to mail nor files
3. Admin consent settings:
Users can request consent to apps they are unable to consent to by sending a request to Admin by attaching justification. The admin is notified with an email. The actions are logged in Entra ID > Admin consent requests and Audit Logs


## Ticket: "The app says I need admin approval"
(TestUser1)
**Ask the user:**
- Are you signed in with your work account?
- Which app is it, and what do you need it for?
- Where did you get the link from? (an unexpected email = red flag, see 08-phishing)
- What permissions does it ask for? Send a screenshot of the consent screen.
- Is it urgent?
- Explain: you can send a request with a justification, the admin will review it.

![Approval required](approval-required.png)

**L1:**
1. Check the request arrived: Entra ID > Enterprise apps > Activity > **Admin consent request** (All tab) - app name, who asked, justification

![Admin consent request](admin-consent-request.png)
![Consent requested by](consent-requested-by.png)

2. Check if the app is already in the tenant: Enterprise apps > Manage > **All applications** > app > Permissions - what it already has and who granted it
3. L1 doesn't approve - forward to the admin with: app name, business need, urgency, screenshot of the consent screen
4. Suspected phishing (unexpected link, unknown app asking for mail/files) - don't forward as a normal request, escalate to security

**Escalate when:**
- Suspected phishing (unexpected link, unknown app) - escalate to security, don't forward as a normal request.
- The user already consented and the app has access to mail/files - the attacker may have access right now. A password reset won't stop it (the app uses a token) - consent must be revoked. Security incident.
- Several users report the same unknown app - possible consent phishing campaign. Escalate to security, high priority.

**L2 - deeper:**
1. What the app has: Enterprise apps > All applications > app > **Permissions**
    - Admin consent tab = granted for the whole organisation
    - User consent tab = granted by single users (who: "X total users")
    - Type: **Delegated** (acts as the signed-in user) vs **Application** (acts alone, all data - red flag)
    - does it have access to mail or files?

![App permissions admin](app-permissions-admin.png)
![App permissions user](app-permissions-user.png)

2. Who and when: Entra ID > Monitoring & health > **Audit logs** > Activity: **Consent to application** - Initiated by, time, **IsAdminConsent** (True = whole organisation, False = just that user)

![Audit consent to application](audit-consent-to-application.png)

3. How it happened: **Sign-in logs** > the user + the app - **65001** (Interrupted) = consent prompt shown, then Success after consent

![Sign-in graph explorer 65001](signin-graph-explorer-65001.png)

4. Time zones: Sign-in logs show **UTC**, Audit logs can show **Local** - check before matching entries (in my lab: 10:43 UTC = 11:43 local, same second in both logs)
5. Decide on the request: **Review permissions and consent** (approve for everyone) / **Deny** (only this request, user can ask again) / **Block** (app disabled in the tenant). Check the app and its permissions against company rules first.

![Consent request options](consent-request-options.png)
![Graph query OK](graph-query-ok.png)

6. After changing consent settings, review existing consents - new settings don't remove the old ones.

**Security view:**
1. Consent phishing: the user gets a link to an app that looks familiar and clicks Accept - a malicious app gets quiet access to mail/files. Worse than a stolen password:
    - no password or MFA needed - the user gave access themselves
    - access survives a password reset - the app uses a token
    - the consent screen is a real Microsoft page, nothing looks suspicious
2. Response: **revoke consent** (app Permissions) + **Block** the app so nobody else can consent + **revoke sessions** for the user (see 02 - mfa and passwords). Escalate as an incident.
3. What did the attacker do: inbox rules and forwarding (see 08), Audit logs for permission changes, **Service principal sign-ins** if the app had Application permissions.
4. **Delegated** = the app sees what the user sees. **Application** = the app sees everything, without a user - normal for backup or security tools, but an **unknown app** with Application permissions is the biggest red flag.