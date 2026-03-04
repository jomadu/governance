# Governance Repository — Task Summary

## Objective

Create a central governance repository that publishes policies, standards, and related governance artifacts to drive quality, security, and consistency across all repositories under `max-ai`. This repo serves as a living, authoritative source of truth that both humans and AI agents reference.

## Key Decisions

### Naming: `governance`

Chosen over `standards`, `guidance`, `grc`, `playbook`, and `baseline` because governance is the umbrella term that encompasses all component tiers — policies, standards, guidelines, and more — without implying rigidity or being too narrow.

### Scope

- Applies to all repositories under `max-ai`, including both code and non-code repos.
- Designed to eventually support collaborators and contributors.
- Repositories always follow the latest version (living document, no pinned versions).

### Priority Areas

1. **Consistency** and **operational** concerns first.
2. **Security** and **code quality** second.

### Agent Integration Pattern

- The governance repo's own `AGENTS.md` instructs agents on how to read the tiers and apply them.
- Each consuming repo's `AGENTS.md` includes a snippet pointing agents to the governance repo as the source of truth.
- This creates a "policy server without the server" — an MCP-like pattern using standard repo conventions rather than custom infrastructure.

## Governance Framework

### Component Hierarchy

The governance framework uses a formal hierarchy derived from GRC (Governance, Risk, Compliance) principles (ComplianceForge model):

```
Policy (management intent, "what" and "why")
  └─ Control Objective (desired condition / target outcome)
       └─ Control (safeguard that modifies risk)
            ├─ Standard (granular, measurable requirement)
            │    └─ Procedure (step-by-step how-to)
            └─ Assessment Objective (how to test the control)
  Guideline (recommended, not mandatory — parallel to the hierarchy)
```

### Component Definitions

#### 1. Policy

High-level statements of management intent (1-3 sentences). Designed to influence decisions and guide the organization to achieve desired outcomes.

- Policies exist to mitigate risks, including statutory, regulatory, and contractual obligations.
- Enforced by standards and implemented by procedures.
- Address strategic needs.
- **There is never a justifiable reason to have an exception to a policy.** Exceptions apply only at the standard or procedure level.
- Answers "what" and "why", never "how".

#### 2. Control Objective

Targets or desired conditions to be met. Describes what is to be achieved as a result of implementing controls.

- Where applicable, linked to laws, regulations, and frameworks to align with reasonably-expected practices.
- Establishes evidence of due diligence and due care.
- A standard applies organization-specific criteria to achieve a control objective.

#### 3. Control

Technical, administrative, or physical safeguards that manage risk through preventing, detecting, or lessening the ability of a threat to negatively impact processes.

- Controls are the nexus for managing risk.
- Directly map to standards, procedures, and control objectives.
- Control testing measures specific aspects of how standards are implemented and whether control objectives are met.

#### 4. Standard

Mandatory requirements regarding processes, actions, and/or configurations.

- Granular and prescriptive.
- Designed to satisfy controls and control objectives.
- Provides quantifiable, measurable requirements.

#### 5. Assessment Objective

A set of determination statements that express the desired outcome for assessing a control.

- Authoritative source of guidance for assessing controls to generate evidence.
- All assessment objectives associated with a control must be satisfied to conclude the control is properly implemented.

#### 6. Procedure / Control Activity

A documented set of steps necessary to perform a specific task or process in conformance with an applicable standard.

- Addresses "how" the organization operationalizes a policy, standard, or control.
- Generally the responsibility of the process owner / asset custodian.
- Without documented procedures, there is no defendable evidence of due care practices.

#### 7. Guideline / Supplemental Guidance

Recommended practices based on industry-recognized secure practices.

- Augments standards when discretion is permissible.
- Unlike standards, guidelines allow individuals/teams to apply discretion or leeway.
- Not mandatory.

### Relationships Between Components

- Policies have **no exceptions** — exceptions only at the standard or procedure level.
- Controls sit between control objectives (above) and standards/procedures (below) and are what gets assessed.
- Standards satisfy controls, not policies directly.
- Procedures operationalize standards — they are the "how".
- Guidelines are parallel — they augment but never replace standards.

### Example: Repository Management Domain

| Component | Example |
|-----------|---------|
| **Policy** | All organizational repositories shall be maintained in a documented, consistent, and secure state. |
| **Control Objective** | Repository contents are structured and documented such that contributors can onboard, operate, and audit effectively. |
| **Control** | Repositories implement a standardized file structure that includes required documentation artifacts. |
| **Standard** | Every repository must contain: README.md (with Purpose, Setup, Usage sections), LICENSE, AGENTS.md, and CONTRIBUTING.md. |
| **Assessment Objective** | Determine if all required files exist. Determine if README.md contains all required sections. |
| **Procedure** | 1. Copy README template from governance/templates. 2. Fill in Purpose section. 3. Fill in Setup section... |
| **Guideline** | Consider including an ADR directory for significant architectural decisions. |

## Proposed Repository Structure

```
governance/
├── README.md                              # Purpose, how to use, audience
├── AGENTS.md                              # How agents interpret and apply governance
├── LICENSE
├── framework.md                           # Defines the hierarchy, component definitions,
│                                          #   relationships, and exception process
├── domains/
│   ├── repository-management/
│   │   ├── policy.md                      # 1-3 sentence management intent
│   │   ├── control-objectives.md          # Desired conditions
│   │   ├── controls.md                    # Safeguards that modify risk
│   │   ├── standards.md                   # Measurable requirements
│   │   ├── assessment-objectives.md       # How to test controls
│   │   ├── procedures.md                  # Step-by-step operational how-to
│   │   └── guidelines.md                  # Recommended, not mandatory
│   ├── versioning/
│   │   └── ...
│   ├── documentation/
│   │   └── ...
│   └── ci-cd/
│       └── ...
└── templates/
    ├── AGENTS.md                          # Snippet for other repos to adopt
    └── domain/                            # Blank template for adding new domains
        ├── policy.md
        ├── control-objectives.md
        ├── controls.md
        ├── standards.md
        ├── assessment-objectives.md
        ├── procedures.md
        └── guidelines.md
```

### Design Rationale

- **Domain-centric, not component-centric** — all governance artifacts for a domain (e.g., repository management) live together, reflecting that all components flow from the domain's policy.
- **`framework.md`** — single document defining what each component means, how they relate, and the exception process. The first document agents should read.
- **`templates/domain/`** — makes it easy to add new domains with the correct structure.
- **`templates/AGENTS.md`** — the snippet consuming repos copy into their own `AGENTS.md`.

## Next Steps

- [ ] Scaffold the repository structure
- [ ] Write `framework.md` with component definitions and relationships
- [ ] Write `README.md` with purpose and usage instructions
- [ ] Write `AGENTS.md` for agent integration
- [ ] Create the `templates/AGENTS.md` snippet for consuming repos
- [ ] Create blank domain templates under `templates/domain/`
- [ ] Seed the first domain: repository management
- [ ] Identify additional priority domains (versioning, documentation, CI/CD)
