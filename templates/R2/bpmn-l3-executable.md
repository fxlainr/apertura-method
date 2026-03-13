# BPMN Level 3 Executable Specification - Ring 2

**Domain:** [Domain Name]
**Version:** 2.0
**Date:** [Date]
**Process Owner:** [Name]
**Solution Architect:** [Name]
**Status:** Detailed Spec / Ready for Build

---

## 1. Process Hierarchy

### Top-Level Process

- **Process Name:** [Name]
- **Process ID:** [BPMN-xxx]
- **R1 Reference:** [Link to R1 BPMN L1-L2 document]
- **Execution Mode:** [Fully automated / Semi-automated / Human-in-the-loop]

### Sub-Process Decomposition

```
[DIAGRAM PLACEHOLDER: Process hierarchy tree]

Process: [Top-Level Process Name]
  |
  +-- Sub-Process 1: [Name]
  |     +-- Task 1.1: [Name] (Type: Service / User / Script)
  |     +-- Task 1.2: [Name] (Type: Service / User / Script)
  |
  +-- Sub-Process 2: [Name]
  |     +-- Task 2.1: [Name]
  |     +-- Task 2.2: [Name]
  |     +-- Sub-Process 2a: [Name] (nested)
  |
  +-- Sub-Process 3: [Name]
        +-- Task 3.1: [Name]
        +-- Task 3.2: [Name]
```

---

## 2. Sub-Process Details

### Sub-Process 1: [Name]

#### SP1 - Overview

- **Purpose:** [What does this sub-process accomplish?]
- **Trigger:** [What starts this sub-process?]
- **Pre-conditions:** [What must be true before execution?]
- **Post-conditions:** [What must be true after successful execution?]
- **SLA:** [Maximum duration allowed]

#### SP1 - Task Details

##### Task 1.1: [Task Name] (Type: [Service Task / User Task / Script Task])

- **Actor:** [System / Human role]
- **Input:**
  - [Data object 1: type, source]
  - [Data object 2: type, source]
- **Processing Logic:**
  ```
  1. Validate [input field] against [business rule BR-xxx]
  2. Transform [data] using [mapping rule]
  3. Call [service/API endpoint]
  4. Store result in [data store]
  ```
- **Output:**
  - [Data object: type, target]
- **Error Handling:**
  - [Error condition 1] -> [Action: retry / escalate / compensate]
  - [Error condition 2] -> [Action]
- **System Integration:** [API endpoint / Queue / Database]
- **Performance Target:** [< X ms / X TPS]

##### Task 1.2: [Task Name] (Type: [Service Task / User Task / Script Task])

- **Actor:** [System / Human role]
- **Input:** [Output from Task 1.1]
- **Processing Logic:**
  ```
  1. [Step 1]
  2. [Step 2]
  ```
- **Output:** [Data object]
- **Error Handling:** [Error conditions and actions]

---

### Sub-Process 2: [Name]

#### SP2 - Overview

- **Purpose:** [What does this sub-process accomplish?]
- **Trigger:** [Completion of Sub-Process 1 / Event / Timer]
- **Pre-conditions:** [Required state]
- **Post-conditions:** [Expected state]
- **SLA:** [Maximum duration]

#### SP2 - Task Details

##### Task 2.1: [Task Name]

[Format as above]

##### Task 2.2: [Task Name]

[Format as above]

---

## 3. Business Rules (Embedded)

### BR-001: [Rule Name]

- **Rule ID:** BR-001
- **Category:** [Validation / Calculation / Routing / Authorization]
- **Description:** [When condition X, then action Y]
- **Applied at:** [Sub-Process X, Task Y]
- **Implementation:**
  ```
  IF [condition]
    AND [condition]
  THEN [action]
  ELSE [alternative action]
  ```
- **Source:** [Business requirement / Legacy system logic / Regulation]
- **Owner:** [Business analyst / Product owner]
- **Test Cases:**
  - [Input: X -> Expected Output: Y]
  - [Input: A -> Expected Output: B (edge case)]

### BR-002: [Rule Name]

- **Rule ID:** BR-002
- **Category:** [Validation / Calculation / Routing / Authorization]
- **Description:** [When condition X, then action Y]
- **Applied at:** [Sub-Process X, Task Y]
- **Implementation:**
  ```
  IF [condition]
  THEN [action]
  ```
- **Source:** [Business requirement]
- **Test Cases:**
  - [Input: X -> Expected Output: Y]

### BR-003: [Rule Name]

[Format as above]

---

## 4. Exception Handling

### Exception Matrix

| Exception ID | Exception | Trigger Condition | Sub-Process | Recovery Action | Compensation | Escalation |
|-------------|-----------|-------------------|-------------|----------------|--------------|------------|
| EX-001 | [Validation failure] | [Invalid input data] | SP-1 | [Return to user with error] | [None] | [None] |
| EX-002 | [External system timeout] | [API response > X ms] | SP-2 | [Retry 3x with backoff] | [Rollback step 2.1] | [Alert ops team] |
| EX-003 | [Business rule violation] | [BR-001 fails] | SP-1 | [Route to manual review] | [None] | [Notify supervisor] |
| EX-004 | [Data inconsistency] | [Checksum mismatch] | SP-3 | [Dead letter queue] | [Compensating transaction] | [Alert data team] |

### Detailed Exception Flows

#### EX-001: [Validation Failure]

```
[DIAGRAM PLACEHOLDER: Exception flow for EX-001]

Error Boundary Event on Task 1.1
  |
  v
Log Error Details (error code, input data, timestamp)
  |
  v
Format User-Friendly Error Message
  |
  v
Return to User (with specific field-level errors)
```

#### EX-002: [External System Timeout]

```
[DIAGRAM PLACEHOLDER: Exception flow with retry and compensation]

Error Boundary Event on Task 2.2
  |
  v
Retry Logic:
  Attempt 1: Wait 1s, retry
  Attempt 2: Wait 5s, retry
  Attempt 3: Wait 30s, retry
  |
  v (all retries failed)
Compensating Transaction:
  1. Rollback Task 2.1 output
  2. Update process status to "Failed - External Dependency"
  |
  v
Escalation:
  1. Send alert to operations team (PagerDuty / Slack)
  2. Create incident ticket (Jira / ServiceNow)
  3. Route to manual processing queue
```

---

## 5. System Integration Points

### Integration Specification Matrix

| Integration ID | Source | Target | Protocol | Method | Auth | Timeout | Retry Policy | Circuit Breaker |
|---------------|--------|--------|----------|--------|------|---------|-------------|----------------|
| INT-001 | [Service A] | [Service B] | REST | POST /api/v1/resource | OAuth 2.0 | 5s | 3x exponential | 5 failures / 60s |
| INT-002 | [Service A] | [Legacy System] | SOAP | [Operation name] | WS-Security | 10s | 2x linear | 3 failures / 30s |
| INT-003 | [Service B] | [Message Broker] | AMQP | Publish to [queue] | mTLS | N/A | Built-in | N/A |
| INT-004 | [Message Broker] | [Service C] | AMQP | Consume from [queue] | mTLS | N/A | DLQ after 5 | N/A |

### INT-001: [Service A] -> [Service B]

**Request:**
```json
{
  "field1": "string (required)",
  "field2": "number (required)",
  "field3": "ISO 8601 date (optional)"
}
```

**Response (Success - 200):**
```json
{
  "id": "uuid",
  "status": "processed",
  "result": { ... }
}
```

**Response (Error - 4xx/5xx):**
```json
{
  "error_code": "string",
  "message": "string",
  "retry_after": "number (seconds, optional)"
}
```

**Idempotency:** [Idempotency key in header? Request deduplication?]

---

## 6. Data Mapping per Step

### Task 1.1: Input/Output Mapping

| Source Field | Source System | Target Field | Target System | Transformation | Validation |
|-------------|--------------|-------------|--------------|----------------|------------|
| [source.field_a] | [System A] | [target.fieldA] | [Service B] | [As-is] | [Required, max 255 chars] |
| [source.field_b] | [System A] | [target.fieldB] | [Service B] | [Uppercase, trim] | [Required, enum: X,Y,Z] |
| [source.field_c + field_d] | [System A] | [target.fieldE] | [Service B] | [Concatenate with "-"] | [Pattern: XXX-YYY] |
| N/A | N/A | [target.created_at] | [Service B] | [System timestamp] | [Auto-generated] |

### Task 2.1: Input/Output Mapping

| Source Field | Source System | Target Field | Target System | Transformation | Validation |
|-------------|--------------|-------------|--------------|----------------|------------|
| [field] | [System] | [field] | [System] | [Rule] | [Validation] |

### Cross-Step Data Flow

```
[DIAGRAM PLACEHOLDER: Data flow across sub-processes showing data objects and transformations]

Task 1.1 Output -> [Data Object A] -> Task 1.2 Input
Task 1.2 Output -> [Data Object B] -> Gateway 1
Gateway 1 (Path A) -> [Data Object B] -> Task 2.1 Input
Task 2.1 Output -> [Data Object C] -> Task 2.2 Input
```

---

## 7. Performance Requirements per Step

| Task | Target Latency (P95) | Target Throughput | Max Payload Size | Concurrency | Notes |
|------|---------------------|-------------------|-----------------|-------------|-------|
| Task 1.1 | < 100 ms | 500 req/s | 10 KB | 50 threads | [CPU-bound validation] |
| Task 1.2 | < 200 ms | 200 req/s | 50 KB | 20 threads | [Database write] |
| Task 2.1 | < 500 ms | 100 req/s | 100 KB | 10 threads | [External API call] |
| Task 2.2 | < 50 ms | 1000 req/s | 5 KB | 100 threads | [Cache lookup] |
| **End-to-end** | **< 2s** | **100 req/s** | **N/A** | **N/A** | **Happy path total** |

### Load Profile

- **Average Load:** [X transactions per hour]
- **Peak Load:** [Y transactions per hour, during Z time window]
- **Batch Window:** [Nightly batch: X records in Y hours]
- **Growth Forecast:** [Expected increase over 12 months]

---

## 8. R2 to R3 Transition Checklist

- [ ] All sub-processes detailed with task-level specifications
- [ ] Business rules formalized with implementation pseudo-code and test cases
- [ ] Exception handling defined for all identified failure modes
- [ ] Integration contracts finalized with API schemas and error codes
- [ ] Data mapping per step documented and validated against source systems
- [ ] Performance requirements per step defined and validated as achievable
- [ ] Compensating transactions designed for critical failure scenarios
- [ ] Process executable in BPMN engine or equivalent orchestration tool
- [ ] End-to-end test scenarios documented (happy path + all exception paths)
- [ ] Solution Architect sign-off obtained

---

## Appendices

### A. BPMN Diagram Files

- [Link to BPMN 2.0 XML file]
- [Link to rendered process diagram]
- [Link to sub-process diagrams]

### B. Business Rule Decision Tables

```
Decision Table: [Rule Name]

| Condition 1 | Condition 2 | Condition 3 | Action |
|------------|------------|------------|--------|
| Value A | Value X | Any | Action 1 |
| Value B | Value Y | > 100 | Action 2 |
| Value B | Value Y | <= 100 | Action 3 |
| * | * | * | Default Action |
```

### C. Sequence Diagrams for Complex Interactions

```
[DIAGRAM PLACEHOLDER: Sequence diagram for Task 2.1 external system call]

Service A -> API Gateway: POST /resource (with auth token)
API Gateway -> Service B: Forward request
Service B -> Database: Query/Insert
Database --> Service B: Result
Service B --> API Gateway: 200 OK
API Gateway --> Service A: Response
```

### D. Open Questions for R3

- [Question 1: Performance tuning needed for Task 2.1?]
- [Question 2: Monitoring dashboards for exception rates?]

### E. References

- [R1 BPMN L1-L2: bpmn-l1-l2.md]
- [Functional Specification: functional-spec.md]
- [Architecture Detailed: architecture-detailed.md]
