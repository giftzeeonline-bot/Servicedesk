# Module 6: Security and Compliance

## Overview
Service desk analysts are on the front line of IT security. It is critical to recognize threats, handle data securely, and escalate security incidents properly. This module covers security awareness, data protection, compliance, and incident response.

---

## 6.1 Security Awareness for Support Teams

### 6.1.1 Threat Recognition

**Phishing Emails**
- Legitimate-looking email requests user to click link or enter credentials
- Red flags:
  - Unfamiliar sender
  - Urgent language ("Act NOW!" "Verify immediately")
  - Request for password, credit card, or sensitive data
  - Strange URL (not official domain)
  - Generic greeting ("Dear User" vs "Dear Jane")

**Example phishing email**:
```
From: noreply@bankservice.com
Subject: URGENT: Verify Your Account
Body: Your account has suspicious activity. 
      Click here to verify: http://bankservices-verify.ru
```

**Real**: bank sends actual domain (bankofamerica.com, not bankservice.com)

**Social Engineering**
- Manipulating people to divulge information
- "I'm John from IT, need your password to reset your account"
- Verify requests: Call known phone number, don't use number from message
- Legitimate IT never asks for passwords

**Malware**
- Ransomware: Encrypts files, demands payment
- Spyware: Steals information
- Trojans: Hidden malicious code in seemingly benign software
- Worms: Self-replicating malware

**Signs**:
- Unexpected pop-ups
- Computer slow/sluggish
- Files missing or encrypted
- Antivirus alerts

**Suspicious Attachments**
- .exe, .scr, .zip files from unknown sender = potential malware
- Password-protected files = attempt to bypass scanning
- Macros in Office documents can be malicious

**Action**: Don't open, report to security team

### 6.1.2 Secure Support Behavior

**Password Security**
- **Never ask for passwords**: IT has system access, doesn't need password
- **Never share passwords**: Not via email, chat, or verbally
- **Never write down passwords**: Use password manager instead
- **If you learn password**: Change it immediately, don't use it

**Verification Before Granting Access**
- Verify identity before resetting password or granting access
- Ask security questions
- Call known phone number to verify requester
- For major access changes, require manager approval

**System Access**
- Only access systems necessary for your job
- Don't "poke around" in folders unrelated to ticket
- Don't read personal emails or files
- Principle of least privilege: minimum access needed

**Data Handling**
- Don't copy sensitive data to personal devices
- Don't discuss customer data in public
- Don't leave screen unattended with sensitive data visible
- Lock screen when stepping away
- Use encryption for sensitive files

### 6.1.3 User Education

**Teaching Users**
- Strong passwords: 12+ characters, mixed case, numbers, symbols
- Unique passwords: Don't reuse across sites
- Password managers: LastPass, 1Password, Bitwarden
- MFA: Enables second layer even if password compromised

**Email Safety**
- Verify sender (hover over email, check actual sender address)
- Don't click links from unknown senders
- Download files only from trusted sources
- Report phishing immediately

**Device Security**
- Keep OS and applications updated (security patches)
- Use antivirus software
- Public Wi-Fi: Use VPN
- Physical security: Lock laptop when not in use

---

## 6.2 Data Privacy and Confidentiality

### 6.2.1 Privacy Principles

**Data Classification**
- **Public**: Can be freely shared (product info, company website)
- **Internal**: Company employees only (org charts, pricing)
- **Confidential**: Sensitive business data (financial, strategic plans)
- **Restricted**: Personal data (SSN, health info, credit cards)

**Handling by Classification**
- Public: No restrictions
- Internal: Don't shared outside company
- Confidential: Need-to-know basis, audit trail
- Restricted: Encrypt, minimum access, audit everything

**Minimal Data Collection**
- Only collect information needed for support
- Don't ask for SSN, credit card, medical info unless absolutely necessary
- Keep personal info separate from technical notes

**Secure Storage**
- Encrypted at rest
- Locked physical files
- Multi-factor authentication for systems
- Automatic logout after inactivity

**Disposal**
- Shred or securely delete personal data
- Don't discard hard drives without wiping
- Overwrite data before device reuse
- Keep audit trail of disposal

### 6.2.2 Legal and Regulatory Compliance

**GDPR** (European law, applies globally)
- Individuals have right to know what data is collected
- Right to access personal data
- Right to delete personal data ("right to be forgotten")
- Breach notification within 72 hours
- Heavy fines ($20M+ or 4% revenue)

**HIPAA** (US healthcare)
- Protects patient health information
- Strict audit trails for access
- Encryption required
- Breach notification required
- Fines: $100-$50,000 per violation

**PCI-DSS** (Payment Card Industry)
- Protects credit card information
- No one (even IT) should see full credit card numbers
- Encryption, access controls, regular audits required

**Your Responsibility**
- Know which regulations apply to your organization
- Follow data handling policies
- Report suspicious access
- Participate in security training

### 6.2.3 Data Handling Practices

**Ticket Notes**
- Don't include full credit card numbers, SSNs, etc.
- Mask sensitive data: "Card ending in 4242"
- Use secure channels for sensitive info
- Consider who can read ticket notes (limited access)

**Screen Sharing / Remote Sessions**
- User: Minimize personal files during remote session
- Analyst: Don't browse files unrelated to support
- Don't screenshot confidential screens without permission

**Third-Party Services**
- Verify vendor has security agreement (BAA, DPA)
- Ensure vendor meets privacy requirements
- Audit vendor security practices periodically

---

## 6.3 Access Control and Identity Management

### 6.3.1 Least Privilege and Entitlement Management

**Provisioning** (Adding access)
- User starts new role
- Manager requests access to required systems
- IT grants minimum necessary permissions
- User can do job without excessive access

**Example**
```
New Finance Intern
Required Access:
- Read-only: Financial reporting system
- Read-write: Shared finance documents
- Email: Company email with restrictions
- NOT granted: Payroll system (don't need), HR data, exec emails

As he learns more, request can be updated to expand access.
```

**Deprovisioning** (Removing access)
- Verify access is still needed
- Remove old access when role changes
- Completely disable on last day if terminating
- Audit quarterly for people with old roles

**Regular Access Review**
- Every 6-12 months, review who has what access
- Ask managers: Does this person still need this access?
- Remove unused access
- Document review and decisions

### 6.3.2 Account Lifecycle Management

**Onboarding**
- New hire: Create account, add to groups, provision tools
- Sequence: Directory account → Email → Applications → Equipment
- Checklist ensures nothing is missed

**Transfer**
- Employee changes department
- Remove old access, add new
- Overlapping period: Both old and new until confirmed
- Off-board old role completely

**Termination**
- Disable account immediately
- Revoke access to all systems
- Reclaim equipment
- Archive email/documents as required by law
- Monitor for unauthorized access post-exit

### 6.3.3 Audit Trails and Logging

**What We Log**
- Who accessed what system
- When they accessed it
- What they did (if granular logging enabled)
- From what IP/device
- Whether access was successful or failed

**Why We Log**
- Compliance (legal requirement)
- Incident forensics (what happened?)
- Anomaly detection (unusual access pattern)
- Accountability (whose access?)

**Log Retention**
- Typically 1-7 years depending on regulation
- Cost: Storage, review, analysis
- Balance: Compliance vs. storage cost

**Reviewing Logs**
- Service desk typically doesn't review directly
- Security team analyzes for anomalies
- Abnormal activity: Access outside normal hours, unusual IP, failed attempts

---

## 6.4 Security Incident Response

### 6.4.1 Incident Classification

**Is it a Security Incident?**

**Yes (Escalate immediately)**
- Suspected data breach (files accessed or deleted)
- Account compromise (unusual activity, password changed)
- Malware detected (antivirus alert, suspicious files)
- Network intrusion (unexpected connections)
- Denial of Service (service overwhelmed by traffic)

**No (Normal IT support)**
- Application crash
- Network connectivity issue
- Slow performance
- Permission denied (correct access issue)

**Example**
- User: "I can't access the financial database" → IT support (Tier 2)
- User: "Someone logged into my account from Ukraine last night" → **Security incident**

### 6.4.2 Reporting and Escalation

**Immediate Actions**
1. **Document everything**
   - What is the suspicious activity?
   - When did it start?
   - Who reported it?
   - Any supporting evidence (screenshots, error messages)?

2. **Escalate to security team**
   - Use dedicated security hotline/email (not regular ticketing)
   - Mark URGENT / SECURITY INCIDENT
   - Provide all information gathered

3. **Isolate the system** (if user is comfortable)
   - Pull network cable or disable Wi-Fi (if malware suspected)
   - Don't just shut down (may destroy evidence)
   - Don't "poke around" trying to fix it

4. **Notify management**
   - Manager of affected user
   - IT management
   - Follow escalation procedures

**Example Security Incident Report**
```
SECURITY ALERT - URGENT

Type: Account Compromise
User: jane.smith@company.com
Department: Finance
Reported: 2024-05-01 9:15 AM

SYMPTOMS:
- Jane reports failed login attempt from IP 185.220.101.45 (Russia) at 4 AM
- Login attempt occurred outside business hours
- Jane uses VPN from home, location doesn't match IP
- No password change made by user

ACTIONS TAKEN:
- Password reset completed
- MFA verified enabled on account
- Account monitoring for unusual activity
- User notified

Assigned to: Security Operations Team
Escalated by: John Doe, Service Desk
Ticket: #SEC12345
```

### 6.4.3 Containment and Follow-up

**Containment** (Stop the attack)
- Disable account if compromised
- Isolate system if malware
- Reset credentials
- Block malicious IP addresses
- Revoke related tokens/sessions

**Investigation** (Figure out what happened)
- Security team investigates
- Review logs for unauthorized access
- Determine scope (other users affected?)
- Identify root cause

**Recovery** (Restore normal operations)
- Rebuild system if severely compromised
- Restore from backup if files damaged
- Re-enable services
- User verification: Can they access normally?

**Post-Incident Review**
- How did this happen? (What vulnerability?)
- How do we prevent it? (Patch, training, control?)
- What could we improve in response?
- Document lessons learned

---

## 6.5 Compliance and Audit Readiness

### 6.5.1 Policy Adherence

**Understanding Policy**
- Know organization's IT security policies
- Data classification and handling
- Acceptable use (no personal use, no piracy)
- Change control process
- Incident reporting

**Following Policy**
- Comply with password requirements
- Follow escalation procedures
- Don't circumvent controls to "help" users
- Report policy violations

**When Policy Conflicts**
- User wants to do something against policy
- Example: "Can you install personal software?"
- Don't do it, explain policy reason
- Escalate if user disputes policy

### 6.5.2 Audit Preparation

**Documentation Requirements**
- Changes approved and auditable
- Incidents reported and tracked
- Access decisions documented
- Credentials changes logged
- All tickets contain details

**Audit Checklist**
```
□ Ticket history: Complete resolution notes
□ Access logs: Who accessed what and when
□ Change records: Approvals and implementations
□ Incident tickets: All reports documented
□ Backup verification: Restore tests completed
□ Policy acknowledgments: Users signed off on terms
```

**Audit Response**
- Auditors may review service desk tickets
- Be thorough, honest, complete in documentation
- If questioned, explain process and why

**Audit Failures**
- Tickets lacking detail → Can't prove change was approved
- Access not removed when role changed → Compliance violation
- Incidents not escalated → Should have been security investigation
- Backups not tested → No recovery capability

### 6.5.3 Continuous Compliance

**Staying Current**
- Security training annually (minimum)
- Policy updates: Read and acknowledge
- Regulatory changes (GDPR updates, new HIPAA rules)
- Threat landscape evolution

**Improving Controls**
- Use audit findings to improve processes
- Implement technical controls (encryption, MFA)
- Provide training where compliance gaps exist
- Document improvements for next audit

---

## Key Takeaways

1. **Threat recognition**: Identify phishing, malware, social engineering
2. **Data security**: Classify, protect, and dispose of data properly
3. **Access control**: Principle of least privilege, regular reviews
4. **Incident response**: Recognize, report, escalate, investigate security issues
5. **Compliance**: Know regulations affecting your organization
6. **Continuous improvement**: Use audits to strengthen security posture

---

## Study Focus

- Identify phishing and social engineering attacks
- Explain GDPR, HIPAA, PCI-DSS basics
- Describe least privilege principle
- List security incident indicators
- Explain audit trail importance
- Identify compliance documentation requirements

---

## Further Reading

- Organization's Security Policy
- OWASP Top 10 Security Risks
- GDPR Regulation
- HIPAA Privacy Rule
- NIST Cybersecurity Framework
- Industry-specific compliance requirements
