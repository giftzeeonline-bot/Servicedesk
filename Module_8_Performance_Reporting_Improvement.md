# Module 8: Performance, Reporting, and Improvement

## Overview
Success in service desk depends on **measuring performance**, understanding what metrics mean, and using data to drive continuous improvement. This module covers KPIs, reporting strategies, feedback mechanisms, and implementing improvements.

---

## 8.1 Key Performance Indicators (KPIs)

### 8.1.1 Operational Metrics

**First Contact Resolution (FCR)**
- **Definition**: Percentage of tickets resolved without escalation
- **Formula**: (Tickets resolved at Tier 1 / Total tickets) × 100
- **Target**: 70-85% (industry standard)
- **Why it matters**: Higher FCR = lower costs, faster resolution, better user experience

**Example**
```
Month: May 2024
Total tickets: 500
Resolved at Tier 1 without escalation: 360
FCR = (360 / 500) × 100 = 72%

Benchmark: Industry average 75%
Assessment: Slightly below average, improvement needed
Action: Identify top escalation categories and train analysts
```

**Response Time (MTTR)**
- **Definition**: Time from ticket creation to first contact with user
- **Target**: By SLA (P1: 15 min, P2: 1 hour, P3: 4 hours, P4: 8 hours)
- **Why**: User waiting too long without acknowledgment gets frustrated

**Example**
```
Ticket #12345 created: 2:00 PM
Analyst contacts user: 2:45 PM
Response time: 45 minutes
SLA target: 1 hour
Result: ✓ Met SLA
```

**Resolution Time (MTTR)**
- **Definition**: Time from ticket creation to closure
- **Formula**: Sum of all resolution times / Number of tickets resolved
- **Target**: By SLA (P1: 4 hours, P2: 8 hours, P3: 24 hours, P4: 5 days)
- **Why**: Longer resolution = longer downtime, more business impact

**Backlog and Queue Health**
- **Open tickets**: How many unresolved tickets exist?
- **Ticket age**: Oldest ticket in queue (risk of SLA breach)
- **Target**: Age <4 hours during business hours
- **Action**: If age rising, reassign or escalate

**Example Dashboard**
```
QUEUE HEALTH - Today 2:30 PM
Open tickets: 38
P1: 2 (oldest: 25 min)
P2: 8 (oldest: 1 hour 15 min)
P3: 18 (oldest: 3 hours 40 min) ⚠️ Approaching 4 hour alert
P4: 10 (oldest: 6 hours) Normal for low priority
```

**Escalation Rate**
- **Definition**: Percentage of Tier 1 tickets escalated to Tier 2+
- **Formula**: (Escalated tickets / Total tickets) × 100
- **Target**: <25% (too high = analysts lack skills; too low = not escalating when needed)
- **Analysis by category**: Which categories escalate most?

**Example**
```
May Escalations by Category:
Email support: 8% (¬ good)
Hardware: 35% (↑ high, training needed?)
Printing: 42% (↑ highest, consider specialization or automation)
Access: 12% (good)

Action: Printer training or third-party repair partnership
```

### 8.1.2 Quality and Satisfaction Metrics

**Customer Satisfaction (CSAT)**
- **Definition**: User rating of support quality (typically 1-5 survey)
- **Formula**: (Satisfied responses / Total responses) × 100
- **Target**: 4.0+ out of 5 (80%+ satisfied)
- **Why**: Happy users = repeat business, word-of-mouth, stronger relationship

**Example Survey**
```
"How satisfied were you with the support you received?"
1 = Very Unsatisfied
2 = Unsatisfied
3 = Neutral
4 = Satisfied
5 = Very Satisfied

May Results:
5 stars: 150 responses (46%) 👍
4 stars: 98 responses (30%) 👍
3 stars: 45 responses (14%)
2 stars: 20 responses (6%) 👎
1 stars: 13 responses (4%) 👎

CSAT = (150 + 98) / 326 = 76% (Below 80% target)
```

**Net Promoter Score (NPS)**
- **Definition**: Would you recommend this service to others?
- **Scale**: 0-10 (10 = highly likely, 0 = not at all)
- **Formula**: % Promoters (9-10) - % Detractors (0-6)
- **Target**: +50 or higher

**Example**
```
NPS Survey Results:
Promoters (9-10): 200 responses (61%)
Passives (7-8): 100 responses (31%)
Detractors (0-6): 26 responses (8%)

NPS = 61 - 8 = +53 ✓ Good

Interpretation: 53% more likely to recommend than criticize
```

**First Response Quality**
- **Definition**: Percentage of initial responses that address the issue
- **Measurement**: QA team reviews ticket notes for completeness
- **Target**: >90% adequate initial response
- **Why**: Poor initial response = more back-and-forth, longer resolution

**Example QA Review**
```
Reviewed 20 random tickets, analyst.notes:

Good (9): Clear problem statement, thorough initial troubleshooting attempted
Marginal (5): Some helpful info, but missing details or next steps unclear
Poor (6): Vague notes, minimal troubleshooting, user confused about next step

Quality Score: (9 / 20) × 100 = 45% ⚠️ Below 90% target

Feedback for analyst: Add clarifying questions, document findings, next steps
```

### 8.1.3 Business Outcome Metrics

**Service Availability / Uptime**
- **Definition**: Percentage of time service is functioning
- **Target**: 99.5-99.9% uptime (27-45 minutes downtime per month max)
- **Formula**: (Uptime / Total time) × 100
- **Why**: Service down = business can't operate

**Example**
```
May 2024 Uptime:
Total hours: 744 hours
Downtime:
- May 3: 2 hours (database maintenance)
- May 15: 1.5 hours (security patch)
- Unplanned: 0.5 hours (accident outage)
Total downtime: 4 hours

Uptime = (740 / 744) × 100 = 99.46% 
SLA target: 99.5% - Missed by 0.04% ⚠️

Action: Review maintenance strategy, unplanned downtime root cause
```

**SLA Compliance**
- **Definition**: Percentage of tickets meeting SLA targets
- **Target**: 95%+ compliance
- **Impacts**: Costs, penalties, reputation

**Example**
```
May 2024 SLA Compliance:
Total tickets: 500
Met SLA: 468
Missed SLA: 32
Compliance = (468 / 500) × 100 = 93.6% (Below 95%)

By Priority:
P1: 15/15 met (100%) ✓
P2: 45/52 met (87%) ⚠️
P3: 312/324 met (96%) ✓
P4: 96/109 met (88%) ⚠️

Action: P2 and P4 categories need attention, resources, or SLA adjustment
```

**Cost per Ticket**
- **Definition**: Total support cost / Number of tickets
- **Formula**: (Annual salaries + tools + overhead) / Annual tickets
- **Target**: Reduce over time through automation and efficiency

**Example**
```
Annual Cost Calculation:
Analyst salaries (10 people): $600,000
Tools/systems: $50,000
Overhead (facilities, equipment): $100,000
Total annual cost: $750,000

Annual tickets resolved: 15,000
Cost per ticket: $750,000 / 15,000 = $50/ticket

Industry benchmark: $35-$60

Status: Within average, opportunity to reduce through automation
```

---

## 8.2 Reporting Best Practices

### 8.2.1 Operational Reporting

**Daily Operational Report**
For team on current shift:

```
SERVICE DESK DAILY STATUS - May 22, 2024

QUEUE HEALTH (Current - 2:30 PM)
Total open: 38 tickets
By priority:
- P1: 2 (oldest: 20 min)
- P2: 7 (oldest: 1 hour)
- P3: 18 (oldest: 3 hours)
- P4: 11 (oldest: 6 hours)

PERFORMANCE (Today to-date)
Tickets closed: 24
Avg response: 50 min
Avg resolution: 5.2 hours
FCR rate: 71%

STAFFING
Scheduled: 8 analysts
Present: 7 (1 out sick)
Impact: Higher than normal queue ages

NOTES
- #12370 and #12399 both P2, escalate if no progress by 3:30 PM
- Hardware queue backed up (3+ hours age), Sarah taking overflow
- Finance department experiencing email issues (1 hour old + check for pattern)

INCIDENTS
None currently major
```

**Weekly Summary**
For management oversight:

```
WEEK ENDING May 24, 2024 - Service Desk Performance

KEY METRICS
Tickets resolved: 118 (target: 120) ✓
Avg response: 52 minutes (target: <60) ✓
Avg resolution: 6.1 hours (target: <8) ✓
FCR rate: 72% (target: 75%) - 3% below target
SLA compliance: 92% (target: 95%) - Monitor closely

MAJOR ISSUES
#12340-12355: Email connectivity issues (12 tickets)
- Root cause identified: ISP routing issue
- Workaround provided to users
- Network team working on permanent fix ETA: Friday
- Impact: All users, 2 hour downtime total

#12400-12415: Printer driver issues (8 tickets)
- Likely caused by Windows Update
- HP driver pending release
- Workaround: Use alternative printer
- Track for pattern automation (Known Error #789)

STAFFING & TRAINING NEEDED
- John Doe: Struggles with printer issues (FCR 50%)
  Action: Assign printer training module
- Team: Email troubleshooting (12 issues in week)
  Action: Create KB article, provide training

RECOMMENDATIONS
1. High escalation rate (28%) - Consider IT assistant training program
2. Email issues trending - Request network team improve monitoring
3. Printer issues - Implement automatic driver updates policy

```

### 8.2.2 Actionable Reporting

**Identifying Trends**

```
MONTHLY TREND ANALYSIS - May 2024

Top 5 Recurring Issues:
1. Password resets: 145 tickets (↑ from 120 in April)
   Action: Promote self-service password portal (could save 100 tickets/month)

2. Printer issues: 87 tickets (↑ from 70)
   Action: Update printer drivers, provide training

3. Wi-Fi connectivity: 62 tickets (→ consistent)
   Action: Network team coverage adequate

4. Software installation: 48 tickets (↓ from 55)
   Action: Self-service portal working, continue

5. Email configuration: 42 tickets (↑ from 30)
   Action: Investigate cause, create KB article

PROCESS IMPROVEMENT OPPORTUNITIES

Opportunity: Reduce password reset burden (145 tickets/month)
Potential Impact: Save $3,000/month (60 tickets × $50/ticket)
Investment: $1,000 (self-service portal promotion)
ROI: 3:1, pay back in 1 month
Recommendation: IMPLEMENT

Opportunity: Reduce email configuration issues (42 tickets)
Potential Impact: Save $2,100/month
Investment: $500 (KB article, email template)
ROI: 4.2:1
Recommendation: IMPLEMENT
```

### 8.2.3 Stakeholder Communication

**Executive Summary** (for leadership)
```
Q2 2024 SERVICE DESK EXECUTIVE SUMMARY

SERVICE HEALTH: ✓ Normal
User satisfaction: 4.1/5 (stable)
SLA compliance: 92% (tracking to meet annual 95%)
Cost per ticket: $50 (within budget)

HIGHLIGHTS
- 6,200 tickets resolved, cost-effective delivery
- Implemented 3 process improvements
- Reduced password reset burden through self-service (15% decrease)
- Email issues resolved through infrastructure upgrade

CHALLENGES
- SLA compliance missed P2 category (87% vs 95% target)
- Need staff augmentation for summer vacation period
- Printer issues trending up (hardware aging?)

OUTLOOK
- Q3 focus: Improve P2 SLA compliance
- Plan: Hire contractor for summer coverage
- Recommend: Refresh printer fleet (ROI 2:1 through support reduction)

BUSINESS IMPACT
Downtime avoided: $45,000 (through rapid incident response)
User satisfaction: Maintained 4.1/5 (strong relationships)
Cost efficiency: Operating at 98% of budget (no overages)
```

**Department-Specific Report** (for department managers)
```
SERVICE DESK SUPPORT BY DEPARTMENT - May 2024

FINANCE (24 tickets, $1,200 cost)
Top issues: Email (8), Access (7), Reports (5)
Avg resolution: 4.2 hours
Satisfaction: 4.3/5 ✓
Staffing note: Finance frequently late with password requests; recommend process review

MARKETING (31 tickets, $1,550 cost)
Top issues: Software (12), Hardware (10), Design tools (5)
Avg resolution: 6.8 hours
Satisfaction: 3.9/5 - Below target
Most common complaint: Long resolution time for design software issues
Recommendation: Consider marketing-specific software specialist

SALES (22 tickets, $1,100 cost)
Top issues: Mobility (platform) (12), CRM (8), Email (2)
Avg resolution: 5.1 hours
Satisfaction: 4.4/5 ✓ Excellent
Note: Sales team quick to report issues, high engagement
```

---

## 8.3 Customer Feedback and Satisfaction

### 8.3.1 Feedback Collection

**Survey Delivery**
- After ticket closure: "How was your support experience?"
- Monthly: "Overall service satisfaction?"
- Quarterly: "What should we improve?"
- Response rate target: 30-40%

**Survey Design**

```
POST-RESOLUTION SURVEY (sent after ticket close)

1. Was your issue resolved? ☐Yes ☐No ☐Partially

2. How would you rate our support? 
   ☐ Very Unsatisfied ☐ Unsatisfied ☐ Neutral ☐ Satisfied ☐ Very Satisfied

3. How quickly did we respond?
   ☐Too slow (>24h) ☐Slow (4-24h) ☐Acceptable (1-4h) ☐Fast (<1h) ☐Very fast (<15m)

4. Was the analyst helpful?
   ☐ Not at all ☐ Somewhat ☐ Neutral ☐ Helpful ☐ Very helpful

5. Would you recommend our service desk?
   ☐ Definitely not ☐ Probably not ☐ Maybe ☐ Probably yes ☐ Definitely yes

6. What could we improve? [Free text]
```

### 8.3.2 Feedback Analysis

**Analyzing Results**

```
May Feedback Summary (250 responses)

Resolution success: 94% resolved, 4% partially, 2% not
→ Good problem-solving, but 2% need investigation

Satisfaction by rating:
5 stars: 46% (very satisfied)
4 stars: 30% (satisfied)
3 stars: 14% (neutral)
2 stars: 6% (unsatisfied)
1 star: 4% (very unsatisfied)
CSAT: 76% (satisfied or above) - Below 80% target

Response speed feedback:
48% "Too slow" or "Slow" complaints
- These mostly P3/P4 (low priority, expected wait)
- P2: All "Acceptable" or better

Analyst helpfulness:
82% "Helpful" or "Very helpful"
Strong performance

NPS: +45 (Promoters 55%, Detractors 10%)
Healthy, room to improve

Top improvement requests:
1. "Faster response for low-priority issues" (understand, but prioritized)
2. "More knowledge base articles" (actionable)
3. "Better email/chat support" (training opportunity)
4. "Explain solutions in plain English" (communication training)
```

### 8.3.3 Continuous Customer Focus

**Closing the Feedback Loop**

When user rates survey 1-2 stars:
```
Email to user:
"Hi Jennifer,

Thank you for taking our survey. We see you were unsatisfied with 
ticket #12370. We'd like to make this right.

Can you tell us specifically what we could have done better?
- Was response too slow?
- Was resolution unclear?
- Did the analyst lack knowledge?
- SomethingPermission else?

We're committed to improving your experience.

Best regards,
IT Service Desk Manager
```

**Implementing Feedback**

```
Feedback: "Explain solutions in plain English"

Action: 
1. Add to analyst training: "Avoid jargon, explain in business terms"
2. Example: Instead of "Flush DNS cache and re-establish SMB session"
   Say: "Clear out the old address information and reconnect to the network"
3. Include in quality reviews

Measurement: 
- Track feedback on "understandable explanation"
- Target: 90%+ rate "Very understandable"
```

---

## 8.4 Continuous Improvement

### 8.4.1 Process Improvement

**Identifying Inefficiencies**

```
Opportunity: Password reset process is 25% of tickets

Current process:
1. User calls
2. Analyst asks security questions (3 min)
3. Analyst creates temporary password (1 min)
4. Analyst sends password (secure method) (1 min)
5. User resets at next logon (async)
Total analyst time: 5 minutes per ticket
Annual volume: 1,750 resets
Annual cost: $7,250 (1,750 × 5 min × $50/hour)

Improvement: Self-service portal
1. User clicks "Forgot password" link (15 sec)
2. User verifies identity (1 min)
3. User sets new password (30 sec)
Total user time: 2 minutes (user does work, not IT)
Analyst time: 0 minutes
Analyst savings: 1,750 × 5 min = 8,750 min = 146 hours/year

Investment:
- Portal software: $5,000/year
- Training/rollout: $2,000

Savings: $7,250/year (analyst time)
Net benefit first year: $7,250 - $7,000 = $250 (plus ongoing savings)
Benefit year 2+: $7,250/year

Recommendation: IMPLEMENT within quarter
```

**Workflow Mapping**

```
CURRENT PRINTER TROUBLESHOOTING

User calls → (1-2 min)
  ↓
Analyst manually checks printer queue → (3-5 min)
  ↓
Asker asks "Have you restarted?" → (1 min)
  ↓
User restarts printer → (2 min)
  ↓
"Can you print test page?" → (1 min)
  ↓
If failed: Escalate to Hardware → (1 min)
  ↓
User waits 2-4 hours for hardware tech

Total time: 11-17 min analyst + user frustration + downtime

IMPROVED PROCESS using automation

Self-service portal → (30 sec)
  ↓
  Automated checks:
  - Printer online? (ping)
  - Drivers installed? (Windows Registry check)
  - Queue stuck? (auto-clear)
  - Suggest common fixes
  ↓
70% of issues resolved auto → User continues working
  ↓
30% escalate to technician
  ↓
Total time: 30 sec user + maybe 1 hour technician
= Much faster, user empowered
= Analyst time freed for complex issues

Implementation:
- Deploy portal (3 months)
- Reduce analyst calls by 30%
- Improve user satisfaction (no waiting)
```

### 8.4.2 Knowledge Improvement

**Building Knowledge Base**

Measure KB impact:
```
April metrics:
- KB articles: 50
- Search hits/month: 500
- Self-resolved (used KB): 12 tickets
- Cost savings: $600/month

Target improvements:
- Increase articles to 75 (update and add)
- Increase hits to 1,000/month (promote usage)
- Self-resolve 30+ tickets from KB
- Cost savings: $1,500/month
- Analyst time freed: 15 hours/month

Strategy:
1. Create top 10 missing articles (for top issues)
2. Train analysts to reference KB in tickets
3. Feature popular articles on support portal
4. Incentivize analyst contributions ($50/article bonus)
```

**Knowledge Sharing**

```
Monthly Knowledge Sharing Meeting:
- Analyst shares new troubleshooting technique
- Q&A on unusual issues encountered
- Training on new tools or systems
- Action: Document findings in KB

Example: Printer driver issue
- Analyst discovered workaround (printer mode setting change)
- Demonstrated solution live
- Team asks clarifying questions
- Document created: "Printer Quality Issues Troubleshooting"
- Added to KB: 15-20 future issues prevented
```

### 8.4.3 Training and Development

**Skills Assessment**

```
Analyst Skills Matrix (May 2024)

Skill | John | Sarah | Mike | Team Gap?
------|------|-------|------|----------
Email | 9/10 | 8/10 | 7/10 | ✓ Excellent
Hardware | 6/10 | 8/10 | 9/10 | ✓ Covered
Printer | 3/10 | 5/10 | 6/10 | 🔴 WEAK AREA
Network | 5/10 | 5/10 | 7/10 | ⚠️ Medium
Database | 4/10 | 3/10 | 5/10 | 🔴 NEED TRAINING

Training Plan:
1. Printer: All team training (highest issue volume)
2. Database: Mike leads, trains others
3. Network: External training for team
```

**Cross-Training**

```
Strengths:
- John: Email expert, can mentor team
- Sarah: Hardware expert, reduce escalations
- Mike: Best troubleshooter, can document process

Development plan:
- John: Learns printer troubleshooting from Mike
- Sarah: Learns network basics from Mike
- Mike: Learns to document procedures (for team learning)

Schedule: 30 min/week peer training
Goal: Reduce skill gaps, increase FCR
```

### 8.4.4 Improvement Measurement

**Tracking Results**

```
IMPROVEMENT TRACKING: Self-Service Password Portal
Implemented: Q2 2024

Metrics BEFORE:
- Password resets: 1,750/year (350/week)
- Analyst time: 8,750 hours/year
- Cost: $7,250/year
- User satisfaction (resets): 3.8/5

Metrics AFTER (3 months):
- Self-service resets: 280/week (80% adoption)
- Remaining analyst resets: 70/week (for complex/locked accounts)
- Analyst time saved: 4,000 hours/quarter = 16,000 hours/year
- Cost saved: $3,000/quarter = $12,000/year
- User satisfaction: 4.3/5 (users like self-service)

Results:
✓ Exceeds projections (80% vs 60% expected auto-resolution)
✓ Significant cost savings ($5,000 more than projected)
✓ Improved user experience (faster, empowered)
✓ Analyst time freed for complex support

ROI: ($12,000 savings / $7,000 investment) = 71% first year, 171% year 2

Recommendation: Roll out to other common requests
(software requests, equipment requests)
```

---

## Key Takeaways

1. **Metrics drive accountability** and identify improvement areas
2. **Reporting must be actionable** with clear implications
3. **Feedback mechanisms** keep focus on user needs
4. **Continuous improvement** compounds over time
5. **Data-driven decisions** beat guessing

---

## Study Focus

- Calculate and interpret CSAT, NPS, FCR metrics
- Create operational and trend reports
- Identify improvement opportunities with ROI
- Analyze feedback for patterns
- Measure improvement results

---

## Further Reading

- IT Metrics handbook
- Service Desk Best Practices
- Continuous Improvement methodologies (Lean, Six Sigma)
- Analytics tools (dashboards, reporting platforms)
