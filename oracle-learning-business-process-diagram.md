# Oracle Learning Cloud Business Process Diagram

## Scope

This Business Process Diagram covers Oracle Fusion Learning / Oracle Learning Cloud from foundational setup through catalog creation, learner enrollment, mandatory assignment, completion, certification, renewal, and reporting.

Primary roles:

- Learner
- Line Manager
- Learning Administrator
- System: Oracle Learning

Key Oracle terms used:

- Learning Catalog
- Course
- Offering
- Learning Activity
- Specialization
- Learning Assignment
- Learning Initiative
- Access Group
- Default Access
- Learning Request
- Transaction Console
- Completion Certificate
- Process Learning Records
- Process User Access
- Oracle Transactional Business Intelligence

## Business Process Diagram

```mermaid
flowchart LR
  Start((Start: Learning need identified))
  End((End: Learning completed, certified, renewed, and reported))

  subgraph LA[Learning Administrator]
    LA1[Configure Oracle Learning setup: profile options, lookups, descriptive flexfields, security roles]
    LA2[Configure approvals and notifications: Transaction Console, BPM task notifications, Alerts Composer]
    LA3[Configure catalog resources: instructors, classrooms, training suppliers, virtual classroom providers, external content]
    LA4[Create or maintain learning item: Course, Offering, Activities, Specialization, Community]
    LA5[Define catalog administration profile, publish dates, default access, access groups, prerequisites, skills, outcomes]
    LA6[Publish learning item to Learning Catalog]
    LA7[Create Learning Assignment or Learning Initiative for required, voluntary, or recommended learning]
    LA8[Select learner audience: person, person number list, analysis report criteria, learning assignment criteria, organization chart criteria, person criteria]
    LA9[Set assignment details: start date, due date, required or voluntary, validity period, expiration, renewal, assignment rules]
    LA10[Monitor assignments, approvals, waitlists, progress, exceptions, and mass actions]
    LA11[Configure completion certificate defaults and BI Publisher certificate template]
    LA12[Review analytics and take action: reminders, reassignment, bypass completion, withdrawal, catalog update]
  end

  subgraph SYS[System: Oracle Learning]
    S1[Apply setup controls: security, profile options, background process configuration]
    S2[Process User Access evaluates global and local Access Groups and learner visibility]
    S3[Catalog search and browse exposes Detail View, Summary View, or No Access based on access priority]
    S4{Learner eligible by access, prerequisites, and publish dates?}
    S5{Enrollment or request path?}
    S6{Approval required?}
    S7[Route Learning Request approval using Transaction Console rules]
    S8{Approved?}
    S9{Capacity available for selected Offering?}
    S10[Create or update Learning Assignment status: Requested, Pending Prerequisites, Waitlisted, Pending Seat Acceptance, Not Started, In Progress]
    S11[Send notifications, alerts, calendar invites, observer tasks, and manager/learner messages]
    S12[Track activity attempts: online content, ILT/VILT attendance, assessments, evaluations, observation checklists]
    S13{Required activities completed and passing criteria met?}
    S14{Required evaluation or completion approval pending?}
    S15[Set assignment to Completed or Bypass Completed; update learning history and outcomes where configured]
    S16{Validity expires or renewal cycle due?}
    S17[Process Learning Records expands and reconciles Learning Initiatives; creates, withdraws, or renews assignments]
    S18[Expose completion certificates and OTBI/REST reporting data]
  end

  subgraph LRN[Learner]
    L1[Search or browse Learning Catalog: Featured, Recommended, Category Views, My Learning]
    L2[Open learning details and review syllabus, outcomes, prerequisites, offerings, price, capacity, and access]
    L3[Enroll in Course or Offering, request learning, join waitlist, or request noncatalog learning]
    L4[Accept available seat if status is Pending Seat Acceptance]
    L5[Complete required Learning Activities: content, ILT/VILT, assessment, checklist, evaluation]
    L6[View transcript, learning history, status, completion certificate, and renewal assignment]
  end

  subgraph MGR[Line Manager]
    M1[Recommend or assign learning to team as required or voluntary]
    M2[Approve learning request, withdrawal, or completion when configured]
    M3[Track team learning by learner, item, status, type, and due date]
    M4[Record external learning or download team learning details where permitted]
  end

  Start --> LA1 --> S1
  S1 --> LA2 --> LA3 --> LA4 --> LA5 --> LA6 --> S2 --> S3

  S3 --> L1 --> L2 --> S4
  S4 -- No --> L2
  S4 -- Yes --> L3 --> S5

  M1 --> S5
  LA7 --> LA8 --> LA9 --> S17 --> S10

  S5 -- Direct self-enrollment or admin/manager assignment --> S9
  S5 -- Requested access or noncatalog request --> S6
  S6 -- Yes --> S7 --> M2 --> S8
  S6 -- No --> S9
  S8 -- Rejected --> S10
  S8 -- Approved --> S9

  S9 -- No, capacity full --> S10 --> S11
  S10 -- Waitlisted, seat opens --> L4 --> S9
  S9 -- Yes --> S10 --> S11 --> L5 --> S12 --> S13
  S13 -- No --> S10
  S13 -- Yes --> S14
  S14 -- Yes --> S11 --> M2 --> S15
  S14 -- No --> S15

  S15 --> LA11 --> S18 --> L6
  S15 --> S16
  S16 -- No --> M3 --> LA12 --> End
  S16 -- Yes --> S17 --> S10
  M3 --> LA12
  M4 --> S18
```

## Modular Process Blocks

### 1. Learning Administration Setup

The implementation team and learning administrators configure Oracle Learning before business use. Setup includes profile options, learning lookups, descriptive flexfields, security roles, approval rules, BPM notifications, Alerts Composer, background processing, external content providers, virtual classroom providers, instructors, classrooms, training suppliers, and certificate privileges.

Inputs:

- Oracle Learning implementation decisions
- Security roles and privileges
- Profile option values
- Approval policy
- Notification and alert requirements
- External content or virtual classroom provider details

Outputs:

- Enabled Oracle Learning work area
- Configured approvals and notifications
- Available catalog resources
- Scheduled and manually controlled background processes

Key system touchpoints:

- Setup and Maintenance
- Transaction Console
- BPM task notifications
- Alerts Composer
- HCM security
- Scheduled Processes

### 2. Course Creation and Catalog Management

The learning administrator creates learning catalog content using Oracle Learning item structures. A course defines requirements, outcomes, syllabus, skills, prerequisites, and one or more offerings. An offering defines the delivery method such as self-paced, instructor-led, virtual instructor-led, or blended. Activities represent the actual work learners complete, such as content, ILT sessions, assessments, evaluations, or observation checklists. A specialization groups multiple courses or learning activities toward a broader outcome.

Inputs:

- Course title, syllabus, short description, expected effort, publish dates
- Offering title, delivery mode, start and end dates, language, classroom, facilitator type, coordinator
- Activities, required or optional flags, sequencing rules, assessments, evaluations
- Communities, catalog administration profile, access groups
- Related, prerequisite, and outcome skills and qualifications

Outputs:

- Published Course, Offering, Activity, Specialization, or Community
- Catalog visibility rules
- Enrollment behavior through Default Access and Access Groups
- Searchable learning outcomes and catalog metadata

Best-practice notes:

- Use Course for the learning objective and Offering for the delivery method.
- Use required and optional activities to control completion logic.
- Use Access Groups and catalog administration profiles to avoid duplicating courses for different audiences.
- Use outcome skills and qualifications only where completion should update the learner profile.

### 3. Learner Enrollment

Learners search or browse the catalog through Featured, Recommended, Category Views, or My Learning. Oracle Learning evaluates access priority in this order: access group rules, explicit Access tab learner sets, then Default Access. Depending on the configuration, the learner can enroll directly, request approval, see only a summary, or have no catalog access.

Inputs:

- Catalog item visibility
- Default Access setting: Active, Requested, Request Approved, or None
- Access Group membership and priority
- Prerequisite skills or qualifications
- Offering capacity rules and waitlist setting

Outputs:

- Learning Assignment created or updated
- Status such as Requested, Pending Prerequisites, Waitlisted, Pending Seat Acceptance, Not Started, or In Progress
- Learner and manager notifications

Decision points:

- Is the learner allowed to see details or only summary?
- Are prerequisites met?
- Is approval required?
- Is offering capacity available?
- Does the learner need to accept a newly available seat?

### 4. Approval Workflow

Oracle Learning approvals are configured in the Transaction Console. Approval rules can apply to learning requests, noncatalog learning completion, withdrawal, learner-created content, learning incidents, and observation checklists. Approvers can be routed through management hierarchy, representatives, approval groups, named users, or self auto approval.

Inputs:

- Learning request transaction payload
- Approval rule conditions
- Approver routing configuration
- BPM task notification setup

Outputs:

- Approved, rejected, or pending transaction
- Learning Assignment status update
- Informational or action-required notifications

Common bottlenecks:

- Overuse of manual approval for low-risk voluntary learning
- Missing approver routing by area of responsibility
- Approval after capacity checks, causing learners to be approved but still waitlisted

### 5. Mandatory or Compliance Assignment

Learning administrators assign mandatory training using Learning Assignments or Learning Initiatives. Learning Assignments are direct assignment actions. Learning Initiatives automatically add, withdraw, or renew learners based on defined audience criteria. Oracle Learning uses Process Learning Records to expand and reconcile initiative audiences.

Inputs:

- Required learning policy
- Learner criteria such as person, person number list, analysis report criteria, organization chart criteria, assignment criteria, or person criteria
- Start date, due date, ongoing due date, validity period, expiration, renewal settings
- Assignment type: Required, Voluntary, or Recommendation

Outputs:

- Required Learning Assignments with due dates
- Notifications and alerts to learners and line managers
- Reconciliation of learners who enter or leave the target audience

Best-practice notes:

- Use Learning Initiatives for recurring compliance and dynamic populations.
- Use analysis report criteria for auditable audience logic.
- Use relative ongoing due dates for new learners who enter a population after initiative launch.

### 6. Completion Tracking

Oracle Learning tracks learner progress through activity attempts and assignment statuses. Learners move from Not Started to In Progress and then Completed when all required activities and passing criteria are satisfied. Required evaluations can hold the assignment at Pending Required Evaluation. Noncatalog learning can require completion approval before it appears as completed.

Inputs:

- Required activity completion rules
- Assessment scores and attempts
- Attendance or self-mark-complete rules
- Evaluation configuration
- Observation checklist completion

Outputs:

- Completed, Bypass Completed, Not Passed, Withdrawn, Request Rejected, or Exempted assignment status
- Learning history and transcript update
- Optional update to person profile for outcome skills and qualifications
- Reporting data for OTBI and REST APIs

Decision points:

- Were all required activities completed?
- Did the learner meet passing criteria?
- Is a required evaluation pending?
- Is completion approval required for noncatalog learning?

### 7. Certification and Renewal

When completion certificate defaults are configured, learners and managers can download certificates for Course, Specialization, and legacy item assignments with Completed or Bypass Completed status. For required learning, administrators can configure validity periods, expiration, and course renewal. Oracle Learning can renew assignments based on cycle and completion rules.

Inputs:

- Certificate completion defaults
- BI Publisher certificate template
- Assignment completion status
- Required learning validity and expiration rules
- Renewal and reassignment conflict rules

Outputs:

- Downloadable completion certificate
- Valid completion record
- Renewal assignment when validity expires or the renewal cycle is reached

Decision points:

- Is the assignment status Completed or Bypass Completed?
- Has certificate printing been enabled?
- Does the required assignment have expiration or renewal rules?
- Should an existing completion exempt, renew, or conflict with reassignment?

### 8. Reporting and Analytics

Line managers track team learning in My Team > Learning. Learning administrators monitor assignments, approvals, capacity, waitlists, learner progress, completion, exceptions, and history in Learning Assignments and related pages. Oracle Transactional Business Intelligence supports reporting on assignment status, substatus, learner audience, item details, and completion data. Team data can also be downloaded to Microsoft Excel where permitted.

Inputs:

- Learning assignment statuses and substatuses
- Learning item metadata
- Due dates, completion dates, validity periods
- Learner and manager hierarchy
- OTBI subject areas and saved analyses

Outputs:

- Compliance progress views
- Team learning status
- Exception and overdue lists
- Learning assignment exports
- Analytics for catalog effectiveness and capacity demand

## Inputs and Outputs by Step

| Step | Role | Input | Output |
|---|---|---|---|
| Configure Oracle Learning | Learning Administrator | Implementation decisions, security, profile options | Enabled learning setup and governance |
| Configure approvals | Learning Administrator / System | Approval policy, transaction payload attributes | Transaction Console approval rules and BPM notifications |
| Configure resources | Learning Administrator | Instructors, classrooms, suppliers, providers, content | Catalog resources available for offerings |
| Create learning item | Learning Administrator | Course, offering, activity, specialization details | Draft learning catalog item |
| Define access and rules | Learning Administrator / System | Access groups, default access, prerequisites, capacity, publish dates | Controlled catalog visibility and enrollment behavior |
| Publish catalog item | Learning Administrator / System | Completed catalog configuration | Searchable or targeted learning item |
| Search and enroll | Learner / System | Catalog access, prerequisites, approval rules | Learning Assignment created or requested |
| Approve request | Line Manager / System | Learning request, configured approver route | Approved, rejected, or pending assignment |
| Assign mandatory learning | Learning Administrator / System | Audience criteria, due dates, validity, renewal | Required Learning Assignment or Learning Initiative |
| Complete activities | Learner / System | Content, ILT/VILT, assessments, evaluations, checklists | Assignment progress and completion status |
| Issue certificate | System / Learner | Completed or Bypass Completed status, certificate defaults | Downloadable completion certificate |
| Renew and report | System / Learning Administrator / Line Manager | Validity expiration, assignment history, status data | Renewal assignment, compliance dashboard, analytics |

## Integration Touchpoints

| Touchpoint | Purpose |
|---|---|
| HCM person and assignment data | Drives learner eligibility, manager hierarchy, organization chart criteria, and person criteria |
| Talent profile | Supports prerequisite, related, and outcome skills and qualifications |
| Transaction Console | Controls approval rules for Learning Request, withdrawal, completion, item contribution, incident, and observation checklist workflows |
| BPM notifications and Alerts Composer | Sends action-required and informational notifications |
| Scheduled Processes | Runs Process Learning Records, Process User Access, learning alerts, assignment status reconciliation, and provider sync |
| External content providers | Supplies online learning content and status data where integrated |
| Virtual classroom providers | Creates and syncs ILT/VILT meeting sessions and join links |
| BI Publisher | Provides completion certificate templates |
| Oracle Transactional Business Intelligence | Provides reporting and analysis over learning assignments, statuses, and outcomes |
| HCM Data Loader | Supports historical assignment loads, migration, and selected administrative corrections |

## Assumptions

- The BPD assumes Oracle Learning is implemented in Oracle Fusion Cloud HCM with standard Learning security roles and Learning work area access.
- Approval workflows are optional and depend on Transaction Console configuration. Where not configured, direct enrollment or assignment can proceed based on Default Access.
- Learning payment processing is not shown as a primary flow because the input material references it as optional and less central than assignment, approval, completion, and compliance.
- Certificate generation assumes completion certificate defaults are configured; otherwise learners and managers do not see the print action.
- Renewal applies to required learning assignments because the source material states validity period options are for required learning, not voluntary or recommended learning.
- Reporting is shown at business-process level and assumes OTBI subject areas and security access are available.

## Automation Opportunities

- Use Learning Initiatives for compliance training so learner populations are automatically expanded, reconciled, withdrawn, and renewed.
- Use analysis report criteria for reusable learner audiences across access groups, assignments, initiatives, recommendations, and community membership.
- Enable Process User Access to reconcile local and global access groups after audience or catalog changes.
- Configure Alerts Composer for due-date reminders, ILT/VILT activity notifications, pending seat acceptance, instructor alerts, and manager escalations.
- Use self auto approval for low-risk voluntary learning requests while retaining manager approval for high-cost, limited-capacity, or mandatory exceptions.
- Configure virtual classroom provider sync so meeting links and calendar invites are generated without manual coordinator work.
- Use outcome skills and qualifications to update talent profiles automatically after completion.
- Use OTBI dashboards to monitor overdue required learning, waitlist demand, approval aging, completion rates, and catalog utilization.

## Approval Bottlenecks and Optimization Areas

- Approval-before-capacity sequencing can produce approved learners who still enter a waitlist. Mitigation: display capacity clearly and use alerts for waitlist movement.
- Manual activation after approval can delay learner access. Mitigation: use automatic activation after approval where business policy allows.
- Static access lists become difficult to maintain. Mitigation: prefer access groups and analysis report criteria for dynamic populations.
- Required evaluation settings can hold otherwise completed learning in Pending Required Evaluation. Mitigation: use required evaluations only where feedback is operationally necessary.
- Certificate visibility can fail if defaults are not configured. Mitigation: include certificate defaults in the launch checklist.
- Compliance renewals can become inconsistent if validity and reassignment conflict rules are not standardized. Mitigation: define renewal templates by compliance category.
