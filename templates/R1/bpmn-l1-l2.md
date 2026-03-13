# BPMN Level 1-2 Process Documentation - Ring 1

**Domain:** [Domain Name]
**Date:** [Date]
**Process Owner:** [Name]
**Solution Architect:** [Name]
**Status:** Draft / Stakeholder Review

---

## 1. Process Overview

### Process Identity

- **Process Name:** [Name]
- **Process ID:** [BPMN-xxx]
- **Trigger:** [What event starts this process?]
- **End State:** [What is the successful outcome?]
- **Frequency:** [How often does this process execute? Daily / On-demand / Event-driven]
- **Average Duration:** [Estimated end-to-end duration]
- **Volume:** [Estimated # of executions per day/week/month]

### Process Scope

- **In Scope:** [What is covered by this process?]
- **Out of Scope:** [What is explicitly excluded?]
- **Upstream Process:** [What process feeds into this one?]
- **Downstream Process:** [What process follows this one?]

---

## 2. Swimlane Definitions

### Actors & Roles

| Swimlane | Actor / Role | System | Responsibilities |
|----------|-------------|--------|-----------------|
| [Lane 1] | [Business User / Role] | [Manual / System X] | [What actions do they perform?] |
| [Lane 2] | [Business User / Role] | [Manual / System Y] | [What actions do they perform?] |
| [Lane 3] | [System / Service] | [Automated] | [What does it handle?] |
| [Lane 4] | [External Partner] | [Partner System] | [What interactions?] |

### RACI Matrix

| Activity | [Role 1] | [Role 2] | [Role 3] | [System] |
|----------|----------|----------|----------|----------|
| [Activity 1] | R | A | C | I |
| [Activity 2] | I | R | A | C |
| [Activity 3] | C | I | R | A |

---

## 3. Happy Path Flow

### Step-by-Step Flow (L1 - High Level)

```
[DIAGRAM PLACEHOLDER: BPMN Level 1 high-level process flow]

Start Event: [Trigger description]
  |
  v
Step 1: [Activity Name] (Lane: [Actor])
  |
  v
Step 2: [Activity Name] (Lane: [Actor])
  |
  v
Gateway 1: [Decision description]
  |
  v
Step 3: [Activity Name] (Lane: [Actor])
  |
  v
End Event: [Outcome description]
```

### Detailed Steps (L2 - Structured)

#### Step 1: [Activity Name]
- **Actor:** [Who performs this?]
- **Input:** [What data/document is needed?]
- **Action:** [What happens?]
- **Output:** [What is produced?]
- **System:** [Which system is used?]
- **Duration:** [Estimated time]

#### Step 2: [Activity Name]
- **Actor:** [Who performs this?]
- **Input:** [What data/document is needed?]
- **Action:** [What happens?]
- **Output:** [What is produced?]
- **System:** [Which system is used?]
- **Duration:** [Estimated time]

#### Step 3: [Activity Name]
- **Actor:** [Who performs this?]
- **Input:** [What data/document is needed?]
- **Action:** [What happens?]
- **Output:** [What is produced?]
- **System:** [Which system is used?]
- **Duration:** [Estimated time]

---

## 4. Main Decision Gateways

### Gateway 1: [Decision Name] (Type: Exclusive / Parallel / Inclusive)

- **Question:** [What is being decided?]
- **Decision Criteria:**
  - Path A: [Condition] -> proceeds to [Step X]
  - Path B: [Condition] -> proceeds to [Step Y]
  - Default: [If no condition met] -> proceeds to [Step Z]
- **Decision Maker:** [Who or what decides? Human / System rule]
- **Business Rule Reference:** [BR-xxx if applicable]

### Gateway 2: [Decision Name] (Type: Exclusive / Parallel / Inclusive)

- **Question:** [What is being decided?]
- **Decision Criteria:**
  - Path A: [Condition] -> proceeds to [Step X]
  - Path B: [Condition] -> proceeds to [Step Y]
- **Decision Maker:** [Who or what decides?]

---

## 5. Data Flows

### Data Objects per Step

| Step | Input Data | Source System | Output Data | Target System | Format |
|------|-----------|--------------|-------------|--------------|--------|
| [Step 1] | [Data object] | [System A] | [Data object] | [System B] | [JSON / CSV / Manual] |
| [Step 2] | [Data object] | [System B] | [Data object] | [System C] | [JSON / CSV / Manual] |
| [Step 3] | [Data object] | [System C] | [Data object] | [System D] | [JSON / CSV / Manual] |

### Key Data Entities

- **Entity 1:** [Entity Name] - [Brief description, key fields]
- **Entity 2:** [Entity Name] - [Brief description, key fields]
- **Entity 3:** [Entity Name] - [Brief description, key fields]

### Data Constraints

- [Constraint 1: e.g., "Order must have at least one line item"]
- [Constraint 2: e.g., "Customer ID must exist in reference system"]

---

## 6. Exception Paths (High-Level)

### Exception 1: [Exception Name]

- **Trigger:** [What causes this exception?]
- **At Step:** [Where in the process does it occur?]
- **Current Handling (AS-IS):** [How is it handled today?]
- **Expected Frequency:** [How often does this occur? Rare / Occasional / Frequent]
- **Impact:** [What happens if not handled? Business impact?]
- **Escalation:** [Who is notified?]

### Exception 2: [Exception Name]

- **Trigger:** [What causes this exception?]
- **At Step:** [Where in the process does it occur?]
- **Current Handling (AS-IS):** [How is it handled today?]
- **Expected Frequency:** [How often?]
- **Impact:** [Business impact?]

### Exception 3: [Timeout / SLA Breach]

- **Trigger:** [Step X exceeds SLA duration]
- **Timer:** [After X hours/days]
- **Escalation Path:** [Who is notified? What action is taken?]

---

## 7. Integration Touchpoints

### System Interactions

```
[DIAGRAM PLACEHOLDER: Integration map showing systems involved in this process]

Process Step -> System -> Protocol -> Direction
```

| Process Step | System | Integration Type | Protocol | Direction | Notes |
|-------------|--------|-----------------|----------|-----------|-------|
| [Step 1] | [System A] | Synchronous | [REST / SOAP] | Outbound | [SLA: < X ms] |
| [Step 2] | [System B] | Asynchronous | [Event / Queue] | Inbound | [Delivery guarantee?] |
| [Step 3] | [System C] | Batch | [File / ETL] | Outbound | [Frequency: daily] |

### External Dependencies

- **Dependency 1:** [External system / Partner API]
  * Availability: [SLA / Business hours only?]
  * Fallback: [What happens if unavailable?]

- **Dependency 2:** [External system / Partner API]
  * Availability: [SLA]
  * Fallback: [Fallback strategy]

---

## 8. Process Metrics (KPIs)

| Metric | Current (AS-IS) | Target (TO-BE) | Measurement Method |
|--------|----------------|----------------|-------------------|
| End-to-end duration | [X hours/days] | [Y hours/days] | [How measured?] |
| Straight-through processing rate | [X%] | [Y%] | [How measured?] |
| Exception rate | [X%] | [Y%] | [How measured?] |
| Volume per day | [X] | [Y] | [How measured?] |

---

## 9. R1 to R2 Transition Checklist

- [ ] Happy path flow validated with Business Process Owner
- [ ] All swimlane actors identified and confirmed
- [ ] Main decision gateways documented with business rules
- [ ] Data flows mapped between systems
- [ ] Exception paths identified (detail deferred to R2)
- [ ] Integration touchpoints listed and dependency owners contacted
- [ ] Process KPIs baselined (AS-IS) and targets set (TO-BE)
- [ ] BPMN diagram peer-reviewed by Solution Architect

---

## Appendices

### A. AS-IS Process Reference
- [Link to current process documentation or BPMN file]
- [Screenshots of current system workflow]

### B. Stakeholder Interviews
- [Interviewee 1: Key insights about this process]
- [Interviewee 2: Key insights about this process]

### C. Open Questions for R2
- [Question 1: Sub-process details needed for Step X]
- [Question 2: Business rule clarification for Gateway Y]
- [Question 3: Exception handling detail for Exception Z]

### D. References
- [BPMN 2.0 Notation Guide]
- [Related Process: BPMN-xxx]
