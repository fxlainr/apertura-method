# Contributing to Apertura Method

Thank you for your interest in contributing to the Apertura Method framework. This guide explains how to propose changes, follow our branching strategy, and submit pull requests.

---

## Code of Conduct

All contributors must:
- Be respectful and inclusive of diverse perspectives
- Assume good intent
- Focus on the work, not the person
- Escalate conflicts to the framework maintainers

---

## Ways to Contribute

### 1. Report Issues or Suggestions

**If you notice:**
- Unclear terminology or definitions
- Missing or incomplete artifacts
- Misaligned ring definitions
- Gaps in templates or examples

**Do this:**
1. Open an issue in the repository with:
   - Title: Clear, descriptive
   - Description: What's the issue? Why does it matter? What should happen instead?
   - Labels: `bug`, `enhancement`, `documentation`, `question`
2. Maintainers will triage and assign

### 2. Improve Documentation

**Template Improvements:**
- Add clarity to ring-specific templates
- Add examples or case studies
- Improve narrative flow

**How to contribute:**
1. Fork the repository
2. Create a branch: `improve/template-clarity-[template-name]`
3. Make edits to `/templates/` or `/examples/`
4. Submit PR (see PR process below)

### 3. Add New Agents or Expand Existing Ones

**Agent Enhancements:**
- Define new specialized agent roles
- Expand agent personas or responsibilities
- Clarify agent interactions

**How to contribute:**
1. Fork the repository
2. Create a branch: `feature/agent-[agent-name]`
3. Create agent YAML file in appropriate subdirectory
4. Include:
   - metadata (id, name, icon, layer, capabilities)
   - persona (role, identity, communication style, principles)
   - resolution_behavior (R0/R1/R2/R3 specifics)
   - inputs and outputs
   - interactions with other agents
5. Submit PR (see process below)

### 4. Expand Program Config Templates

**Config Enhancements:**
- Add new sections or examples
- Clarify domain structure
- Improve quality gate definitions

**How to contribute:**
1. Fork the repository
2. Create a branch: `improve/config-[section-name]`
3. Edit `/config/program-config.yaml` template or create new example
4. Submit PR

### 5. Share Case Studies

**New Program Examples:**
- Beaumanoir is our first major case study; add yours
- Anonymize where necessary; focus on learnings
- Include program-config.yaml + README.md

**How to contribute:**
1. Fork the repository
2. Create a branch: `case-study/[program-name]`
3. Create directory: `/examples/[program-name]/`
4. Include:
   - `program-config.yaml` (instantiated config for your program)
   - `README.md` (case study narrative, lessons learned)
   - Optional: Photos, diagrams, metrics dashboards
5. Submit PR

---

## Branch Naming Convention

All branches must follow this pattern:

```
[type]/[description-in-kebab-case]
```

**Types:**
- `feature/` — New agent, new template section, new capability
- `improve/` — Enhance existing template, clarify documentation
- `fix/` — Fix error in template, incorrect definition, broken link
- `case-study/` — New program example or case study
- `docs/` — Documentation-only changes (README, CONTRIBUTING, etc.)

**Examples:**
- `feature/agent-stakeholder-mapper`
- `improve/template-clarity-functional-spec`
- `fix/ring-definition-typo`
- `case-study/acme-corp-oms`
- `docs/update-contributing-guide`

---

## Pull Request (PR) Process

### Step 1: Create PR with Clear Description

When you open a PR, include:

**Title:** Follow branch name convention, be concise
- ✅ Good: "Improve C4 Level 3 architecture template with network diagram section"
- ❌ Bad: "Updates"

**Description:** Explain what, why, and how:

```markdown
## What does this PR change?

Brief summary (2-3 sentences) of what's in this PR.

## Why is this change needed?

Explain the problem or gap it addresses.

## How was it tested?

- [ ] I read through all changes and ensured consistency
- [ ] If template: I created a sample artifact using this template
- [ ] If agent: I verified interactions with dependent agents
- [ ] If example: I validated config.yaml syntax with program-config schema

## Related Issues

Closes #123 (if fixing an issue)

## Checklist

- [ ] I've followed branch naming convention
- [ ] My content is consistent with Apertura methodology
- [ ] I've used clear, concise language (French + English technical terms)
- [ ] I've updated any related cross-references
```

### Step 2: Respond to Review Feedback

Maintainers may suggest changes. When they do:
1. Acknowledge their feedback
2. Make changes directly to your branch (don't create new PR)
3. Reply to their comment when done
4. Do not force-push; let them see the history

### Step 3: Merge

Once approved, a maintainer will merge your PR. You do **not** need to self-merge.

---

## Style Guide

### Language & Tone

- **Primary Language:** French (descriptions, personas, principles)
- **Technical Terms:** English (API, BPMN, C4, ADR, CDC, etc.)
- **Tone:** Professional, clear, action-oriented
- **Audience:** Program directors, architects, domain teams

### Template Structure

All markdown templates should follow this pattern:

```markdown
# [Title] - Ring [0/1/2/3]

**[Key Metadata]**
- Date:
- Owner:
- Status:

---

## Executive Summary / Overview

[1-2 paragraphs explaining purpose]

---

## [Main Section 1]

[Content]

---

## [Main Section 2]

[Content]

---

## Next Steps / Transition Criteria

- [ ] Checklist item 1
- [ ] Checklist item 2
```

### YAML Agent Files

All agent files should follow this structure:

```yaml
agent:
  metadata:
    id: "apertura/layer/agent-name"
    name: "Agent Name"
    icon: "[emoji]"
    layer: "program-kernel|domain-squad|platform-guild|reference"
    capabilities: "capability1, capability2, capability3"
  persona:
    role: "French Title — English Subtitle"
    identity: "Narrative description of who this agent is and what they own"
    communication_style: "How do they communicate?"
    principles:
      - "Principle 1"
      - "Principle 2"
  resolution_behavior:
    R0: "What does this agent do in Ring 0?"
    R1: "What does this agent do in Ring 1?"
    R2: "What does this agent do in Ring 2?"
    R3: "What does this agent do in Ring 3?"
  inputs:
    - "input-source-1"
    - "input-source-2"
  outputs:
    - "output-artifact-1"
    - "output-artifact-2"
  interactions:
    - "other-agent-1"
    - "other-agent-2"
```

### Program Config Structure

Program configs should include:

```yaml
program:
  metadata: [name, client, version, dates, duration]
  domains: [list of 5-15 domains with priority, complexity, targets]
  resolution_strategy: [approach, ring definitions with gates]
  quality_gates_global: [gates applicable to all domains]
  agent_assignments: [team structure across layers]
  steering: [cadence, committee, escalation]
  communication: [channels, cadence, tools]
  risks_and_mitigations: [key risks and how addressed]
  success_criteria: [how do we know we succeeded?]
```

---

## Validation Checklist

Before submitting a PR, ensure:

### For Templates
- [ ] Template follows ring definition (R0-R3 appropriate content)
- [ ] Artifact is "immediately usable" (person can fill it in without confusion)
- [ ] Language is French with English technical terms
- [ ] All sections include explanatory headers and examples where helpful
- [ ] Transition checklist or next steps are clear

### For Agents
- [ ] Agent ID follows pattern: `apertura/[layer]/[agent-name]`
- [ ] Agent has icon emoji
- [ ] Persona clearly differentiates from similar agents
- [ ] Resolution behavior defined for all 4 rings
- [ ] Inputs and outputs match agent responsibilities
- [ ] Interactions reference other existing agents

### For Program Config
- [ ] YAML syntax is valid (can be parsed without errors)
- [ ] Domain count matches program scope (typically 5-15)
- [ ] Ring timeline is realistic (R0 4 weeks, R1 9 weeks, R2 17 weeks, R3 22 weeks)
- [ ] Quality gates are specific and measurable
- [ ] Agent assignments match framework (program-kernel, domain-squad, platform-guild, reference)

### For Case Studies
- [ ] `program-config.yaml` is fully instantiated (not a template)
- [ ] `README.md` tells the story: challenge, vision, program structure, lessons
- [ ] Data is anonymized or approved for public sharing
- [ ] Config contains realistic domain counts and timelines from actual program

### For Documentation
- [ ] All links are relative or point to correct paths
- [ ] No broken cross-references
- [ ] Examples match current framework definitions
- [ ] No deprecated terminology

---

## Common Questions

### Q: Can I suggest a new ring or modify ring definitions?

**A:** Ring definitions are core to Apertura. If you believe they need changing:
1. Open an issue describing the gap
2. Provide rationale and evidence
3. Maintainers will discuss with core team
4. Changes require broader consensus before implementation

### Q: My program used different agent names/roles. Can I propose alternatives?

**A:** Agent names and personas can evolve. If you've found:
- A missing agent type that's valuable
- Clearer terminology for an existing role
- Different interaction patterns that work better

Open an issue with your proposal and learnings from your program. We'll discuss inclusion.

### Q: Can I create templates for specific industries (healthcare, finance, retail)?

**A:** Yes! Industry-specific templates are valuable. Propose as new directory:
```
/templates/industry-specific/[industry]/[artifact-name].md
```

Include a README explaining industry-specific context and how these templates extend base Apertura templates.

### Q: How do I suggest improvements to the BMAD integration?

**A:** The BMAD integration is documented in `/engines/bmad/README.md`. Changes there should:
1. Not alter core Apertura ring definitions
2. Be validated against an actual program using BMAD + Apertura
3. Include evidence of the improvement's value

Open an issue linking to BMAD documentation and your proposed change.

---

## Maintenance & Versioning

### Versioning

Apertura uses semantic versioning: `MAJOR.MINOR.PATCH`

- **MAJOR:** Ring definitions change, or fundamental framework shift
- **MINOR:** New agents, new templates, new case studies
- **PATCH:** Documentation fixes, clarifications, typo fixes

### Release Cycle

- **Quarterly reviews:** Collect proposed changes, discuss with core team
- **Releases:** Typically 2-3 per year
- **Emergency fixes:** Critical errors can be released immediately

### What's Stable / What Can Change

**Stable (don't change without major version):**
- Ring definitions (R0, R1, R2, R3) and their durations
- Agent layer structure (program-kernel, domain-squad, platform-guild, reference)
- Core quality gates framework

**Can Evolve (minor/patch versions):**
- Agent definitions and personas (can be enriched)
- Template content and examples
- Documentation and case studies
- Tool recommendations

---

## Getting Help

If you have questions or need clarification:

1. **Check existing documentation:** Most answers are in `/README.md`, agent files, or templates
2. **Search closed issues:** Your question may have been answered
3. **Open a discussion:** Use "Discussion" tab to ask questions (not issues)
4. **Contact maintainers:** See MAINTAINERS.md file for contacts

---

## Recognition

Contributors are recognized in:
- Commit message author field (you retain credit)
- Release notes (when a PR is merged)
- Contributor list in README.md (major contributions)

Thank you for making Apertura better!

---

## Additional Resources

- **Apertura Framework:** See `/README.md` for overview
- **Agent Definitions:** See `/agents/` for current agent list and patterns
- **Templates:** See `/templates/` for exemplar artifacts at each ring
- **Case Studies:** See `/examples/` for real program applications

---

*Contributing Guide v1.0 — Last updated 2026-03-13*
