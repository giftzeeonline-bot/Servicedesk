# Module 7: Troubleshooting and Problem Solving

## Overview
Effective troubleshooting combines logic, methodology, and persistence. This module teaches structured approaches, common scenarios, root cause analysis techniques, and escalation strategies to resolve issues systematically.

---

## 7.1 Troubleshooting Methodologies

### 7.1.1 Structured Approach

**Step 1: Gather Information**
Before diagnosing, understand the problem completely:

**Questions to Ask**
- "What were you doing when this happened?"
- "What error message did you see?" (exact wording)
- "When did this start?" (help identify cause)
- "Does this happen every time or intermittently?"
- "What have you already tried?"
- "How is this impacting your work?" (understand urgency)

**Take Notes**
- Problem statement
- Impact and any error codes
- User's environment (OS, software versions)
- Recent changes (updates, new software)

**Example Issue**
```
Problem: "Can't open email attachment"
Bad info: IT has no useful details
Good info:
- Type of file: PDF
- Email client: Outlook 2021
- Error: "Cannot open file type"
- When: Just started today
- Already tried: Downloading to desktop, different email
- Impact: Can't access critical contract review
```

**Step 2: Define the Problem Clearly**
Restate problem in technical terms:
- Not: "It doesn't work"
- Yes: "Excel file crashes on launch with error 'Unspecified error 0x80004005'"

**Step 3: Reproduce the Issue**

**If possible**, have user reproduce while you help:
- "Open Excel and try opening that file again while I'm on remote"
- Observe the exact sequence
- Note any error messages
- Helps eliminate one-off issues

**Step 4: Isolate Variables**

Test systematically to narrow down cause:

**Software crash example**
```
Question: Is the problem with the software or the file?

Test 1: Try creating new document in the application
Result: Works fine
Conclusion: Software is fine, issue with the file

Test 2: Try opening the problematic file in a different application
Result: Opens fine
Conclusion: Issue is application-file incompatibility

Cause: Application corruption or file format issue
Solution: Repair application or convert file format
```

**Network issue example**
```
Question: Is it the Wi-Fi, the device, or the network?

Test 1: Can you ping the gateway?
Result: YES
Conclusion: Device has network access

Test 2: Can you access other websites?
Result: YES
Conclusion: Network is working

Test 3: Is it just this one website?
Result: YES
Conclusion: Website issue, not network issue
```

**Step 5: Form Hypothesis**
Based on evidence, what's the likely cause?

Not: "Maybe it's a malware... or aliens... or cosmic rays"
Yes: "Likely cause is corrupted driver based on hardware detection failure"

**Step 6: Test Hypothesis**
- Implement fix that targets the hypothesis
- Observe results
- Document what worked or didn't

**Step 7: Verify Resolution**
- Have user perform the original action
- Confirm it works completely
- Ask: "Is everything working as expected now?"

**Step 8: Document and Close**
- Complete resolution in ticket
- Note root cause and fix applied
- Add to knowledge base if helpful for others

### 7.1.2 Diagnostic Tools and Techniques

**Windows Diagnostics**

**Task Manager** (Ctrl+Shift+Esc)
- See which applications use CPU, memory, disk
- End unresponsive applications
- View startup programs

**Command Prompt**
```
ipconfig: Show IP, gateway, DNS
Device Manager: Hardware status and drivers
Services (services.msc): Running services status
Event Viewer: System logs and errors
System Information (msinfo32): Hardware details
Disk Management: Partitions and disk space
Registry Editor (regedit): System settings (advanced)
```

**PowerShell**
```
Get-ComputerInfo: System details
Test-NetConnection IP: Check connectivity
Get-Service: Service status
```

**macOS Diagnostics**

**System Preferences**
```
System Report: Hardware details
Activity Monitor: Running processes
Disk Utility: Disk errors and repairs
```

**Terminal Commands**
```
system_profiler: Hardware and software details
diskutil: Disk operations
softwareupdate: Update status
```

**Log Analysis**
- **Windows**: Event Viewer
- **macOS**: Console.app
- **Linux**: /var/log/ directory
- Error codes: Search manufacturer website

### 7.1.3 Documentation During Troubleshooting

**Ticket Notes Template**

```
INITIAL INFO
User: [Name]
Device: [Computer name/model]
OS: [Windows 10 Build 19045]
Problem: [Clear statement]
Impact: [Who, what, timeline]

TROUBLESHOOTING STEPS
Step 1: [Action taken]
Result: [What happened]

Step 2: [Next action]
Result: [Observation]

Diagnosis: [Root cause identified]

RESOLUTION
Action: [Fix applied]
Verification: [Confirmed working]
Root Cause: [Why it happened]

KNOWLEDGE BASE
Related KB: [Article #, if applicable]
New KB: [Should create article for this]

TIME LOG
Start: 2:15 PM
Resolution: 3:05 PM
Total: 50 minutes
```

**Continuous Updates**
- Keep ticket current as you investigate
- Users and escalators can see progress
- Helpful for shift handover if not resolved

### 7.1.4 Avoiding Common Pitfalls

**Pitfall: Assumption**
- Don't assume: "User must have clicked wrong button"
- Do ask: "Walk me through exactly what you did"

**Pitfall: Blame-chasing**
- Focus on solution, not whose fault
- Not: "This is a terrible infrastructure design"
- Yes: "Workaround: Use wired connection instead of Wi-Fi"

**Pitfall: Incomplete Testing**
- Don't assume one test proves the issue
- Test multiple scenarios
- Example: "Email works from Outlook but what about web access?"

**Pitfall: Disrespecting User Time**
- Ask permission before doing time-consuming tests
- Set expectations: "This next step takes 15 minutes"
- Offer alternatives if inconvenient

**Pitfall: Technical Jargon**
- Explain in user-friendly terms
- Not: "We need to flush the DNS cache"
- Yes: "I'll clear your internet's 'address book' so it gets fresh addresses"

---

## 7.2 Common Service Desk Scenarios

### 7.2.1 Authentication and Logon Issues

**Can't Log In to Computer**

**Diagnosis**
- Is it Windows logon, domain, or application?
- All accounts or just one?
- Caps Lock on?
- Recent password change?

**Solutions**
- P1: Local account works but domain account doesn't → Domain issue
  - Try restarting computer (AD time sync)
  - If still fails: Reset password or rejoin domain
- P2: All accounts fail → Hardware/OS issue
  - Boot into Safe Mode
  - Check disk space
  - Check Event Viewer for errors

**Account Locked**
- Too many failed login attempts
- Action: Unlock in Active Directory (IT admin only)
- User tries again with password
- If keeps happening: Check password caps lock, update if forgotten

### 7.2.2 Network and Access Issues

**Can't Connect to Wi-Fi**

**Diagnosis Steps**
1. Wi-Fi turned on? (not airplane mode)
2. See network in list? (if not, network hidden)
3. Correct password? (case-sensitive)
4. Can connect to different network? (rule out device issue)

**Solutions**
- Forget network and reconnect
- Restart Wi-Fi adapter
- Update network drivers
- Try Ethernet (wired) to confirm device works
- Escalate if still not working

**VPN Connection Failing**

**Diagnosis**
- Can you access any other services? (test internet)
- Is VPN service running? (check system services)
- Correct credentials?
- Firewall blocking? (check with IT)

**Solutions**
- Restart VPN client
- Reinstall VPN client if corrupted
- Check credentials (case-sensitive
- Escalate to network team

**Can't Access Specific Service** (database, file share, application)

**Diagnosis**
- Can you access other services? (system works generally)
- Is the service down? (check status page)
- Do other users access it? (isolated to you?)
- Changed your password recently? (relogin required)

**Solutions**
- Restart computer (reconnect to services)
- Relog out/in to application
- Check your permissions (you're in the right group?)
- Escalate to service owner if others can access but you can't

### 7.2.3 Application and System Errors

**Application Crashes**

**Get exact error**
- What message appears?
- Note exact error code
- Try to get screenshot if possible
- Search error code: Often finds solutions

**Solve common crashes**
- Restart application
- Restart computer
- Check for application updates
- Uninstall/reinstall if serious
- Escalate if unresolved

**Slow Performance** (computer, application, website)

**Diagnosis**
- Check what's using resources
- Task Manager: CPU, memory, disk usage
- Is application running other processes in background?

**Solutions**
- Close unnecessary applications
- Restart to free memory
- Check disk space (need 10% + free)
- Update application
- Escalate if hardware upgrade needed

**Blue Screen of Death (BSOD) / Kernel Panic**

**Immediate**
- Note the error code (take photo if you can)
- Provide hardware details
- When did it start?
- What were you doing?

**Action**
- This is serious error, escalate immediately
- Likely hardware or critical driver issue
- User may need loaner device
- System may need repair/rebuild

### 7.2.4 Device and Peripheral Issues

**Printer Not Responding** (most common issue)

**Diagnosis**
1. Is printer on? (lights, sounds?)
2. Can you ping it? (network printers: ping IP)
3. Is there a USB cable for USB printers?
4. Any error messages on printer screen?

**Solutions**
- Restart printer (20-30 seconds)
- Remove stuck print jobs (print queue reset)
- Reseat cables firmly
- Update printer drivers
- Re-add printer in operating system

**Keyboard/Mouse Not Working**

**USB**
- Try different USB port
- Check if device detected in Device Manager
- Restart computer

**Wireless**
- Batteries charged?
- Reset device (if has button)
- Re-pair with receiver
- Update drivers

**Monitor No Image**

**Check cables**
- Is monitor power cable connected?
- Is video cable (HDMI, DisplayPort) firmly seated?
- Try different cable if available

**Check system**
- Is computer on? (listen for fan, see lights)
- Does monitor receive signal? (logo, no signal message?)
- Restart computer

**Mobile Device Issues**

**Can't Connect to Company Wi-Fi**
- Mobile Wi-Fi setup different from desktop
- Send profile via email (IT may provide)
- Settings → Wi-Fi → Forget network → Reconnect
- Restart device

**Can't Access Email**
- Check connection (Wi-Fi or cellular)
- Verify email address and password
- For Office 365: Might need app-specific password
- Remove and re-add account

---

## 7.3 Root Cause Analysis Techniques

### 7.3.1 5 Whys Analysis

**Methodology**
Ask "why" up to 5 times to get past symptoms to root cause:

**Example 1: Printer Not Working**
```
Issue: Users can't print to office printer

Why 1: Printer not connecting to network
→ Network port unplugged after maintenance

Why 2: Network port was unplugged
→ Facilities team disconnected wrong device during cable cleanup

Why 3: Wrong device disconnected
→ Server labels were unclear

Why 4: Labels were unclear
→ Never implemented labeling standard

Root Cause: Lack of server/equipment labeling standard

Solution: Implement clear, consistent labeling for all equipment
Prevent: Train staff on labeling, document procedures
```

**Example 2: Application Keeps Crashing**
```
Issue: SAP application crashes randomly

Why 1: Application memory leak detected
→ Application using 2GB RAM (max is 1GB allocated)

Why 2: Why is memory requirement exceeded?
→ Recent update added new feature with memory inefficiency

Why 3: How was update tested?
→ Not tested on older hardware, only on new laptops

Why 4: Why weren't older laptops included in testing?
→ Outdated testing methodology

Root Cause: Testing doesn't cover minimum configured hardware

Solution: Update testing to include min and max hardware configs
Prevention: Define hardware requirements before updates
```

**Key Tips**
- Stop when you find the true root cause
- Won't always be exactly 5 whys (may be 3 or 7)
- Goal is genuine cause, not just "human error"
- Use for recurring problems

### 7.3.2 Fishbone Diagram

**Technique** (Ishikawa Diagram)
Organize potential causes by category to identify root cause:

```
                    ISSUE: Poor Print Quality

  Hardware              Software              Environment
    /                     /                        /
 Toner               Printer Driver         Temperature
 --Low toner      --Missing updates      --Too hot/cold
 --Wrong type     --Corrupted driver      --Humidity
                  --Old driver            --Dust
 Print Head         
 --Dirty           Configuration          Supplies
 --Damaged        --DPI settings          --Paper quality
 --Old            --Color settings       --Wrong media
                  --Compression           --Humidity

Each category has potential causes:
- Which is most likely?
- Which should we test first?
```

**Brainstorm Process**
1. Write issue/problem in the center
2. Draw main categories as bones
3. List potential causes under each
4. Discuss which are most likely
5. Test top candidates

### 7.3.3 Trend and Pattern Analysis

**Recognizing Patterns**

**Recurring Issue**
```
Tickets:
#12340: Marketing user - can't access shared drive (Time: 2:15 PM)
#12355: Finance user - can't access shared drive (Time: 2:20 PM)
#12370: Sales user - can't access shared drive (Time: 2:25 PM)

Pattern: Multiple users, same service, within 10 minutes
→ Not individual permission issue (would be isolated)
→ Likely: Service down, connection issue, or network problem
```

**Time-Based Pattern**
```
Tickets #12300-#12350: All password reset requests
Time: Between 5-6 PM daily
Pattern: Recurring at end of day

Hypothesis: Users remember password before commute home
Or: Batch process resets passwords daily

Solution: Implement 24-hour password reminder, reduce confusion
```

**Spike in Issues**

```
March: 20 authentication failures
April: 22 authentication failures
May: 45 authentication failures (↑ 100% spike)

Cause: May involved AD password policy change
Solution: Update password policy, train users

Prevention: Communicate policy changes, provide transition period
```

**Category Trends**
```
Printer issues: 40% of tickets (highest)
Hardware: 20%
Software: 18%
Access: 12%
Network: 10%

Solution: Focus training on printer troubleshooting
Business case: Reduce printer issues = more time for complex work
```

### 7.3.4 Known Error and Workaround Documentation

**Creating Known Error Record**

When you find recurring issue:
1. **Document it**
   - Issue: Clear description
   - Symptoms: How does user know?
   - Root cause: Why does it happen?
   - Workaround: Temporary fix (if available)
   - Status: Open (not resolved yet)

2. **Example Known Error**
```
Issue: MS Excel crashes when opening files from OneDrive

Symptoms: User opens OneDrive file in Excel, crashes within 30 seconds
Affected: Excel versions 2016-2019 with OneDrive sync enabled
Root Cause: Sync conflict with Excel auto-recovery

Workaround:
1. Disable OneDrive sync temporarily
2. Open file in Office 365 online version
3. Make changes
4. Download and sync

Status: Open, waiting for Microsoft patch
Estimated Resolution: June 2024 (MS Office update)
Discovered: May 2024
Last Updated: May 15, 2024, 10:00 AM
KB Article: #789 (Excel OneDrive Crashes)
```

3 **Share with team**
- Add to knowledge base
- Train analysts on workaround
- Set expectations with users

**Updating Known Error**
- When permanent fix deployed: Mark as resolved
- Remove or archive old known errors
- Reference in new solution articles

---

## 7.4 Escalation and Collaboration

### 7.4.1 Escalation Criteria

**When to Escalate**

**Priority-Based**
- P1 (Critical): Escalate immediately
- P2 (High): Escalate if not resolved in 1 hour
- P3 (Medium): Escalate if not resolved in 4 hours
- P4 (Low): Escalate if not resolved in 1 day

**Complexity-Based**
- Issue requires specialized technical skills beyond analyst level
- Multiple system or application involved
- Requires access analyst doesn't have

**Authority-Based**
- Requires management decision
- Security/compliance implications
- Policy exception or approval needed

**Time-Based**
- Investigation lasting longer than expected
- Awaiting response from other team

### 7.4.2 Handoff Preparation

**Before Escalating**

**Gather Information**
- Exact issue description
- Troubleshooting already completed
- User details and contact
- Error codes or messages
- System/equipment details

**Document Completely**
```
ESCALATION HANDOFF

FROM: John (Service Desk)
TO: Database Team
PRIORITY: P2 (1 hour remaining)
TICKET: #12345

ISSUE:
User cannot connect to financial database via application.
Error: "No connection to server. Timeout after 30 seconds"

ENVIRONMENT:
- User: Jane Smith, Finance
- Application: SAP Crystal Reports v4.2
- Database: Oracle Financial System
- User's network: Corporate Wi-Fi
- User's device: Dell laptop, Windows 10

TROUBLESHOOTING COMPLETED:
✓ User credentials verified (fresh password reset)
✓ User in correct AD group
✓ Network connectivity confirmed (can ping server)
✓ Application updated to latest version
✓ Tested on different user account: WORKS
✓ Tested on different device: WORKS
Result: Issue specific to this user's device

HYPOTHESIS:
Likely corrupted application cache or database connection config

NEXT STEPS NEEDED:
Need application specialists to:
1. Check user's connection config
2. Clear application cache
3. Rebuild data connection string if needed

CONTACT:
Jane: jane.smith@company.com, x1234
Also reachable: 3-5 PM only today
```

**Share Access**
- Give account info to investigate (if permitted)
- Provide remote access if user available
- Set expectations for timeline

### 7.4.3 Collaboration with Specialists

**Joint Troubleshooting**
- Analyst provides user perspective and context
- Specialist provides technical expertise
- Work together on diagnostic steps
- Communicate findings in real-time

**Different Team Types**

**Application Owner**
- Deep knowledge of specific application
- May need to access application servers
- Can provide logs, configuration details
- May suggest application-specific troubleshooting

**Network/Infrastructure Team**
- Network connectivity and routing
- Firewall and proxy settings
- VPN and remote access
- Server and storage systems

**Security Team**
- Any suspected security incidents
- Account compromise or unauthorized access
- Malware/antivirus findings
- Permission and access control

### 7.4.4 Follow-up and Resolution Verification

**During Escalation**
- Check status every 4 hours (P2/P3)
- Keep user informed of progress
- Escalate if approaching SLA breach

**After Resolution**
- Escalated team provides solution
- Verify user can perform original action
- Confirm issue completely resolved
- Document resolution in ticket

**Closure Process**
```
Ticket Closure Checklist:

□ Issue completely resolved
□ User confirmed resolution works
□ Root cause identified and documented
□ Knowledge base updated (if applicable)
□ Survey sent to user
□ Team leads notified of major issues
□ Lessons learned documented
□ Ticket marked closed with resolution code
```

**Post-Resolution**
- If related to system or process issue: Reference for future
- If training need identified: Escalate to manager
- If recurring issue: Create known error and process improvement

---

## Key Takeaways

1. **Methodology* guides systematic troubleshooting
2. **Information gathering** is critical before diagnosis
3. **Isolation testing** narrows down root cause
4. **Root cause analysis** prevents recurrence
5. **Proper escalation** ensures complex issues get expert help
6. **Documentation** supports learning and continuous improvement

---

## Study Focus

- Apply 5 Whys to a scenario
- Create fishbone diagram for an issue
- Identify when to escalate
- Prepare complete handoff notes
- Recognize patterns in ticket trends
- Document troubleshooting steps clearly

---

## Further Reading

- ITIL Problem Management guide
- Root Cause Analysis techniques
- System troubleshooting guides (OS, applications specific)
- Organization's escalation procedures
- Industry case studies (incident post-mortems)
