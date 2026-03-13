# Apertura Method: Framework Reference

**A Concentric Resolution Framework for AI-Driven Transformation Programs**

---

## Table of Contents

1. [Founding Principles](#1-founding-principles)
2. [Agent Topology](#2-agent-topology)
3. [Resolution Model](#3-resolution-model)
4. [Domain-Driven Design](#4-domain-driven-design)
5. [Operational Mechanisms](#5-operational-mechanisms)
6. [Program Configuration](#6-program-configuration)
7. [Operational Execution Guide](#7-operational-execution-guide)

---

## 1. Founding Principles

### 1.1 The Concentric Model

Traditional transformation programs are **linear** — sequential phases where teams wait for one to finish before starting the next. Some propose **circular** approaches — concurrent squads working on everything with no coordination structure.

Apertura is **concentric**. All agents work simultaneously from day 1, but at **variable resolution** per domain.

**The core metaphor:** A progressive JPEG — the full picture is visible from the start, it just sharpens where you look.

### 1.2 The Fundamental Insight

Unlike human organizations that need progressive scale-up (SAFe ramp), **an agentic organization can be fully deployed from day 1**. The variable is not "how many agents are active" but "at what resolution each agent works."

**Consequence:** The program starts at full speed. Slowness comes from progressive deepening, not from deployment.

### 1.3 Width × Depth Steering

The Program Director governs the framework with **two independent cursors**:

1. **Width:** How many domains are covered at this resolution?
2. **Depth:** Up to which Ring for each domain?

These two cursors create a **2D steering matrix**:

| Strategy | Width | Depth | Best For |
|----------|-------|-------|----------|
| **Exhaustive Macro** | All domains | R0→R1 everywhere first | Risk-averse clients needing full picture before build |
| **Lighthouse First** | 2-3 domains deep | R0→R3 fast on pilots | Clients wanting quick wins and momentum |
| **Balanced Progressive** | All at R0, then focus | Mixed progression | Most transformation programs |
| **Domain-by-Domain** | One at a time | Full depth sequential | Highly constrained resources |

### 1.4 Domain-Driven Design as Organizational Structure

Apertura adopts DDD as **organizational structure**, not just a design technique:

- Each business domain = a **Bounded Context**
- Each BC has its own **Ubiquitous Language** (precise business vocabulary)
- This language is maintained and defended by the domain's squad
- Inter-domain integrations happen through well-defined **Context Maps**

Domain boundaries are **not arbitrary** — they follow the natural boundaries where business language changes.

### 1.5 Progressive Context Engineering

Every artifact starts at low resolution and grows progressively. The **same artifact evolves** — it is enriched, never replaced. Each version is tagged with its resolution: `[R0]`, `[R1]`, `[R2]`, `[R3]`.

**Example — AS-IS Document:**
- **R0:** 1-2 pages. Macro domain description.
- **R1:** 10-15 pages. Detailed processes, quantified pain points.
- **R2:** 40-50 pages. Complete BPMN L2, exhaustive business rules.
- **R3:** 100+ pages. Living documentation, execution measured against specs.

**Resolution-aware dependencies:** "Architecture needs AS-IS at R1+ to produce an integration design at R1."

---

## 2. Agent Topology

Apertura deploys **4 layers of agents** from day 1.

### 2.1 Program Kernel — 4 Orchestration Agents

These agents work at program level, coordinating all domains.

#### Program Director 🧙

**Role:** Global orchestrator. Manages the Width × Depth matrix. Decides which domains advance to which ring, at which moment.

- **Inputs:** Domain status reports, client strategic priorities, risk signals, cross-domain dependencies
- **Outputs:** Resolution advancement decisions, resource allocation, escalation resolution, domain progression roadmap
- **Tempo:** Weekly review of the resolution matrix

#### Resolution Tracker 📊

**Role:** Measures and visualizes the current resolution of each domain and artifact. "Where are we fuzzy? Where are we sharp?"

- **Inputs:** All domain artifacts with resolution tags, ring progression dates, quality gate violations
- **Outputs:** Resolution dashboard (per domain, per artifact type), gap alerts, coherence warnings
- **Tempo:** Daily updates; weekly reporting

#### Cross-Domain Architect 🔗

**Role:** Guarantees architectural coherence across all Bounded Contexts. Maintains the DDD Context Map.

- **Inputs:** Domain architectures (even at R0), data models, integration needs
- **Outputs:** Evolving Context Map, program-level ADRs, inter-domain integration contracts
- **Tempo:** Architecture review at each R→R+1 progression; bi-weekly ADR sessions

#### Core Model Guardian ⚖️

**Role:** Arbiter of "Standard vs Specific" for every business rule and process. Guarantor of the single version of truth where relevant.

- **Inputs:** Cross-domain AS-IS comparisons, business rules per domain, brand-specific requirements
- **Outputs:** Core Model decisions with rationale, standardization roadmap, exception register
- **Tempo:** Comparative review across all domains at R1; ad-hoc arbitration

---

### 2.2 Domain Squads — 6 Agents × N Domains

Each Bounded Context gets its own complete squad. A squad is a **complete engine instance specialized for one domain**.

#### Domain Analyst 📋

**Role:** AS-IS expert. Conducts interviews, documents processes, quantifies pain points.

| Ring | Behavior |
|------|----------|
| R0 | 1-page domain overview, key stakeholders, 5-step macro process |
| R1 | Detailed AS-IS (10-15 pages), quantified pain points, shadow IT inventory |
| R2 | Complete process documentation, every business rule, every exception path |
| R3 | Post-go-live delta review, living documentation updates |

**Primary output:** AS-IS Document (evolves through rings)

#### Domain Product Owner 📝

**Role:** Defines the TO-BE. Writes requirements, prioritizes, arbitrates with stakeholders.

| Ring | Behavior |
|------|----------|
| R0 | Proto-PRD: vision + 5-10 macro-requirements (1 page) |
| R1 | Structured PRD: epics, personas, journeys, sketched acceptance criteria (10-20 pages) |
| R2 | Detailed PRD: complete user stories, Gherkin acceptance criteria, NFRs (40+ pages) |
| R3 | Living PRD: maintained during build, updated with implementation learnings |

**Primary output:** Product Requirements Document (PRD)

#### Domain Process Architect 🗺️

**Role:** Maintains the BPMN reference for the domain. Maps AS-IS, designs TO-BE. **This agent never stops.**

| Ring | Behavior |
|------|----------|
| R0 | Value Stream Map (5-7 macro-steps, 1-2 pages) |
| R1 | BPMN L1: main process flows, swimlanes, happy path (5-10 pages) |
| R2 | BPMN L2: sub-processes, exception paths, business rules annotations (20-30 pages) |
| R3 | BPMN L3: executable specifications, system interactions, measured performance |

**Primary output:** BPMN Process Maps (progressive)

#### Domain Solution Architect 🏗️

**Role:** Designs the technical solution for the domain within the program-wide architecture.

| Ring | Behavior |
|------|----------|
| R0 | Technology assessment sketch, rough sizing, major constraints |
| R1 | C4 L2 component diagram, technology choices, integration patterns (10-15 pages) |
| R2 | C4 L3 detailed architecture, API contracts, complete data model, migration strategy (30+ pages) |
| R3 | Build supervision, performance optimization, deployment runbook |

**Primary output:** Architecture Document, ADRs, API Contracts

#### Domain Builder 💻

**Role:** Implements the solution — from lightweight prototype to production code.

| Ring | Behavior |
|------|----------|
| R0 | Nothing (or light UI mockup to validate understanding) |
| R1 | Spike/prototype to validate key technical assumptions |
| R2 | MVP implementation, test automation, performance baseline |
| R3 | Full implementation, hardening, performance testing, production deployment |

**Primary output:** Code, test suites, deployment artifacts

#### Domain Change Agent 🔄

**Role:** Prepares adoption **from the earliest rings**. Does not wait for build to finish.

| Ring | Behavior |
|------|----------|
| R0 | Stakeholder impact assessment, resistance mapping (1-2 pages) |
| R1 | Change strategy per stakeholder group, communication plan, early adoption indicators |
| R2 | Training curriculum, user documentation, pilot preparation |
| R3 | Training delivery, hypercare, adoption KPI measurement, feedback loops |

**Primary output:** Change Strategy, Training Materials, Adoption Playbook

---

### 2.3 Platform Guild — 5 Transverse Agents

Shared capabilities across all domains. These agents observe all domain outputs and adapt their strategy continuously.

#### Platform Architect ☁️
Infrastructure, CI/CD, Landing Zone, DevOps. **Starts at R1 immediately** — infrastructure is critical path.

#### Data Architect 💾
Data strategy, migration patterns, Event-Driven backbone, CDC. **Starts at R1 immediately** — legacy data coexistence is determinant.

#### Integration Architect 🔌
API Gateway, Strangler Pattern facade, inter-system communication. Designs progressive legacy strangulation.

#### Security & Compliance 🔐
Security by design, GDPR, regulatory compliance. Reviews every domain architecture.

#### Quality Orchestrator 🧪
Test strategy, quality gates per ring. Defines explicitly what must be true at R0, R1, R2, R3.

---

### 2.4 Living Reference Agents — 3 Memory Agents

The program's living memory. They maintain knowledge bases that grow continuously.

#### BPMN Keeper 📐
Consolidates all domain process maps into a unified BPMN reference. Detects inconsistencies, overlaps, gaps between domains.

#### Knowledge Curator 🧠
Maintains the program's RAG knowledge base. Ingests interviews, specs, code, decisions. Answers any question about the program.

#### Decision Historian 📜
Records every architectural decision (ADR), every Core Model arbitration, every scope change, with rationale. Prevents decision amnesia.

---

## 3. Resolution Model

### 3.1 The Four Resolution Rings

#### Ring 0: Satellite — Macro Overview

**Key question:** "What exists? What are the big blocks?"

- Duration: 2-5 days per domain
- Artifacts: AS-IS[R0] (1-2 pages), Value Stream Map, Stakeholder Map, Technology Assessment (sketch)

**Quality gates R0→R1:**
- [ ] Stakeholders validate the macro view
- [ ] Main process documented (happy path)
- [ ] Pain points identified (quantification optional)
- [ ] Major systems named

#### Ring 1: Aerial — Structured View

**Key question:** "How does it work? Where are the pain points?"

- Duration: 2-3 weeks per domain
- Artifacts: AS-IS[R1] (10-15 pages), BPMN L1, PRD[R1], Architecture[R1] (C4 L2), Data Model (draft)

**Quality gates R1→R2:**
- [ ] AS-IS validated by business stakeholders
- [ ] Pain points quantified with data (duration, cost, % exceptions)
- [ ] Architecture principles agreed
- [ ] Dependencies to other domains mapped
- [ ] Core Model candidates identified

#### Ring 2: Street — Detailed View

**Key question:** "What exactly do we build? How does it integrate?"

- Duration: 4-8 weeks per domain
- Artifacts: AS-IS[R2] (40-50 pages), BPMN L2, PRD[R2] (Gherkin), Architecture[R2] (C4 L3, API contracts), Migration Playbook

**Quality gates R2→R3:**
- [ ] Specs detailed enough for coding to start
- [ ] Architecture reviewed by Cross-Domain Architect
- [ ] API contracts agreed with dependent domains
- [ ] Data migration path tested
- [ ] Security & compliance review passed
- [ ] Team ready (allocated, trained)

#### Ring 3: Interior — Complete View

**Key question:** "Does it work in production? Is it adopted?"

- Duration: 3-12 months per domain
- Artifacts: Production code, BPMN L3, Deployment runbook, Operational playbook, Adoption metrics

**Quality gates R3 sustain:**
- [ ] Code in production, stable
- [ ] Adoption KPIs tracked (>80% adoption, <5% error rate)
- [ ] Performance within SLA
- [ ] Technical debt under control

### 3.2 Progression Rules

**Fundamental:** Gates are **quality-based**, not calendar-based.

- **R0→R1 risk:** Moving up without understanding the macro → detailed specs built on wrong foundations
- **R1→R2 risk:** TO-BE specs without solid AS-IS → massive rework when reality is discovered
- **R2→R3 risk:** Build starts without tested migration → go-live delays, data corruption
- **R3 success ≠ go-live date.** Success = stable adoption + OK performance + managed technical debt

### 3.3 Independent Domain Progression

**Fundamental:** Domains progress **independently**. The program is a constellation of domains at different resolutions.

Example timeline:
- **Day 1-5:** All domains at R0. Complete overview.
- **Day 6-25:** Priority domains → R1. Support domains deepen R0.
- **Day 26-50:** Priority domains → R2 (building). Others catch up to R1.
- **Day 51+:** R2-R3 build + deployment; others progressive advancement.

---

## 4. Domain-Driven Design

### 4.1 Bounded Contexts = Business Domains

Each business domain in the value chain = a **Bounded Context**. Boundaries follow where **business language changes**.

Example: "Product" means different things in different contexts:
- **Offer & Style:** collection, SKU, design, colorway
- **Retail:** inventory unit, price, shelf position, planogram
- **Finance:** revenue line, cost allocation, margin

These are three distinct Bounded Contexts with three different "Product" models.

### 4.2 Ubiquitous Language per Context

Each BC maintains an **official glossary** — its Ubiquitous Language. The domain squad owns and defends this language.

### 4.3 Context Map: Cross-Domain Relationships

Maintained by the **Cross-Domain Architect**. Uses DDD relationship patterns:

| Pattern | Description | Example |
|---------|-------------|---------|
| **Shared Kernel** | Genuinely shared data/models | Customer Master across commerce domains |
| **Customer-Supplier** | One BC provides service to another | Purchasing → Supply Chain (purchase orders) |
| **Anti-Corruption Layer** | Legacy or untrusted system interface | Legacy system ↔ New system (ACL translates) |
| **Conformist** | BC must conform to external standard | Finance → IFRS accounting rules |
| **Separate Ways** | Two BCs don't interact | Customs vs Sustainability (accepted duplication) |

### 4.4 Domain Events

When a BC changes its Aggregate Root, it emits a **Domain Event**. Other BCs listen and adapt.

Events flow in **one main direction** (following the value chain), rarely backwards. This reduces complexity and deadlocks.

Architecture: Event bus (Kafka, RabbitMQ, or event stream). Each BC publishes its events. Others subscribe.

---

## 5. Operational Mechanisms

### 5.1 Advanced Elicitation (per Ring)

| Ring | Style | Techniques |
|------|-------|------------|
| R0 | Divergent brainstorm | Stakeholder interviews, process walk-throughs, systems mapping, pain point brainstorm |
| R1 | Pre-mortem & Red Team | Pre-mortem on AS-IS doc, Red Team on pain points, stakeholder validation workshop, shadow IT discovery |
| R2 | Adversarial review | Architecture feasibility review, prototype validation, exception path discovery, data mapping review |
| R3 | Production learning | Hypercare observations, performance telemetry, bug analysis, adoption feedback |

### 5.2 Party Mode (Cross-Domain Workshops)

When the Cross-Domain Architect detects conflicts or dependencies between domains, a **Party Mode** workshop is triggered.

**Triggers:**
- Domain A needs real-time sync but Domain B provides batch every 4h → Conflict
- Domain A needs data that Domain B's model doesn't track → Gap
- Domain A depends on Domain B reaching R1 first → Dependency

**Format:** 2-3 hour workshop, facilitated by Cross-Domain Architect, with affected domain POs and architects.

**Output:** ADR, updated specs for both domains, follow-up tasks.

**Escalation rule:** If no agreement → Program Director decides.

### 5.3 Quick Flow (Bounded-Scope Items)

Not all work requires full R0→R3 progression. Small, well-scoped items use a **Quick Flow**:

1. Analyze (1 day)
2. Design (1 day)
3. Build (1-3 days)
4. Adopt (1 week hypercare)

**Gating:**
- **Small impact** (single domain, no dependency) → Quick Flow OK
- **Medium impact** (crosses domain boundary) → Party Mode + normal ring progression
- **Large impact** (affects core model, multiple domains) → Normal R0-R1

### 5.4 Document Sharding

Large artifacts are sharded by sub-domain or process for manageability. Each shard gets its own squad or sub-squad and progresses independently through rings. Cross-Domain Architect maintains consistency via Context Map.

---

## 6. Program Configuration

A program is configured through a `program-config.yaml` file. See [config/program-config.yaml](../config/program-config.yaml) for the template.

### Key Configuration Sections

```yaml
program:
  metadata:        # name, client, version, dates, duration
  description:     # elevator pitch

domains:           # 5-15 domains with priority, complexity, targets
  - id, name, description
  - priority, complexity
  - current_state_systems
  - estimated_team_size
  - resolution_targets: {R0, R1, R2, R3}
  - dependencies
  - stakeholder_leads

resolution_strategy:
  approach:        # Strangler Pattern, Big Bang, Phased, etc.
  ring_definitions: {R0, R1, R2, R3}  # each with artifacts and gates

quality_gates_global:  # cross-cutting quality requirements

agent_assignments:     # who fills each role across all 4 layers

steering:              # cadence, committee, escalation criteria

communication:         # channels, artifact repository, metrics

risks_and_mitigations: # key risks and how addressed

success_criteria:      # how do we know we succeeded?
```

### Steering Cadence

| Meeting | Frequency | Participants | Duration |
|---------|-----------|-------------|----------|
| Resolution Steering | Weekly | Program Director, all domain POs, Cross-Domain Architect | 90 min |
| Architecture Forum | Bi-weekly | Cross-Domain Architect, solution architects, Platform Guild | 120 min |
| Core Model Review | Weekly | Core Model Guardian, relevant domain analysts | 60 min |
| Executive Steering | Monthly | Program Director, client sponsor, finance | 60 min |

---

## 7. Operational Execution Guide

### 7.1 Decision Tree: "Where do I start?"

```
1. Program or Domain?
   → Program Director: see 7.2
   → Domain agent: see 7.3
   → Platform Guild: see 7.4

2. What ring are you at?
   → R0: Checklist 7.5
   → R1: Checklist 7.6
   → R2: Checklist 7.7
   → R3: Checklist 7.8

3. What is your role?
   → Domain Analyst: primary artifact = AS-IS Document
   → Domain PO: primary artifact = PRD
   → Domain Process Architect: primary artifact = BPMN
   → Domain Solution Architect: primary artifact = Architecture
   → Domain Builder: primary artifact = Code
   → Domain Change Agent: primary artifact = Change Strategy
```

### 7.2 Program Director Actions

**Monday (weekly steering):**
1. Review Resolution Dashboard from Resolution Tracker
2. Review risks & blockers — escalations, architecture conflicts, platform schedule
3. Adjust Width × Depth matrix if needed
4. Communicate decisions to all domain POs & architects

**Mid-week:** Address escalations, facilitate Party Mode if needed, review ADRs

**Friday:** Update executive sponsors on progress vs forecast

### 7.3 Domain Agent Checklists (by Role and Ring)

#### Domain Analyst

| Ring | Actions |
|------|---------|
| R0 | Schedule stakeholder interviews (min 5), document macro process (5-7 steps), identify 5+ pain points, create 1-page overview, stakeholder map |
| R1 | Detailed process walk-throughs, quantify pain points (time/cost/compliance/exceptions), shadow IT discovery, write 10-15 page AS-IS, submit for stakeholder review |
| R2 | Deep-dive exception paths, data mapping (legacy→new), detailed business rules, update AS-IS to 40-50 pages |
| R3 | Hypercare observations, performance telemetry review, bug triage, update BPMN to match reality |

#### Domain Product Owner

| Ring | Actions |
|------|---------|
| R0 | Define 5-10 macro-requirements, identify personas, sketch key user journeys, proto-PRD (1 page) |
| R1 | Detailed requirements, define acceptance criteria, identify NFRs, full PRD with epics (10-20 pages) |
| R2 | Break epics into user stories, write Gherkin acceptance criteria, scenario testing, full PRD (40+ pages) |
| R3 | Living PRD maintenance, prioritize bugs vs features, drive adoption metrics |

#### Domain Process Architect

| Ring | Actions |
|------|---------|
| R0 | Value Stream Map (5-7 steps, swimlanes) |
| R1 | BPMN L1 (happy path + main alternatives, decision points, 5-10 pages) |
| R2 | BPMN L2 (sub-processes, exception paths, business rule annotations, data flows, 20-30 pages) |
| R3 | BPMN L3 (executable, performance metrics per step, continuous optimization) |

#### Domain Solution Architect

| Ring | Actions |
|------|---------|
| R0 | Technology assessment sketch, rough sizing, major constraints |
| R1 | C4 L2 diagram, technology choices, integration patterns, draft data model (10-15 pages) |
| R2 | C4 L3 detailed, API contracts (OpenAPI), complete data model, migration strategy, deployment architecture (30+ pages) |
| R3 | Code-level documentation, performance monitoring, deployment runbooks, technical debt log |

#### Domain Builder

| Ring | Actions |
|------|---------|
| R0 | Nothing (or UI mockup for validation) |
| R1 | Spike/prototype on risky assumptions |
| R2 | MVP implementation, unit tests, integration tests, performance tests, code review |
| R3 | Full implementation, hardening, production deployment, monitoring, hypercare on-call |

#### Domain Change Agent

| Ring | Actions |
|------|---------|
| R0 | Stakeholder impact assessment, resistance mapping |
| R1 | Change strategy per group, communication plan, adoption KPIs |
| R2 | Training curriculum, user documentation, pilot plan |
| R3 | Training delivery, hypercare, adoption metrics, feedback loops |

### 7.4 Platform Guild Actions

| Timeline | Actions |
|----------|---------|
| Week 1 | Infrastructure needs assessment, cloud landing zone started, CI/CD strategy, data architecture sketch, security requirements |
| Week 2-3 | Landing zone implemented, CI/CD pipelines for priority domains, data coexistence strategy, event broker configured, API Gateway designed |
| Week 4+ | Continuous optimization, capacity planning, monitoring stack, security hardening |

### 7.5 Ring 0 Checklist: "Do we understand the domain?"

- [ ] 1-2 page domain overview written
- [ ] Key stakeholders interviewed (min 5)
- [ ] Macro process documented (5-7 steps)
- [ ] Major systems named
- [ ] Pain points listed (5+)
- [ ] Value Stream Map drawn (swimlanes, entry/exit points)
- [ ] Stakeholder map complete
- [ ] Technology assessment sketch
- [ ] **Gate decision:** Stakeholders agree macro view is accurate → proceed to R1?

### 7.6 Ring 1 Checklist: "Can we specify the target?"

- [ ] 10-15 page AS-IS detailed & stakeholder-approved
- [ ] Pain points quantified (time, cost, compliance gap, % exceptions)
- [ ] Shadow IT inventoried
- [ ] BPMN L1 complete (happy path + main exceptions)
- [ ] Architecture[R1] (C4 L2, technology choices, integration patterns)
- [ ] PRD[R1] (epics, personas, journeys, high-level acceptance criteria)
- [ ] Change strategy sketched
- [ ] Dependencies to other domains mapped
- [ ] Core Model candidates identified
- [ ] **Gate decision:** Foundations solid → proceed to R2?

### 7.7 Ring 2 Checklist: "Can we build & deploy?"

- [ ] 40-50 page AS-IS with all exception paths
- [ ] BPMN L2 (sub-processes, business rules, data flows, 20-30 pages)
- [ ] PRD[R2] (user stories, Gherkin acceptance criteria, NFRs, 40+ pages)
- [ ] Architecture[R2] (C4 L3, signed API contracts, complete data model, migration strategy)
- [ ] Prototype validates key assumptions
- [ ] Security & compliance review passed
- [ ] Training curriculum designed
- [ ] Team ready (allocated, trained on domain language)
- [ ] **Gate decision:** Build-ready → proceed to R3?

### 7.8 Ring 3 Checklist: "Is it working? Is it adopted?"

- [ ] All features implemented per PRD[R2]
- [ ] Unit tests >70% coverage
- [ ] Integration tests with dependent domains passing
- [ ] Performance within SLA
- [ ] Security & penetration testing passed
- [ ] Deployed to production (Blue-Green or Canary)
- [ ] Deployment runbook documented & rehearsed
- [ ] Rollback procedure tested
- [ ] Monitoring & alerting configured
- [ ] Training delivered (>90% completion)
- [ ] Hypercare active
- [ ] Adoption KPIs tracked
- [ ] Technical debt register documented
- [ ] **Sustain:** BPMN keeps evolving, optimization ongoing

---

## Appendix: Artifact Templates

Templates for each ring are available in the `templates/` directory:

| Ring | Templates |
|------|-----------|
| R0 | `as-is-domain.md`, `proto-prd.md`, `value-stream-map.md` |
| R1 | `as-is-detailed.md`, `prd-structured.md`, `architecture-sketch.md`, `bpmn-l1-l2.md`, `context-map.md` |
| R2 | `functional-spec.md`, `architecture-detailed.md`, `bpmn-l3-executable.md` |
| R3 | `living-prd.md`, `operations-manual.md`, `hypercare-log.md` |

---

*Apertura Method — Built by [eXalt Consulting](https://www.exalt-it.com)*
