# 13 - Zero Trust

Microsoft's approach: don't trust anyone by default, even inside the network - verify every access.

**Verify explicitly** - check every sign-in using all signals:
- MFA for all users (CA001), legacy authentication blocked (CA002) - see 10 conditional access
- CA checks the device platform and client app (CA003 - block macOS) - see 10
- Break glass wigns in with a passkey (phishing-resistant MFA) - see 10
- Authentication context: xtra MFA for sensitive actions, every time (CA004 + PIM) - see 11 authentication context

**Use the least privilege** - minimal access, only when needed:
- PIM: TestUser3 is eligible for HelpDesk Administrator, activates it just-in-time without a justification - see 11
- Mailbox access: only the level needed (Full Access / Sens As), approved by the manages - see 07 mailbox permissions
- SharePoint: Visitors read, Members edit - five the lowest level that works - see 09
- App consent: users consent only to low-impact permissions, the rest needs admin approval - see 12
- Offboarding: block sign-in, reset password, revoke sessions, remove MFA, shared mailbox, remove license - see 03 onboarding and offboarding


**Assume breach** - expect the attacker is already inside, limit damage and watch:
- Compromised account: revoke sessions, reset password, reset MFA methods - see 02 mfa and passwords
- Phishing: check inbox rules, forwarding, new accounts and group changes - see 08
- Break glass: alert on every sign-in - it bypasses all CA policies - see 10 
- Malicious app: revoke consent, revoke sessions, block the app - see 12 SaaS apps and consents
- Sign-in logs and Audit logs: every ticker has a Security view

**Gaps - not in my lab yet:**
- Device compliance (Intune) - CA requiring a compliant device
- Named locations - CA based on country / trusted IPs
- Defender for Endpoint - device-level detection
