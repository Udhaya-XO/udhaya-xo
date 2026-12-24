# EduDesk – Business analysis case study

**Project:** Student Support Ticket System  
**Original code:** [DINO-XO/HR](https://github.com/DINO-XO/HR)  
**Document purpose:** Portfolio analysis of the existing project. The requirements and acceptance checks below are proposed documentation; they are not a record of user interviews or completed user acceptance testing.

## 1. Business problem

A college or university needs a consistent way to receive student service requests, route them to administrators, track ownership, and see work approaching or exceeding service targets. Without one queue and a shared status model, the institution can struggle to prioritize requests and follow up on delays.

## 2. Stakeholders and intended outcomes

| Stakeholder | Need | Indicative outcome |
| --- | --- | --- |
| Student | Submit a request and see its progress | Clear status and resolution information |
| Staff member | Know assigned and urgent work | A prioritized queue with actionable next steps |
| Administrator | Monitor performance and configure SLA targets | Visibility into overdue requests, ageing and workload |

## 3. Proposed process map

```mermaid
flowchart LR
  A[Student creates request] --> B[Open ticket]
  B --> C[Staff accepts or receives assignment]
  C --> D[In progress]
  D --> E{More information needed?}
  E -->|Yes| F[Pending / pending student]
  F --> D
  E -->|No| G[Resolved with notes]
  G --> H[Closed]
  B -. SLA risk .-> I[Escalation review]
  D -. SLA risk .-> I
  I --> D
```

This is a proposed operational view of the documented ticket statuses; it is not a formal guarantee that the application enforces every transition.

## 4. KPI dictionary

The current [statistics route](https://github.com/DINO-XO/HR/blob/main/server/routes/stats.js) is the technical starting point.

| Metric | Definition | Use |
| --- | --- | --- |
| Total requests | Count of all tickets | Understand request volume |
| Open backlog | Requests not resolved or closed | Estimate outstanding workload |
| Overdue backlog | Outstanding requests whose due time is in the past | Identify urgent follow-up |
| SLA breaches | Tickets flagged as breached | Monitor service target failures |
| Mean resolution time | Average elapsed hours from creation to recorded resolution for resolved tickets | Track resolution performance |
| Ageing buckets | Outstanding tickets grouped by elapsed time since creation | Spot stale requests |
| Staff workload | Active assigned ticket counts by staff member | Balance work |
| Category mix | Ticket counts grouped by request category | Identify recurring service needs |

**Reporting clarification:** use a consistent timezone and non-overlapping ageing intervals. Define denominator, reporting dates, closed-ticket treatment, and whether time spent waiting on a student pauses the service clock before exposing SLA adherence as a performance measure.

## 5. Proposed user stories and acceptance checks

| ID | User story | Acceptance checks |
| --- | --- | --- |
| BA-01 | As a student, I want to submit a request with a category and description. | A valid request receives a unique ticket reference and an initial status; mandatory fields are validated. |
| BA-02 | As a staff member, I want to filter outstanding tickets by priority and category. | Filters return the matching dataset; empty results are handled clearly. |
| BA-03 | As an administrator, I want to configure priority-specific resolution targets. | Only authorized administrators can change settings; invalid or inconsistent targets are rejected. |
| BA-04 | As a staff member, I want a clear pending reason and resolution note. | Waiting reason is recorded; resolution is time-stamped; the updated status is visible to the appropriate users. |
| BA-05 | As an administrator, I want to understand overdue work and workload. | Dashboard totals reconcile to the underlying tickets; ageing intervals are mutually exclusive; no unauthorized student details are exposed. |

## 6. Proposed UAT checklist

| Scenario | Expected result | Status |
| --- | --- | --- |
| Submit valid new ticket | Reference and due time are created | Not executed |
| Submit incomplete request | Validation prevents creation | Not executed |
| Filter priority and category | Only matching tickets appear | Not executed |
| Resolve outstanding request | Resolution time and status update | Not executed |
| Compare overdue counts with test data | Dashboard counts match expected totals | Not executed |
| Test age at exact boundary | Each record belongs to exactly one interval | Not executed |
| Verify role-specific access | Users see and modify only authorized records | Not executed |

## 7. Evidence and design considerations

- [Ticket route](https://github.com/DINO-XO/HR/blob/main/server/routes/tickets.js): request intake, filtering, assignment, status updates and activity history.
- [SLA configuration route](https://github.com/DINO-XO/HR/blob/main/server/routes/sla.js): priority-level response, resolution and escalation settings.
- [Statistics route](https://github.com/DINO-XO/HR/blob/main/server/routes/stats.js): aggregate counts, average resolution, due-date checks, workload, and ageing.
- [Project documentation](https://github.com/DINO-XO/HR/blob/main/README.md): documented system goals and workflow examples.

Before real deployment, complete authorization and privacy review, confirm metric boundaries and timestamp formats, replace demo credentials, and run UAT with synthetic data. No real student data is included in this case study.
