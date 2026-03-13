# DDD Context Map - Ring 1

**Domain:** [Domain Name]
**Date:** [Date]
**Domain Architect:** [Name]
**Status:** Draft / Stakeholder Review

---

## 1. Bounded Contexts Inventory

### BC-01: [Bounded Context Name]

- **Domain:** [Core / Supporting / Generic]
- **Description:** [What business capability does this context encapsulate?]
- **Owner Team:** [Team responsible]
- **Key Aggregates:** [Aggregate 1, Aggregate 2]
- **Primary Actors:** [Who interacts with this context?]
- **Current System(s):** [Legacy system or new service]
- **Data Store:** [Database / Schema name]

### BC-02: [Bounded Context Name]

- **Domain:** [Core / Supporting / Generic]
- **Description:** [What business capability does this context encapsulate?]
- **Owner Team:** [Team responsible]
- **Key Aggregates:** [Aggregate 1, Aggregate 2]
- **Primary Actors:** [Who interacts with this context?]
- **Current System(s):** [Legacy system or new service]
- **Data Store:** [Database / Schema name]

### BC-03: [Bounded Context Name]

- **Domain:** [Core / Supporting / Generic]
- **Description:** [What business capability does this context encapsulate?]
- **Owner Team:** [Team responsible]
- **Key Aggregates:** [Aggregate 1, Aggregate 2]
- **Primary Actors:** [Who interacts with this context?]
- **Current System(s):** [Legacy system or new service]
- **Data Store:** [Database / Schema name]

---

## 2. Relationship Types

### Shared Kernel

| BC A | BC B | Shared Model | Governance | Notes |
|------|------|-------------|------------|-------|
| [BC-01] | [BC-02] | [Shared Entity / Value Object] | [Joint ownership / Change protocol] | [Why shared? Risk of coupling?] |

### Customer-Supplier (Upstream-Downstream)

| Upstream (Supplier) | Downstream (Customer) | Contract Type | SLA | Notes |
|--------------------|----------------------|---------------|-----|-------|
| [BC-01] | [BC-03] | [API / Event] | [Latency, availability] | [Who drives the contract?] |

### Anti-Corruption Layer (ACL)

| Protected BC | External / Legacy System | ACL Purpose | Translation Logic | Notes |
|-------------|------------------------|-------------|-------------------|-------|
| [BC-02] | [Legacy System X] | [Isolate domain model from legacy model] | [Field mapping, data normalization] | [Complexity level?] |

### Conformist

| Conformist BC | Upstream BC | Reason | Risk | Notes |
|--------------|-------------|--------|------|-------|
| [BC-03] | [BC-01] | [No influence on upstream model] | [Model pollution, tight coupling] | [Acceptable trade-off?] |

### Separate Ways

| BC A | BC B | Reason | Duplication Accepted | Notes |
|------|------|--------|---------------------|-------|
| [BC-01] | [BC-04] | [No meaningful integration needed] | [Which concepts are duplicated?] | [Review periodically?] |

### Open Host Service / Published Language

| Provider BC | Published API / Events | Consumers | Format | Notes |
|------------|----------------------|-----------|--------|-------|
| [BC-01] | [REST API v2 / Domain Events] | [BC-02, BC-03, External] | [JSON Schema / Avro / Protobuf] | [Versioning strategy?] |

---

## 3. Context Map Diagram

```
[DIAGRAM PLACEHOLDER: DDD Context Map]

Legend:
  SK  = Shared Kernel
  CS  = Customer-Supplier (arrow: Upstream -> Downstream)
  ACL = Anti-Corruption Layer
  CF  = Conformist
  SW  = Separate Ways
  OHS = Open Host Service / Published Language

            +------------------+
            |    BC-01:        |
            |  [Context Name]  |
            |  (Core Domain)   |
            +--------+---------+
                     |
            CS (Upstream)
                     |
                     v
  +-----------+    +------------------+
  |  BC-03:   |    |    BC-02:        |
  | [Context] |<---| [Context Name]   |
  | (Generic) | SK |  (Supporting)    |
  +-----------+    +--------+---------+
                            |
                        ACL |
                            v
                   +------------------+
                   |  Legacy System   |
                   |  [System Name]   |
                   +------------------+
```

---

## 4. Integration Patterns

### Pattern 1: [BC-01] -> [BC-02] (Customer-Supplier)

- **Integration Style:** [Synchronous API / Asynchronous Events / Shared Database]
- **Protocol:** [REST / gRPC / Kafka / RabbitMQ]
- **Data Exchanged:** [Entity / Event name]
- **Frequency:** [Real-time / Near real-time / Batch]
- **Error Handling:** [Retry / Dead letter queue / Circuit breaker]
- **Consistency Model:** [Eventual / Strong / Saga]

### Pattern 2: [BC-02] -> [Legacy System] (ACL)

- **Integration Style:** [API Adapter / Event Translator / Data Sync]
- **Protocol:** [SOAP / File Transfer / CDC]
- **Translation Rules:**
  - Legacy Field A -> Domain Field X (transformation: [rule])
  - Legacy Field B -> Domain Field Y (transformation: [rule])
- **Error Handling:** [Fallback behavior when legacy unavailable]
- **Migration Path:** [Will ACL be temporary or permanent?]

### Pattern 3: [BC-01] <-> [BC-03] (Shared Kernel)

- **Shared Artifacts:** [Shared library / Shared schema / Shared events]
- **Change Protocol:** [How are changes coordinated between teams?]
- **Testing Strategy:** [Contract tests / Integration tests]
- **Risk Mitigation:** [How to prevent breaking changes?]

---

## 5. Ubiquitous Language Glossary per Bounded Context

### BC-01: [Context Name]

| Term | Definition | Example | Notes |
|------|-----------|---------|-------|
| [Term 1] | [Definition within this BC] | [Usage example] | [Differs from BC-02 definition?] |
| [Term 2] | [Definition within this BC] | [Usage example] | |
| [Term 3] | [Definition within this BC] | [Usage example] | |

### BC-02: [Context Name]

| Term | Definition | Example | Notes |
|------|-----------|---------|-------|
| [Term 1] | [Definition within this BC - may differ from BC-01] | [Usage example] | [Same word, different meaning?] |
| [Term 2] | [Definition within this BC] | [Usage example] | |

### BC-03: [Context Name]

| Term | Definition | Example | Notes |
|------|-----------|---------|-------|
| [Term 1] | [Definition within this BC] | [Usage example] | |

### Cross-Context Term Conflicts

| Term | BC-01 Meaning | BC-02 Meaning | Resolution |
|------|--------------|--------------|------------|
| [Ambiguous Term] | [Meaning in BC-01] | [Different meaning in BC-02] | [How is this resolved? Rename? Qualify?] |

---

## 6. Domain Classification

### Strategic Importance

| Bounded Context | Domain Type | Strategic Value | Build vs. Buy | Investment Level |
|----------------|-------------|----------------|---------------|-----------------|
| [BC-01] | Core | High | Build | High |
| [BC-02] | Supporting | Medium | Build (simplified) | Medium |
| [BC-03] | Generic | Low | Buy / SaaS | Low |

### Team Topology Alignment

| Bounded Context | Team Type | Team Name | Communication Style |
|----------------|-----------|-----------|-------------------|
| [BC-01] | Stream-aligned | [Team A] | Collaboration |
| [BC-02] | Stream-aligned | [Team B] | X-as-a-Service |
| [BC-03] | Platform | [Platform Team] | X-as-a-Service |

---

## 7. R1 to R2 Transition Checklist

- [ ] All bounded contexts identified and classified (Core / Supporting / Generic)
- [ ] Relationship types defined for each BC pair
- [ ] Context map diagram reviewed with Domain Architect and team leads
- [ ] Ubiquitous language glossary drafted per BC and cross-context conflicts flagged
- [ ] Integration patterns chosen and justified for each relationship
- [ ] ACL boundaries identified for legacy system interactions
- [ ] Team ownership confirmed for each bounded context
- [ ] Open questions documented for R2 deep-dive

---

## Appendices

### A. Domain Event Catalog (Draft)

| Event Name | Source BC | Consumers | Payload (Key Fields) | Notes |
|-----------|----------|-----------|---------------------|-------|
| [domain.entity.created] | [BC-01] | [BC-02, BC-03] | [id, timestamp, key fields] | |
| [domain.entity.updated] | [BC-01] | [BC-02] | [id, changed fields] | |

### B. Rejected Context Boundaries & Rationale

- [Option 1: Merging BC-01 and BC-02 - Rejected because...]
- [Option 2: Splitting BC-03 further - Rejected because...]

### C. Open Questions for R2

- [Question 1: Should BC-02 and BC-03 share a kernel or use Customer-Supplier?]
- [Question 2: What is the exact translation logic for the ACL with Legacy System X?]
- [Question 3: How will event ordering be guaranteed across BC-01 -> BC-02?]

### D. References

- [Eric Evans - Domain-Driven Design (2003)]
- [Context Mapping patterns: https://github.com/ddd-crew/context-mapping]
- [Related Architecture Sketch: architecture-sketch.md]
