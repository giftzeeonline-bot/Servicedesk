# Module 3: Service Desk Processes and Workflows

## Overview
Effective service desk operations depend on **well-defined processes** for handling incidents, requests, problems, changes, and configurations. This module covers the key workflows that keep IT services running smoothly and enable continuous improvement.

---

## 3.1 Incident Management

### 3.1.1 Incident Lifecycle

An **incident** is any unplanned interruption or reduction in quality of an IT service. The lifecycle follows these phases:

**1. Detection and Report Intake**

Users report issues through multiple channels:
- **Phone**: Direct call to service desk
- **Email**: Submission to support inbox
- **Chat**: Instant messaging systems
- **Web portal**: Self-service ticket creation
- **Monitoring**: Automated alerts from systems

**Your responsibility**:
- Answer phone professionally and promptly (within 4 rings)
- Acknowledge email/chat within 15-30 minutes
- Create ticket immediately (don't delay)
- Gather initial information: who, what, when, where, impact

**2. Ticket Creation and Classification**

Create a ticket in the system with:
- **Caller information**: Name, contact, location, department
- **Problem description**: What the user reported (their words, not your interpretation)
- **Equipment affected**: Computer, printer, email, application name
- **Business impact**: How many users, which department, what process

**Example ticket**:
```
Title: User cannot access financial reporting application
Called by: Jane Smith, Finance Department
Affected: Jane's work
Description: "When I try to open the Tableau reporting app, I get a 
'Server not responding' error. Has been down since 2 PM this afternoon."
Category: Application / Tableau
Assigned to: [Analyst]
Created: Today 3:45 PM
```

**3. Categorization and Prioritization**

**Categorization** (what system/area):
- Hardware
- Software / Applications
- Network connectivity
- Email and collaboration
- Printing
- Access and accounts
- Other

**Prioritization** uses impact and urgency:

|Urgency \ Impact|Low|Medium|High|Critical|
|---|---|---|---|---|
|**High**|P4|P3|P2|P1|
|**Medium**|P4|P3|P2|P2|
|**Low**|P5|P4|P3|P2|

- **Impact**: How many users affected, criticality of business function
  - Single user having trouble resetting password = Low impact
  - Entire finance team without email = High impact
  - CEO can't access critical data = Critical impact

- **Urgency**: How time-sensitive
  - Non-critical, can wait days = Low urgency
  - Needed by end of day = High urgency
  - Needed immediately, business stopped = Critical urgency

**P1 (Critical)**: Highest priority, escalate immediately
- Service down for multiple users
- Critical business function affected
- CEO or executive level user
- Security breach or potential

**P2 (High)**: Urgent, address within 1-2 hours
- Service down for individual
- Important business function affected
- Needed before end of day

**P3-P4 (Medium/Low)**: Non-urgent, address in normal queue

**4. Investigation**

Work through troubleshooting steps:
- Identify error messages and codes
- Test connectivity, permissions, system status
- Review recent changes or updates
- Check knowledge base for similar issues
- Consult with colleagues or specialists

**Document each step**:
```
Troubleshooting:
- Restarted user's laptop: ERROR PERSISTS
- Tested on different laptop: WORKS FINE
- Checked permissions in AD: USER HAS CORRECT GROUPS
- Restarted network printer service: NOT APPLICABLE
- Cleared browser cache: ISSUE STILL PRESENT
- Tested in different browser: WORKS
Result: Issue is browser-specific, likely browser extensions or cache
```

**5. Resolution**

Apply the fix:
- Reset password
- Reconnect network
- Install update
- Clear cache/temp files
- Escalate to specialist if needed
- Implement workaround if permanent fix requires more time

**Verify resolution**:
- Have user test the fix actively
- "Can you try creating that document now?"
- "Go ahead and send an email, I'll wait"
- Don't assume—confirm user can do their job

**6. Closure**

- Document complete resolution steps
- Include root cause if determined
- Request short survey or confirmation
- Close ticket in system
- Send confirmation email to user

### 3.1.2 Categorization and Prioritization

**Accurate Categorization Benefits**
- **Routing**: Gets issue to right specialist
- **Trending**: Identifies systemic problems
- **Planning**: Determines where to invest in tools/training
- **SLA reporting**: Tracks performance by category

**Common Service Desk Categories**
```
Hardware Issues
├── Desktop/Laptop
├── Printer/Peripheral
├── Mobile Device
└── Network Hardware

Software Issues
├── Microsoft Office
├── Business Applications
├── Adobe Creative Suite
└── Web Browser

Network & Connectivity
├── Wi-Fi
├── VPN
├── Wired connectivity
└── Firewall/Proxy

Email & Collaboration
├── Outlook/Email
├── Teams/Chat
├── SharePoint/OneDrive
└── Calendar/Scheduling

Account & Access
├── Password Reset
├── Access Request
├── Group Membership
└── License/Activation

Other
└── General Question/Guidance
```

**Priority Decision Tree**

```
Is service completely DOWN?
├─ YES: Single user? YES → P2 | NO → P1
└─ NO: Is user blocked from critical task?
   ├─ YES: Is deadline today? YES → P2 | NO → P3
   └─ NO: Is this a request vs incident?
      ├─ REQUEST: P3 or P4 (lower priority)
      └─ INCIDENT: By impact/urgency matrix
```

**Escalating Low Priority Issues**
Just because an issue is low priority doesn't mean it's abandoned:
- Queue it appropriately
- Plan to address it when capacity permits
- Communicate timeline to user
- Progress it regularly

### 3.1.3 Major Incident Management

**What is a Major Incident?**
An incident with **large impact requiring rapid, coordinated response**:
- Service down across organization or multiple departments
- High-profile or executive-level impact
- Potential regulatory/compliance implications
- Significant reputational risk

**Examples**:
- Email service down for all users
- All VPN connectivity failing
- Customer-facing website offline
- Data center outage
- Major security breach

**Major Incident Process**

**1. Detection and Declaration** (First 15 minutes)
- Recognize the severity (multiple users calling, system alerts)
- Escalate immediately to incident manager/team lead
- Declare major incident status
- Assemble response team (service desk, infrastructure, applications, managers)

**2. Initial Action** (First 30 minutes)
- Establish command center (physical or virtual meeting)
- Brief response team: what's down, when, what's being done
- Assign roles: incident lead, communications, technical leads
- Communications: Start notifying affected users and leadership

**3. Investigation and Recovery** (Ongoing)
- Technical teams diagnose in parallel
- Communications keeps stakeholders updated every 15-30 minutes
- Service desk takes user calls but routes to war room
- Document every action and decision

**4. Resolution and Restart** (Variable)
- Return service to normal operation
- Verify all users can access restored service
- Confirm business processes are running

**5. Post-Incident Review** (Within 24-48 hours)
- What went wrong
- What was done well
- Why did it happen (root cause)
- What will prevent recurrence

### 3.1.4 Communication During Incidents

**Internal Communication**
- **Team lead/manager**: Escalation and resource needs
- **Specialist teams**: Invitation to help investigate
- **Other service desk analysts**: Status updates so they can answer similar calls

**User Communication**
- **First communication**: Within 15 minutes of incident declaration
  ```
  "We're currently experiencing an email outage affecting multiple users.
  Our team is investigating and has identified a potential cause. 
  We'll have an update in 30 minutes."
  ```

- **Regular updates**: Every 20-45 minutes (matching user expectations)
  ```
  "Update: Email is 60% restored. We're currently working on the remaining
  users who are still experiencing delays. Estimated full restoration: 4:30 PM."
  ```

- **Resolution communication**:
  ```
  "All email services have been restored. Please test sending/receiving
  emails. If you experience any issues, submit a ticket. Thank you for 
  your patience."
  ```

**Effective Incident Communication**
- **Honest**: Don't hide issues or make promises you can't keep
- **Transparent**: Explain what happened (without blame)
- **Timely**: Regular updates even if no progress (shows we're working)
- **Actionable**: Tell users what to do now (if anything)

**Avoiding Panic**
- Don't catastrophize: "The servers are on fire!" (metaphor only)
- Don't blame: "The network team messed up the firewall"
- Don't guess: "I think it's probably a virus" (if you don't know, say so)
- Do reassure: "This is being handled by our best team"

---

## 3.2 Request Fulfillment

### 3.2.1 Service Request Categories

**Request vs. Incident**
- **Incident**: Something is broken or not working (reactive)
- **Request**: User wants something new or changed (proactive)

**Common Request Types**

**1. Access Requests**
- New user onboarding (create account, add to groups)
- Access to specific application or system
- Shared drive access
- Security group membership

**2. Equipment Requests**
- New laptop or desktop
- Printer for office
- Monitor, keyboard, mouse
- Mobile device

**3. Software Requests**
- License for new application
- Software installation on existing device
- Version upgrades
- Plugin or extension installation

**4. Information Requests**
- "What's my password reset email?"
- "How do I do X?"
- "Where is Y located?"

**5. Onboarding/Offboarding**
- New hire setup (all accounts, equipment, training)
- Employee transfer (new department, systems)
- Termination (disable accounts, reclaim equipment)

### 3.2.2 Intake and Validation

**Verification**
- **Identity**: Confirm you're talking to the right person
  - Employee ID or manager verification
  - Callback to known number in system
  - For new user requests, confirmation from hiring team

- **Authorization**: Confirm requester has authority to request this
  - Manager approval may be required for equipment/access
  - Self-service for personal password reset
  - Budget code or approval for expenses

**Scope Validation**
- Clarify exactly what the user needs
  - "Printer" (too vague) → "HP color printer on second floor"
  - "Email issue" → Is it accessing, sending/receiving, or calendar?

- Check for hidden requests
  - "I need a new laptop" (why? Maybe just more RAM would help)
  - "Add me to this group" (what access will you actually use?)

**Policy Check**
- Ensure request complies with policy
  - "Only standard software can be installed" (explain alternatives)
  - "New equipment requires budget approval" (escalate to procurement)
  - "That software is unlicensed for your department" (escalate alternatives)

### 3.2.3 Fulfillment Process

**Standard Request Workflow**

```
Request Received
    ↓
Verify Identity & Authorization
    ↓
Check Policy Compliance
    ↓
Obtain Approvals (if needed)
    ↓
Fulfill Request (implement)
    ↓
Verify with User
    ↓
Close Request
```

**Example: Software Installation Request**

```
User requests: License for AutoCAD
Step 1: Verify identity - confirm manager approval
Step 2: Check policy - standard software list (AutoCAD approved)
Step 3: Get approval - finance approves budget (found manager sign-off)
Step 4: Fulfill - acquire license, install, configure
Step 5: Verify - user confirms working and can create/open files
Step 6: Document - add to user's software inventory
Step 7: Close - request marked complete
Timeline: 3 business days
```

**Coordination with Other Teams**
- **Procurement**: For hardware/software purchases
- **Finance**: For approvals and budget
- **HR**: For new hire/termination events
- **Facilities**: For physical setup (desk, phone line)
- **Security**: For access control and compliance

### 3.2.4 Self-Service and Automation

**Why Self-Service?**
- **Faster**: Users don't wait for analyst
- **Lower cost**: No analyst time needed
- **Convenience**: Available 24/7
- **Empowerment**: Users feel in control
- **Reduces tickets**: 20-30% reduction in service desk volume

**Password Reset Portal**
```
1. User goes to https://passwordreset.company.com
2. Enters username
3. Verifies identity (security questions, email code, or SMS)
4. Creates new password
5. Immediately usable

Benefit: Service desk saved from 30-40% of daily calls
```

**Software Request Automation**
- IT pre-approves certain standard applications
- Users select from approved list with one click
- System delivers license automatically
- No manual approval needed

**Onboarding Automation**
- Manager enters new hire info
- System creates accounts automatically
- Email provisioning triggers automatically
- Equipment ordering emails automatically sent

### 3.2.5 Request Performance Metrics

**Fulfillment Time**
- Measure time from request to completion
- Goals: Simple requests <1 day, complex requests 3-5 days
- Track reasons for delays (approval, procurement, complexity)

**Fulfillment Rate**
- Percentage of requests resolved on first contact
- Track by request type to identify bottlenecks
- Goal: >80% of requests

**User Satisfaction**
- Survey satisfaction with request process
- Identify if user understood the process
- Track timely completion

**Automation Rate**
- Percentage of requests handled by automation
- Goal: Increase automation to reduce manual processing
- Track cost savings

---

## 3.3 Problem Management

### 3.3.1 Identification and Analysis

**What is a Problem?**
The **underlying cause** of one or more incidents. While incidents are symptoms, problems address root causes.

**Differences**
| Incident | Problem |
|----------|---------|
|Symptom: Can't open email|Root cause: Corrupted mail client cache|
|Symptom: Slow performance|Root cause: Disk 95% full, malware present|
|Symptom: Printer not responding|Root cause: Network connectivity on printer broken|

**Detecting Problems**

1. **Recurring Incidents**
   - Same user, same issue (corrupted profile)
   - Multiple users, same issue (company-wide problem)
   - Same issue repeating weekly or monthly (indicates underlying cause)

2. **Trends**
   - 15 identical printer errors in 2 days
   - 8 access failures to same application
   - Performance degradation increasing over time

3. **Escalations**
   - Multiple escalations for similar issues
   - How many Tier 1 tickets become Tier 2?
   - Recurring escalations to same team indicate process issue

**Raising a Problem**
Create a problem record when:
- Same issue appears 3+ times in 2 weeks
- Issue affects multiple users
- Workaround is temporary, root cause unknown
- Escalations are repeating to same team

```
Problem Record:
Title: Users Unable to Access Shared Financial Database
Related Incidents: #12340, #12355, #12378 (all within 2 days)
Affected Users: 8 finance stafff, 1 accounting manager
First Occurrence: 2024-May-01
Impact: Finance team unable to complete month-end close (critical)
Status: Open
Assigned to: Database Team
```

### 3.3.2 Root Cause Determination

**5 Whys Technique**

Ask "why" repeatedly until the true root cause is found:

```
Incident: Users can't access shared drive
Why 1: Network connectivity down?
No, ping to server works.

Why 2: SMB protocol issue?
Testing shows SMB connectivity works on other machines.

Why 3: User permissions issue?
Checked AD—user is in correct groups...but group didn't sync to file server

Why 4: Group sync process failed?
Active Directory replication disabled after backup job.

ROOT CAUSE: Backup configuration error disabled AD replication,
preventing group sync, which prevented user access.
```

**Fishbone (Ishikawa) Diagram**

Organize contributing factors by category:

```
                        SLOW PERFORMANCE
                        /               \
                    Hardware         Software
                      /                 \
                   Memory              Updates
                   Space                Cache
                   Speed                Drivers
                     |                   |
                     +---[Performance]---+
                        /            \
                    People        Process
                      /              \
                   Training      Backups
                   Procedures     Maintenance
                   Documentation  Configuration
```

**Root Cause Analysis Process**

1. Gather evidence
   - System logs and error messages
   - Configuration documentation
   - Timeline of when issue started
   - Environment details

2. Form hypothesis
   - "Based on evidence, the issue is likely..."
   - Consider multiple possibilities

3. Test hypothesis
   - Can we reproduce the issue?
   - Does the fix resolve it?
   - Do other tests confirm?

4. Document findings
   - What was the root cause?
   - Why did it happen? (Was this a mistake, oversight, or oversight?)
   - What evidence supports this?

### 3.3.3 Known Error and Workaround Management

**Known Error Record**
A documented issue where:
- Root cause is understood
- Temporary workaround exists
- Permanent fix is pending

**Purpose**:
- Service desk knows workaround immediately (no investigation needed)
- Users know issue is known and being worked on
- Faster resolution time

**Example Known Error**

```
Known Error: Scanner Not Detected After Windows Update

Status: In Known Error Database
Discovery Date: 2024-05-03
Affected Users: Any with Canon LBP7010c printer after Windows Update KB5032185
Workaround: 
  1. Device Manager → Other Devices → Unknown Device
  2. Right-click → Update Driver
  3. Browse to C:\Program Files (x86)\Canon\Drivers\
  4. Restart computer
Estimated Resolution Time: 2-3 weeks (waiting for Canon driver update)

See Also: KB Article "Scanner Not Detected After Update"
```

**Workaround Documentation**
- Clear, step-by-step instructions
- Screenshots if helpful
- Limitations of workaround explained
- Timeline for permanent fix
- When to escalate (if workaround fails)

### 3.3.4 Problem Resolution and Review

**Permanent Fix**
Once root cause is found and fix deployed:
1. Test in non-production environment
2. Schedule change with proper approvals
3. Deploy to production
4. Verify all related incidents resolve

**Closure**
Close problem record when:
- Root cause was addressed
- Permanent fix is deployed and tested
- Monitored for 1-2 weeks with no recurrence
- Related workarounds can be removed

### 3.3.5 Problem Management Collaboration

**Working with Technical Teams**
- Problem team leads application, infrastructure, or database specialists
- Service desk provides incident data and trends
- Specialists investigate root cause
- Service desk implements workarounds and known errors

**Sharing Trends**
Monthly reports showing:
- Top 10 recurring issues (by count)
- Issues affecting most users
- Issues with longest resolution times
- Issues causing escalations

---

## 3.4 Change Management

### 3.4.1 Change Request Process

**Why Change Control?**
Many incidents are caused by changes gone wrong:
- Update breaks application
- Configuration change locks users out
- Infrastructure change impacts availability
- Lack of testing causes production issues

Change control ensures changes are:
- **Planned**: Not surprise or rushed
- **Tested**: Verified before production
- **Communicated**: Users know what to expect
- **Reversible**: Can back out if problems occur

**Change Request Submission**

```
Change Request Form:
Title: Update Office 365 to Latest Build
Description: Apply latest monthly update to Office Suite
Reason for Change: Security patches, bug fixes
Planned Start: Friday 5/17 at 5 PM
Planned End: Friday 5/17 at 6 PM
Affected Users: All 500 company users
Impact Assessment: Temporary unavailability, no data loss
Testing Plan: Tested on 10 devices with various configurations
Rollback Plan: Previous version available via System Restore
Approvers Needed: IT Director, Security Team
Submitted By: John Doe, Systems Admin
Ticket: #CHG12345
```

### 3.4.2 Change Types and Handling

**Standard Changes**
Low-risk, pre-authorized changes:
- Password reset
- Software reinstall
- Driver update
- Printer configuration
- Network printer addition

**Process**: Submit, implement, document (no formal approval)
**Timeline**: Can implement immediately

**Normal Changes**
Medium-risk, requiring review and approval:
- Application updates
- OS patches
- Software installation
- Configuration changes
- Hardware replacement

**Process**: Submit → Review → Approve → Schedule → Implement → Verify
**Timeline**: 1-2 weeks minimum

**Emergency Changes**
Critical, bypass normal approval:
- Service down, waiting for approval would be worse
- Security breach requiring immediate mitigation
- Data loss risk

**Process**: Emergency approval committee convenes immediately
**Example**: "Email service down, emergency patch fixes issue"

### 3.4.3 Approval and Governance

**Change Advisory Board (CAB)**
Group responsible for reviewing and approving changes:
- IT operations representative
- Infrastructure team lead
- Application teams
- Security team
- Business stakeholder (if relevant)

**Regular meeting**: Weekly or more frequent
**Decision**: Approve, defer, or reject
**Rationale**: Why approve or reject

**Emergency CAB**
For critical issues (service down):
- Convenes within 30 minutes
- May be all hands-on-deck
- Decision made quickly
- Documented retroactively

### 3.4.4 Implementation and Review

**Pre-Implementation**
- All approvals obtained
- Team trained on changes
- Notification sent to users
- Rollback plan verified

**Implementation**
- Follow documented procedure
- Monitor for issues
- Communicate progress to stakeholders
- Have rollback plan ready

**Post-Implementation**
- Verify change worked as intended
- Monitor for unexpected issues
- Conduct post-change review (was it successful?)
- Document lessons learned

### 3.4.5 Change Communication

**Pre-Change Notification**
```
SYSTEM MAINTENANCE NOTIFICATION
Date: Friday, May 17 | Time: 5:00-6:00 PM
System: Email Services (Outlook, Teams, all Microsoft 365 apps)
Duration: 1 hour
Impact: Access may be limited or temporarily unavailable

WHAT'S HAPPENING:
We're applying security updates to our email system.

WHAT YOU SHOULD DO:
- Save any open work
- Close Outlook and other Office apps
- Don't attempt to send emails during maintenance
- Service will be restored by 6 PM

QUESTIONS:
Contact IT: 555-1234 or servicedesk@company.com

Thank you for your patience!
```

**During-Change Updates**
- "Maintenance started on schedule"
- "Status: 40% through update, no issues"
- "Issue encountered, investigating, ETA 30 minutes"

**Post-Change Notification**
- Confirm restoration: "Services fully restored"
- Thank users for patience
- Publicize issues if any occurred
- Point to knowledge base articles for help

---

## 3.5 Configuration Management

### 3.5.1 CMDB and Configuration Items

**What is the CMDB?**
The **Configuration Management Database** is a central repository of all IT infrastructure:
- Computers, servers, printers
- Software licenses and applications
- Network and telephony equipment
- Services and their dependencies
- Documentation

**Purpose**:
- **Impact analysis**: If X fails, what breaks?
- **Incident investigation**: "What devices are in the affected group?"
- **Compliance**: Track licenses and configurations
- **Planning**: Understand current state for capacity

**Configuration Items (CIs)**
Any component that needs managing:
- **Hardware**: Laptop HP-DL-001, Printer Canon-2F, Server SQL-Prod-01
- **Software**: Microsoft Office 2021, Adobe Creative Cloud
- **Services**: Email, VPN, SharePoint
- **Documentation**: Network diagrams, procedures

**CI Attributes**
```
CI: Laptop-Marketing-001
Type: Desktop Computer
Model: Dell Latitude 5540
Serial: ABC123DEF
Owner: Sarah Johnson, Marketing
Location: Marketing Office, 2nd Floor
Purchased: 2022-01-15
Warranty Expiry: 2025-01-15
Installed OS: Windows 11 Pro
Software Installed: Office 365, Slack, Zoom, Adobe Creative Suite
Network: Connected to Corp-WiFi-2.4G
Status: Active
Last Updated: 2024-05-01
```

### 3.5.2 Asset and Configuration Tracking

**Populating the CMDB**

**Automatic Discovery**:
- Network scanning tools find devices
- Monitoring agents report installed software
- Directory services (AD) track user/group relationships
- Asset management software tracks purchases

**Manual Input**:
- IT technician enters data during new device setup
- User provides information via survey
- Procurement system feeds purchase data

**Maintenance During Ticket Resolution**:
- Creating/updating CI during incident ticket
- Recording software installations
- Documenting configuration changes
- Updating location or owner information

**Example in Ticket**:
```
Ticket #12345: User needs more storage

Actions Taken:
1. Identified user's laptop: Dell-Marketing-001
2. Upgraded: 256GB SSD → 512GB SSD
3. Updated CMDB:
   - Changed Storage attribute 256GB → 512GB
   - Added purchase receipt to CI
   - Updated LastSystemChange timestamp
4. Verified with user: Performance improved

CI Updated: [Laptop-Marketing-001]
```

### 3.5.3 CMDB Quality and Governance

**Data Quality Standards**
- All CIs should have owner and responsibility assigned
- Mandatory fields completed
- Standardized naming conventions (not "Computer1" or "PrinterNext2MyDesk")
- Regular validation and cleanup

**Naming Conventions**
```
Laptops: [LOCATION]-[TYPE]-[NUMBER]
  Example: NY-LT-001 (New York, Laptop, #1)

Servers: [ENVIRONMENT]-[SERVICE]-[NUMBER]
  Example: PROD-SQL-02 (Production, SQL Server, #2)

Printers: [FLOOR]-[BRAND]-[MODEL]-[NUMBER]
  Example: 2F-HP-LaserJet-01 (2nd Floor, HP LaserJet, #1)
```

**Regular Audits**
- Quarterly: Physical inventory count vs. CMDB
- Monthly: Spot checks on random CIs
- Annual: Complete audit and cleanup

**Discrepancies**:
- Device shows in CMDB but doesn't exist: Mark as disposed
- Device exists but not in CMDB: Add it
- Inconsistent data: Correct
- Duplicate records: Merge

### 3.5.4 Service Desk Contributions

**Creating CIs**
When deploying new equipment or software:
1. Create CI record with all attributes
2. Link to purchase order
3. Link to user/department
4. Queue for inventory tracking

**Using CMDB Data**
In ticket investigation:
- "This user's laptop: Dell-Marketing-001"
- "Check CI: Installed software list"
- "Who else has this printer? Look up CI relationships"
- "When was this device last updated? Check CI history"

**Escalation Data**
When escalating, reference CI:
"User's issue on Laptop-Finance-032. CI shows 8GB RAM, Windows 10 Build 19045, 
Office 365. Previous Warehouse incidents also on same model."

---

## 3.6 Service Level Management

### 3.6.1 SLA and OLA Fundamentals

**SLAs (Service Level Agreements)**
The **promise made to users** about service levels:
- Response time: Contact user within 2 hours
- Resolution time: Fix issue within 8 hours (or less)
- Availability: Service up 99.9% of the time
- Support hours: Monday-Friday 8AM-6PM

**Typical SLA by Priority**

|Priority|Response Time|Resolution Target|Impact|
|---|---|---|---|
|P1 Critical|15 minutes|4 hours|Service down for multiple users or critical business function|
|P2 High|1 hour|8 hours|Service down for 1 user of critical function|
|P3 Medium|4 hours|24 hours|Department experiencing issues, not critical|
|P4 Low|8 hours|5 days|Individual productivity issue, non-critical|

**OLAs (Operational Level Agreements)**
Agreements **between IT teams**:
- Network team will resolve connectivity issues within 2 hours
- Application team will restore database within 1 hour
- Server team will deploy updates in change window

**Underpinning Contracts**
Agreements with **vendor/external support**:
- Vendor support available 9-5 Monday-Friday
- Hardware replacement available next business day
- Critical issue response within 4 hours

**Service Desk Role in SLAs**
- **Track SLA compliance**: Monitor ticket response and resolution times
- **Alert on breaches**: Escalate tickets approaching or breaching SLA
- **Report performance**: Monthly SLA compliance by priority and group
- **Identify issues**: What categories breach most; why?

### 3.6.2 Priority and Response Matrices

**Impact vs. Urgency**

```
Urgency = How soon is it needed?
Impact = How many users or critical is the function?

PRIORITY MATRIX:
           High Impact      Medium Impact     Low Impact
High Urge     P1 (4h)          P2 (8h)        P3 (24h)
Medium Urge   P2 (8h)          P3 (24h)       P4 (2d)
Low Urge      P3 (24h)         P4 (2d)        P5 (5d)
```

**Impact Examples**
- **High**: Finance cannot process payroll, email down company-wide, CEO cannot work
- **Medium**: One department affected, one business function down, limited users
- **Low**: One user affected, non-critical function, can workaround

**Urgency Examples**
- **High**: Needed now, deadline today, business impact second by second
- **Medium**: Needed by end of day, business impact if not resolved
- **Low**: Nice to have, can wait days, workaround exists

**Consistent Application**
- Service desk analysts must apply matrix consistently
- Training ensures everyone uses same interpretation
- Quality review catches inconsistencies

### 3.6.3 Monitoring and Breach Handling

**SLA Tracking**
```
Dashboard shows:
Ticket #12340 | P2 | 6 hours old | Response target: 1 hour | STATUS: BREACHED
Ticket #12355 | P3 | 3 hours old | Response target: 4 hours | STATUS: OK
Ticket #12370 | P1 | 0.5 hours   | Response target: 0.25 hours | STATUS: URGENT
```

**Escalation Triggers**
- **Approaching breach**: Alert at 80% of SLA time
  - P2 with 1 hour SLA → Alert at 48 minutes
  - P3 with 4 hour SLA → Alert at 3.2 hours
- **Breached**: Alert at 100% of SLA time
  - Requires immediate escalation and management notification

**Breach Resolution**
1. **Acknowledge**: Identify breach, notify manager
2. **Remedy**: Fast-track resolution or implement workaround
3. **Communicate**: Notify user of delay, provide status updates
4. **Investigate**: Why did we breach? Can we prevent next time?
5. **Document**: Record breach, root cause, remediation in ticket

**Repeated Breaches**
If same category breaches frequently:
- May need more resources
- May need process improvement
- May indicate unrealistic SLA targets
- Escalate to management for review

### 3.6.4 Reporting on Service Levels

**SLA Compliance Report**

```
MAY 2024 SLA PERFORMANCE

Overall Compliance: 94.2% (Target: 95%)

By Priority:
P1 (Critical): 98.5% (11/11 met) ✓
P2 (High): 92.1% (47/51 met)
P3 (Medium): 89.3% (124/139 met)
P4 (Low): 95.8% (91/95 met)

By Category:
Network & Connectivity: 96.2% ✓
Hardware Support: 91.4% 🔴 (needs attention)
Software/Applications: 94.8%
Account & Access: 95.0%

Issues:
- Hardware issues averaging 12 hours (target: 8)
- Root cause: Technician shortage, supply delays
- Plan: Hire contract technician, expedite parts vendor agreement

Recommendation:
Increase hardware support resources to meet targets next month.
```

**Trend Analysis**
- Month-over-month improvement or decline
- Seasonality (end of quarter, year-end busy period)
- Impact of staffing changes or training
- Effect of new tools or processes

**Stakeholder Communication**
- Executive summary for leadership
- Detailed breakdowns for service owners
- Trend analysis for IT managers
- Identification of Tier 1 coaching opportunities

---

## Key Takeaways

1. **Incident Management**: Rapid response and user communication minimizes downtime
2. **Request Fulfillment**: Automation and self-service reduce operational burden
3. **Problem Management**: Root cause analysis prevents recurrence and improves service
4. **Change Management**: Controlled, planned changes reduce incident rates
5. **Configuration Management**: Accurate, current data enables impact analysis and troubleshooting
6. **Service Levels**: Clear targets and monitoring drive accountability

---

## Study Focus

- Define incident vs. request vs. problem
- Explain prioritization matrix and apply to scenarios
- Describe major incident roles and communication
- List steps in change management process
- Identify CI attributes and their uses
- Interpret SLA metrics

---

## Further Reading

- ITIL 4 Incident Management guide
- ITIL 4 Problem Management guide
- ITIL 4 Change Management guide
- Organization's procedures: Incident, Request, Problem, Change, CMDB policies
