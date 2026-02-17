# Case Study 03: HR Onboarding Orchestration

## 📋 Overview

| Field | Detail |
|-------|--------|
| **Industry** | Technology / SaaS |
| **Client Type** | Growing tech company (500 employees, hiring 30+/month) |
| **Duration** | 5 weeks (discovery to production) |
| **Stack** | Power Automate Cloud, Work Queues, Microsoft Teams, SharePoint, Azure AD |

---

## 🔴 Situation

A rapidly growing tech company was onboarding **30-40 new employees per month**. The HR team of 3 people managed the entire onboarding process, which involved **47 discrete tasks** across 8 departments:

- HR: Contract signing, benefits enrollment, compliance training
- IT: Account creation (Azure AD, email, Teams), hardware provisioning, VPN setup
- Facilities: Badge creation, desk assignment, parking
- Finance: Payroll setup, corporate card
- Manager: Team intro, first-week schedule, buddy assignment
- Security: Background check follow-up, NDA signing
- Legal: IP assignment agreement
- Training: LMS account, mandatory courses assignment

### Pain Points
- **Manual coordination**: HR coordinators spent 3+ hours per new hire sending emails, following up on tasks, updating spreadsheets
- **Dropped tasks**: On average, **12% of onboarding tasks were missed or delayed**, leading to employees starting without email, equipment, or system access
- **No visibility**: Managers had no idea what stage the onboarding was at
- **Inconsistent experience**: Each HR coordinator had their own process — new hires reported vastly different first-week experiences
- **New hire frustration**: Average time to "fully productive" was **18 business days** due to access and setup delays
- **Compliance risk**: 8% of mandatory training modules not completed within the required 30-day window

### Business Impact
- **R$ 22,000/month** in HR coordinator time on onboarding tasks
- **R$ 45,000/month** estimated productivity loss from delayed onboarding (30+ new hires × 3+ days delay average)
- **2 compliance incidents** in the previous year from missed mandatory training

---

## 🎯 Task

Build an automated onboarding orchestration system that:

1. **Triggers** automatically when a new hire is confirmed in the HRIS
2. **Creates** all accounts and provisions all resources automatically where possible
3. **Assigns** manual tasks to responsible departments with deadlines and escalation
4. **Tracks** progress with real-time dashboard
5. **Notifies** relevant stakeholders at each milestone

### Constraints
- Must integrate with BambooHR (HRIS) via API
- Azure AD account creation requires IT security team approval for privileged roles
- Hardware provisioning has 5-day lead time — must trigger early
- Must support 4 different onboarding tracks (Engineering, Sales, Operations, Leadership)
- Must work within existing Microsoft 365 E3 licensing (no premium connectors budget)

---

## ⚙️ Action

### Architecture

```
┌────────────────┐     ┌────────────────────────────────────┐
│  BambooHR      │────▶│  Power Automate Cloud               │
│  (New Hire     │     │                                    │
│   Webhook)     │     │  ┌──────────────────────────────┐  │
└────────────────┘     │  │  Orchestrator Flow            │  │
                       │  │  1. Determine onboarding track│  │
                       │  │  2. Create Work Queue items   │  │
                       │  │  3. Trigger parallel tasks    │  │
                       │  └──────────┬───────────────────┘  │
                       │             │                       │
                       │  ┌──────────▼───────────────────┐  │
                       │  │  Work Queues                  │  │
                       │  │  ├── IT Tasks Queue           │  │
                       │  │  ├── Facilities Queue         │  │
                       │  │  ├── Finance Queue            │  │
                       │  │  └── Manager Queue            │  │
                       │  └──────────┬───────────────────┘  │
                       │             │                       │
                       │  ┌──────────▼───────────────────┐  │
                       │  │  Department Flows             │  │
                       │  │  ├── IT: Azure AD + hardware  │  │
                       │  │  ├── Facilities: badge + desk │  │
                       │  │  ├── Finance: payroll setup   │  │
                       │  │  └── Training: LMS enrollment │  │
                       │  └──────────────────────────────┘  │
                       └──────────┬─────────────────────────┘
                                  │
                       ┌──────────▼──────────────────┐
                       │  SharePoint Tracking List    │
                       │  + Power BI Dashboard        │
                       │  + Teams Notifications       │
                       └─────────────────────────────┘
```

### Phase 1: Onboarding Track Definition (Week 1)

Mapped all 47 tasks into **4 onboarding tracks** with dependencies:

**Engineering Track** (32 tasks):
```
Day -5: Hardware order triggered → IT procurement
Day -3: Azure AD account created → IT security approval
Day -2: GitHub org invite, Jira access, CI/CD credentials
Day -1: Desk assigned, badge printed, welcome kit prepared
Day  0: Welcome email, team intro, buddy assigned
Day  1: Mandatory training modules assigned in LMS
Day  3: Manager 1:1 check-in prompted
Day  5: IT satisfaction survey sent
Day 14: 2-week pulse check survey
Day 30: Compliance training deadline check
```

Each track stored in a **SharePoint configuration list** — allowing HR to modify tracks without touching the automation.

### Phase 2: Work Queue Implementation (Week 2-3)

**Why Work Queues**: Chose Power Automate Work Queues over simple task assignment because:
- Natural **load balancing** across team members
- Built-in **retry and dead-letter** handling
- **Priority ordering** (VIP new hires, leadership track)
- **SLA tracking** with automatic escalation

**Queue Structure**:
- `IT-Onboarding-Queue`: Items for Azure AD, email, hardware, VPN, dev tools
- `Facilities-Queue`: Badge, desk, parking, welcome kit
- `Finance-Queue`: Payroll, benefits, corporate card
- `Manager-Queue`: Buddy assignment, team intro, 1:1 scheduling

Each work queue item includes:
```json
{
  "employee_name": "Maria Silva",
  "employee_id": "EMP-2024-0142",
  "task_type": "CREATE_AZURE_AD",
  "priority": "HIGH",
  "start_date": "2024-03-15",
  "onboarding_track": "ENGINEERING",
  "dependencies_met": true,
  "deadline": "2024-03-12T18:00:00",
  "assigned_to": null
}
```

### Phase 3: Department Automation Flows (Week 3-4)

**IT Automation Flow** (most complex):
1. Worker picks item from `IT-Onboarding-Queue`
2. Based on `task_type`:
   - `CREATE_AZURE_AD`: Graph API call to create user, assign license, add to security groups based on role/department
   - `PROVISION_HARDWARE`: Create ticket in ServiceNow, attach hardware spec based on role
   - `SETUP_DEV_TOOLS`: GitHub org invite, Jira user creation, GitLab runner token generation
3. Updates SharePoint tracking list with completion timestamp
4. Sends Teams message to new hire's manager: "✅ Azure AD account created for Maria Silva"

**Auto-approve Logic**: Standard roles (Developer, Analyst) auto-provisioned. Privileged roles (Admin, Director) route to IT Security team via Teams adaptive card for approval.

### Phase 4: Tracking & Notifications (Week 4-5)

**SharePoint Tracking List** — master status for each onboarding:
- Columns: Employee, Start Date, Track, Overall Status (%), each task status
- Auto-calculated completion percentage
- Conditional formatting: Green (done), Yellow (in progress), Red (overdue)

**Teams Notifications**:
- New hire → Welcome message with first-week schedule, buddy info, links
- Manager → Daily digest of pending tasks for their new hires
- HR → Weekly summary of all active onboardings with blocked items highlighted
- Escalation → If any task is 2+ days overdue, notify department head + HR director

**Manager Dashboard** (Power BI):
- Real-time progress tracker for each new hire
- Department SLA compliance rates
- Historical trend: time-to-productive over months

---

## ✅ Result

### Quantified Outcomes

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| HR coordinator time/new hire | 3.2 hours | 0.45 hours | **86% reduction** |
| Tasks missed or delayed | 12% | 0.8% | **93% reduction** |
| Time to fully productive | 18 business days | 5 business days | **73% faster** |
| Compliance training completion (30-day) | 92% | 99.7% | **Near-perfect** |
| New hire satisfaction score (first week) | 6.2/10 | 9.1/10 | **47% improvement** |
| Accounts ready on Day 1 | 64% | 99.2% | **55% improvement** |

### Financial Impact

- **Annual savings**: R$ 198,000 (HR time) + R$ 432,000 (productivity gains, 30 hires/mo × 13 days saved × R$ 100/day) = **R$ 630,000/year**
- **Implementation cost**: R$ 28,000 (5 weeks development)
- **ROI**: **2,150%** (first year)
- **Payback period**: 14 days

### Qualitative Outcomes

- New hire survey: _"Best onboarding experience I've ever had"_ became a recurring comment
- HR team **eliminated the onboarding coordinator role** — all 3 HR staff now focus on strategic initiatives (culture, retention, L&D)
- **Hiring managers became advocates**: Started requesting the automation team for other HR processes
- Successfully handled a **"batch onboarding" of 45 new hires in one week** during an acquisition integration — previously would have required temporary HR staff
- Onboarding process became a **recruitment differentiator** — mentioned in Glassdoor reviews

---

## 💡 Lessons Learned

1. **Work Queues >> email-based task assignment**: Email notifications have a 40% miss rate for task completion. Work Queues with deadlines and escalation achieved 99.2%
2. **Configuration over code**: Storing onboarding tracks in SharePoint lists instead of hardcoding allowed HR to add a "Remote International" track without developer involvement
3. **Day -5 is where onboarding starts**: The biggest improvement came from triggering hardware and account provisioning 5 days before start date
4. **Manager engagement is the multiplier**: The automated 1:1 reminders and buddy assignment prompts had the highest correlation with new hire satisfaction
5. **Graph API is powerful but requires careful permission scoping**: Initially requested too-broad Azure AD permissions — security team pushed back. Solution: minimum viable permissions per task type
