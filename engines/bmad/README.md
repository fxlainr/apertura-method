# BMAD Engine Integration

## Overview

[BMAD](https://github.com/bmad-code-org/BMAD-METHOD) (Breakthrough Method for Agile AI-Driven Development) is one possible **domain execution engine** within the Apertura Method framework. BMAD handles the detailed design and implementation work for individual domains, while Apertura provides program governance, cross-domain coordination, and resolution ring structure.

---

## Apertura vs. BMAD: Responsibility Split

| Scope | Apertura | BMAD |
|-------|----------|------|
| **Program governance** | Program Director, steering, Width×Depth | — |
| **Cross-domain architecture** | Context Maps, integration contracts, Shared Kernels | — |
| **Core Model arbitration** | Standard vs Specific decisions | — |
| **Quality gates across domains** | Resolution Tracker, Quality Orchestrator | — |
| **Single-domain discovery** | — | Business Domain Analysis |
| **Single-domain strategy** | — | Strategic Domain Design |
| **Single-domain process design** | — | Process Domain Design |
| **Single-domain solution design** | — | Solution Design |
| **Single-domain delivery** | — | Development & Delivery |

**In short:** Apertura = how you orchestrate N squads across N domains. BMAD = how one squad builds one product.

---

## Ring Alignment

BMAD's five phases map to Apertura's four resolution rings:

### R0 (Discovery & Strategy) — BMAD Phases 1-2

| BMAD Phase | Apertura Output |
|---|---|
| Business Domain Analysis | AS-IS domain document, stakeholder map |
| Strategic Domain Design (Proto) | Proto-PRD, value stream map |

### R1 (Detailed Design) — BMAD Phases 2-3

| BMAD Phase | Apertura Output |
|---|---|
| Strategic Domain Design (Full) | Structured PRD (personas, journeys, epics) |
| Process Domain Design | BPMN L1, process flows, shadow IT inventory |

### R2 (Build Preparation) — BMAD Phase 4

| BMAD Phase | Apertura Output |
|---|---|
| Solution Design | C4 L3 architecture, API contracts, data model |
| Builder (starts at R2) | Functional spec, skeleton code, BPMN L2-L3 |

### R3 (Production Delivery) — BMAD Phase 5

| BMAD Phase | Apertura Output |
|---|---|
| Development & Delivery | Production code, living PRD, hypercare log |

---

## BPMN Progression

| Ring | BPMN Level | Owner | Executable? |
|------|-----------|-------|-------------|
| R0-R1 | L1 (Business Process Diagram) | Domain Process Architect | No |
| R1-R2 | L2 (Detailed Sub-Processes) | Domain Process Architect | No |
| R2-R3 | L3 (Executable Specification) | Solution Architect + Builders | Yes |
| R3+ | Living (Updated from production) | Operations + Domain team | Yes |

---

## Quality Gates: Shared Responsibility

| Gate | BMAD Owner | Apertura Owner |
|------|------------|----------------|
| Code coverage > 70% | Domain Builder | Quality Orchestrator (validates) |
| Acceptance criteria met | Domain PO | Domain Builder (implements) |
| BPMN L1/L2/L3 complete | Domain Process Architect | BPMN Keeper (consolidates) |
| API contracts validated | Solution Architect | Integration Architect (cross-domain) |
| Data migration validated | Domain Analyst + Builder | Data Architect (global strategy) |
| Security scanning passed | Builder | Security & Compliance (enforces) |

---

## Decision Framework

When a domain faces a decision:

1. **Domain-internal** → BMAD domain team decides (PO + Solution Architect)
2. **Multi-domain** → Cross-Domain Architect involved
3. **Violates Core Model** → Core Model Guardian arbitrates
4. **Program-impacting** → Program Director decides (escalation)

All decisions logged as ADRs by Decision Historian.

---

## How to Use

1. **Instantiate Apertura:** Copy `config/program-config.yaml`, define your domains
2. **Instantiate BMAD per Domain:** Each domain gets a BMAD squad following BMAD phases
3. **Use Apertura Templates:** Domain teams use `templates/R0/`, `templates/R1/`, etc.
4. **Governance:** Program Director uses Apertura resolution framework; domain teams use BMAD methodology internally

---

## Engine-Agnostic Note

BMAD is the first supported engine, but Apertura is designed to work with any domain execution framework. The `engines/` directory can host alternative integrations. The key contract: the engine must produce artifacts compatible with Apertura's ring-level templates.

---

## References

- [Apertura Framework](../../docs/framework.md)
- [BMAD Methodology](https://github.com/bmad-code-org/BMAD-METHOD)
- [Beaumanoir Case Study](../../examples/beaumanoir/README.md)
- [Agent Definitions](../../agents/)
- [Templates](../../templates/)
