# Governance Framework

A comprehensive governance repository that provides policies, standards, procedures, and guidelines to drive quality, security, and consistency. This framework is available for adoption by any repository.

## Framework Overview

This governance framework provides the complete governance documentation layer that organizations need, built on top of the Secure Controls Framework (SCF).

**What This Framework Provides:**
- Policies (management intent)
- Control Objectives (desired outcomes)
- Standards (mandatory requirements)
- Procedures (implementation guidance)
- Guidelines (recommended practices)

**What SCF Provides (Referenced):**
- Controls (~1,200 controls organized into 33 domains)
- Assessment Objectives (test criteria for controls)

This creates two complementary structures:

1. **Governance Documentation** - Cross-cutting policies, standards, and procedures that apply organization-wide (created by this framework)
2. **Controls Framework** - Domain-specific controls organized by functional area, directly linked to control objectives (adopted from SCF)

## Governance Documentation

### Component Definitions

#### Policy

High-level statements of management intent. Designed to influence decisions and guide the organization to achieve desired outcomes.

- Establishes management's intent and doesn't change often
- Enforced by standards and implemented by procedures
- Addresses strategic needs
- Answers "what" and "why", never "how"
- **There is never a justifiable reason to have an exception to a policy.** Exceptions apply only at the standard or procedure level

#### Control Objective

Leading practices that identify desired outcomes to be achieved.

- Describes what is to be achieved as a result of implementing controls
- Where applicable, linked to laws, regulations, and frameworks to align with reasonably-expected practices
- Establishes evidence of due diligence and due care
- Controls are directly linked to control objectives

#### Standard

Mandatory requirements regarding processes, actions, and/or configurations.

- Provides quantifiable, measurable requirements
- Granular requirements that enforce policies
- Changes as technologies and practices evolve
- Designed to satisfy controls and control objectives

#### Procedure

A documented set of steps necessary to perform a specific task or process in conformance with applicable standards.

- Establishes how tasks are performed to meet requirements in standards and controls
- Addresses "how" the organization operationalizes a policy, standard, or control
- Generally the responsibility of the process owner / asset custodian
- Without documented procedures, there is no defendable evidence of due care practices

#### Guideline

Recommended practices based on industry-recognized secure practices.

- Augments standards when discretion is permissible
- Unlike standards, guidelines allow individuals/teams to apply discretion or leeway
- Not mandatory

### Relationships

```mermaid
erDiagram
    POLICY ||--o{ STANDARD : "enforced by"
    STANDARD ||--o{ PROCEDURE : "operationalized by"
    STANDARD ||--o{ CONTROL-OBJECTIVE : "satisfies"
    STANDARD }o--o{ GUIDELINE : "augmented by"
    CONTROL-OBJECTIVE ||--o{ CONTROL : "linked to"
    CONTROL ||--o{ ASSESSMENT-OBJECTIVE : "tested by"
    CONTROL }o--|| DOMAIN : "organized by"
    PROCEDURE }o--o{ CONTROL : "implements"
```

**Key Relationships:**

- **Policies** establish management intent and are enforced by standards
- **Control objectives** identify leading practices and desired outcomes
- **Standards** provide quantifiable requirements that enforce policies and satisfy control objectives
- **Controls** are desired conditions organized by domain that directly link to control objectives
- **Procedures** operationalize standards and controls
- **Guidelines** augment standards but are not mandatory
- **Assessment objectives** define how to test controls
- **Policies have no exceptions** — exceptions only at the standard or procedure level

## Controls Framework

The Secure Controls Framework (SCF) provides approximately 1,200 controls organized into 33 domains. This governance framework adopts the SCF control structure and links it to our control objectives.

Controls are organized into **33 domains** following the Secure Controls Framework (SCF) model. Each domain contains specific controls that represent desired conditions expected to be met.

### The 33 Control Domains

| Code | Name | Description |
|------|------|-------------|
| **GOV** | Cybersecurity & Data Protection Governance | Organizations specify the development of an organization's cybersecurity & data protection program, including criteria to measure success, to ensure ongoing leadership engagement and risk management. |
| **AAT** | Artificial Intelligence & Autonomous Technologies | Organizations ensure Artificial Intelligence (AI) and autonomous technologies are designed to be reliable, safe, fair, secure, resilient, transparent, explainable and data privacy-enhanced. In addition, AI-related risks are governed according to technology-specific considerations to minimize emergent properties or unintended consequences. |
| **AST** | Asset Management | Organizations ensure technology assets are properly managed throughout the lifecycle of the asset, from procurement through disposal, ensuring only authorized devices are allowed to access the organization's network and to protect the organization's data that is stored, processed or transmitted on its assets. |
| **BCD** | Business Continuity & Disaster Recovery | Organizations establish processes that will help the organization recover from adverse situations with minimal impact to operations, as well as provide the capability for e-discovery. |
| **CAP** | Capacity & Performance Planning | Organizations prevent avoidable business interruptions caused by capacity and performance limitations by proactively planning for growth and forecasting, as well as requiring both technology and business leadership to maintain situational awareness of current and future performance. |
| **CHG** | Change Management | Organizations ensure both technology and business leadership proactively manage change, including the assessment, authorization and monitoring of technical changes across the enterprise so as to not impact production systems uptime and allow easier troubleshooting of issues. |
| **CLD** | Cloud Security | Organizations govern the use of private and public cloud environments (e.g., IaaS, PaaS and SaaS) to holistically manage risks associated with third-party involvement and architectural decisions, as well as to ensure the portability of data to change cloud providers, if needed. |
| **CPL** | Compliance | Organizations ensure controls are in place to ensure adherence to applicable statutory, regulatory and contractual compliance obligations, as well as internal company standards. |
| **CFG** | Configuration Management | Organizations establish and maintain the integrity of systems. Without properly documented and implemented configuration management controls, security features can be inadvertently or deliberately omitted or rendered inoperable, allowing processing irregularities to occur or the execution of malicious code. |
| **MON** | Continuous Monitoring | Organizations establish and maintain ongoing situational awareness across the enterprise through the centralized collection and review of security-related event logs. Without comprehensive visibility into infrastructure, operating system, database, application and other logs, the organization will have "blind spots" in its situational awareness that could lead to system compromise, data exfiltration, or unavailability of needed computing resources. |
| **CRY** | Cryptographic Protections | Organizations ensure the confidentiality and integrity of its data through implementing appropriate cryptographic technologies to protect systems, applications, services and data. |
| **DCH** | Data Classification & Handling | Organizations ensure that technology assets, both electronic and physical, are properly classified and measures implemented to protect the organization's data from unauthorized disclosure, or modification, regardless if it is being transmitted or stored. Applicable statutory, regulatory and contractual compliance requirements dictate the minimum safeguards that must be in place to protect the confidentiality, integrity and availability of data. |
| **EMB** | Embedded Technology | Organizations specify the development, proactive management and ongoing review of security embedded technologies, including hardening of the "stack" from the hardware, firmware and software to transmission and service protocols used for Internet of Things (IoT) and Operational Technology (OT) devices. |
| **END** | Endpoint Security | Organizations ensure that endpoint devices are appropriately protected from security threats to the device and its data. Applicable statutory, regulatory and contractual compliance requirements dictate the minimum safeguards that must be in place to protect the confidentiality, integrity, availability and safety considerations. |
| **HRS** | Human Resources Security | Organizations create a cybersecurity & data privacy-minded workforce and an environment that is conducive to innovation, considering issues such as culture, reward and collaboration. |
| **IAC** | Identification & Authentication | Organizations implement the concept of "least privilege" through limiting access to the organization's systems and data to authorized users only. |
| **IRO** | Incident Response | Organizations establish and maintain a viable and tested capability to respond to cybersecurity or data privacy-related incidents in a timely manner, where organizational personnel understand how to detect and report potential incidents. |
| **IAO** | Information Assurance | Organizations ensure the adequacy of cybersecurity & data privacy controls in development, testing and production environments. |
| **MNT** | Maintenance | Organizations ensure that technology assets are properly maintained to ensure continued performance and effectiveness. Maintenance processes apply additional scrutiny to the security of end-of-life or unsupported assets. |
| **MDM** | Mobile Device Management | Organizations govern risks associated with mobile devices, regardless of ownership (organization-owned, employee-owned or third-party owned). Wherever possible, technologies are employed to centrally manage mobile device access and data storage practices. |
| **NET** | Network Security | Organizations ensure sufficient cybersecurity & data privacy controls are architected to protect the confidentiality, integrity, availability and safety of the organization's network infrastructure, as well as to provide situational awareness of activity on the organization's networks. |
| **PES** | Physical & Environmental Security | Organizations minimize physical access to the organization's systems and data by addressing applicable physical security controls and ensuring that appropriate environmental controls are in place and continuously monitored to ensure equipment does not fail due to environmental threats. |
| **PRI** | Data Privacy | Organizations align data privacy engineering decisions with the organization's overall data privacy strategy and industry-recognized leading practices to secure Personal Data (PD) that implements the concept of data privacy by design and by default. |
| **PRM** | Project & Resource Management | Organizations ensure that security-related projects have both resource and project/program management support to ensure successful project execution. |
| **RSK** | Risk Management | Organizations ensure that the business unit(s) that own the assets and / or processes involved are made aware of and understand all applicable cybersecurity & data privacy-related risks. The cybersecurity & data privacy teams advise and educate on risk management matters, while it is the business units and other key stakeholders that ultimately own the risk. |
| **SEA** | Secure Engineering & Architecture | Organizations align cybersecurity engineering and architecture decisions with the organization's overall technology architectural strategy and industry-recognized leading practices to secure networked environments. |
| **OPS** | Security Operations | Organizations ensure appropriate resources and a management structure exists to enable the service delivery of cybersecurity, physical security and data privacy operations. |
| **SAT** | Security Awareness & Training | Organizations develop a cybersecurity & data privacy-minded workforce through continuous education activities and practical exercises. |
| **TDA** | Technology Development & Acquisition | Organizations ensure that cybersecurity & data privacy principles are implemented into any products/solutions, either developed internally or acquired, to make sure that the concepts of "least privilege" and "least functionality" are incorporated. |
| **TPM** | Third-Party Management | Organizations ensure that cybersecurity & data privacy risks associated with third-parties are minimized and enable measures to sustain operations should a third-party become compromised, untrustworthy or defunct. |
| **THR** | Threat Management | Organizations establish a capability to proactively identify and manage technology-related threats to the cybersecurity & data privacy of the organization's systems, data and business processes. |
| **VPM** | Vulnerability & Patch Management | Organizations proactively manage the risks associated with technical vulnerability management that includes ensuring good patch and change management practices are utilized. |
| **WEB** | Web Security | Organizations address the risks associated with Internet-accessible technologies by hardening devices, monitoring system file integrity, enabling auditing, and monitoring for malicious activities. |

*Domain definitions are based on the Secure Controls Framework (SCF) 2025.4*

### Assessment Objectives

Assessment objectives provide criteria for testing whether controls are properly implemented.

- Provides objective criteria that must be satisfied to determine whether a control is implemented and operating as intended
- Authoritative source of guidance for assessing controls to generate evidence
- All assessment objectives associated with a control must be satisfied to conclude the control is properly implemented
- Multiple assessment objectives may be associated with a single control

## Repository Structure

```
governance/
├── README.md                          # Framework overview
├── AGENTS.md                          # AI agent guidance
│
├── policies/                          # Management intent (cross-cutting)
│   ├── README.md                      # Policy index
│   └── ...
│
├── control-objectives/                # Desired outcomes (cross-cutting)
│   ├── README.md                      # Control objectives index
│   └── ...
│
├── standards/                         # Mandatory requirements (cross-cutting)
│   ├── README.md                      # Standards index
│   └── ...
│
├── procedures/                        # Implementation steps (cross-cutting)
│   ├── README.md                      # Procedures index
│   └── ...
│
├── guidelines/                        # Recommended practices (cross-cutting)
│   ├── README.md                      # Guidelines index
│   └── ...
│
├── controls/                          # SCF controls (domain-organized)
│   ├── README.md                      # Controls framework overview
│   ├── domains.md                     # 33 domains reference
│   ├── GOV-governance/
│   │   └── README.md                  # Domain description and controls index
│   ├── AAT-ai-autonomous/
│   │   └── README.md
│   ├── AST-asset-management/
│   │   └── README.md
│   ├── BCD-business-continuity/
│   │   └── README.md
│   ├── CAP-capacity-performance/
│   │   └── README.md
│   ├── CHG-change-management/
│   │   └── README.md
│   ├── CLD-cloud-security/
│   │   └── README.md
│   ├── CPL-compliance/
│   │   └── README.md
│   ├── CFG-configuration/
│   │   └── README.md
│   ├── MON-monitoring/
│   │   └── README.md
│   ├── CRY-cryptography/
│   │   └── README.md
│   ├── DCH-data-classification/
│   │   └── README.md
│   ├── EMB-embedded-tech/
│   │   └── README.md
│   ├── END-endpoint-security/
│   │   └── README.md
│   ├── HRS-human-resources/
│   │   └── README.md
│   ├── IAC-identity-access/
│   │   └── README.md
│   ├── IRO-incident-response/
│   │   └── README.md
│   ├── IAO-information-assurance/
│   │   └── README.md
│   ├── MNT-maintenance/
│   │   └── README.md
│   ├── MDM-mobile-device/
│   │   └── README.md
│   ├── NET-network-security/
│   │   └── README.md
│   ├── PES-physical-security/
│   │   └── README.md
│   ├── PRI-data-privacy/
│   │   └── README.md
│   ├── PRM-project-management/
│   │   └── README.md
│   ├── RSK-risk-management/
│   │   └── README.md
│   ├── SEA-secure-engineering/
│   │   └── README.md
│   ├── OPS-security-operations/
│   │   └── README.md
│   ├── SAT-security-training/
│   │   └── README.md
│   ├── TDA-tech-development/
│   │   └── README.md
│   ├── TPM-third-party/
│   │   └── README.md
│   ├── THR-threat-management/
│   │   └── README.md
│   ├── VPM-vulnerability-patch/
│   │   └── README.md
│   └── WEB-web-security/
│       └── README.md
│
├── templates/                         # Reusable templates
│   ├── policy-template.md
│   ├── standard-template.md
│   ├── procedure-template.md
│   ├── exception-request.md
│   └── control-implementation.md
│
└── adoption/                          # Adoption guidance
    ├── README.md                      # How to adopt this framework
    ├── quickstart.md
    └── examples/
        └── sample-AGENTS.md
```

**Key Design Principles:**

- **Clear separation** - Each governance component type has its own directory
- **Cross-cutting governance** - Policies, control objectives, standards, procedures, and guidelines are organization-wide, not domain-specific
- **Domain-organized controls** - SCF controls organized by 33 functional domains, each linking back to cross-cutting control objectives
- **Discoverability** - README in each directory serves as index
- **Adoption support** - Templates and examples for repositories adopting the framework

## Adopting This Framework

Repositories can adopt this governance framework by:

1. Referencing this repository as the authoritative source
2. Including a pointer in their `AGENTS.md` file to this governance framework
3. Implementing applicable controls from relevant domains
4. Following the policies, standards, and procedures defined here

See `AGENTS.md` for guidance on how AI agents should interpret and apply this framework.

## Exception Process

- **Policies**: No exceptions permitted
- **Standards**: Exceptions may be granted with documented justification and approval
- **Procedures**: Exceptions may be granted with documented justification and approval
- **Guidelines**: Optional by nature, no exception process needed
- **Controls**: Compensating controls may be implemented with documented justification

All exceptions must be documented, time-bound, and include a remediation plan.
