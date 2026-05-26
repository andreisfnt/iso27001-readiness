# ISO 27001:2022 Implementation Roadmap

**Purpose:** Step-by-step guide for running an ISO 27001:2022 implementation project from zero to certification readiness  
**Audience:** IT Manager, CISO, or implementation project lead  
**Standard:** ISO/IEC 27001:2022 (93 Annex A controls, 4 themes)

---

## How to use this document

This roadmap describes the sequence of work required to build a conformant Information Security Management System (ISMS) and prepare for ISO 27001 certification. It is structured as a project, not a checklist.

The three templates in this repository map to specific steps in the roadmap:

| Template | Step |
|----------|------|
| [Gap Analysis](../01-gap-analysis/iso27001-gap-analysis-template.md) | Step 3 - Assess current state |
| [Risk Assessment](../02-risk-assessment/information-security-risk-assessment-template.md) | Step 6 - Assess and treat risks |
| [Statement of Applicability](../03-statement-of-applicability/statement-of-applicability-template.md) | Step 7 - Produce the SoA |

Work through the roadmap in order. Each step produces documented outputs that later steps depend on.

---

## Overview: three phases

| Phase | Focus | Typical duration |
|-------|-------|-----------------|
| 1 - Plan | Understand current state, scope, and risk | 2-3 months |
| 2 - Implement | Build the ISMS, apply controls, train staff | 4-9 months |
| 3 - Certify | Internal audit, management review, external audit | 2-3 months |

Total timeline from zero to certification: typically 9-18 months depending on organization size, complexity, and starting maturity.

---

## Phase 1: Plan

### Step 1 - Assemble the implementation team

ISO 27001 is not an IT project. It requires involvement from IT, HR, legal, finance, and senior management. Treating it as IT-only is the most common reason implementations stall or fail certification.

**What you need:**

- An implementation project lead (IPL) with authority to assign tasks across departments and escalate to management. This person does not need to be technical - they need to be organized, credible, and have management backing.
- A senior management sponsor who approves the ISMS policy, resources, and risk treatment decisions. This cannot be delegated to IT.
- A representative or point of contact from each function whose processes touch information assets: HR (personnel security, onboarding, offboarding), legal/compliance (regulatory requirements, contracts), finance (asset ownership, budget), operations (process owners).
- An internal audit lead who is independent of the implementation work. This can be the same individual for small organizations if there is genuine separation between the audit and implementation roles.

**Outputs from this step:**

- Named individuals with defined roles and responsibilities for the ISMS
- Management commitment documented (can be a brief signed statement or meeting minutes)
- Project plan with target dates for each phase

---

### Step 2 - Understand the context and define ISMS scope

Before assessing gaps or risks, you need to know what you are protecting and why.

**Context (Clause 4.1 and 4.2):**

Identify the internal and external factors that affect information security in your organization. External factors include regulatory requirements (GDPR, sector-specific legislation), customer contractual requirements, and the threat landscape relevant to your industry. Internal factors include your organization's size and structure, the sensitivity of the information you hold, and any existing security controls or frameworks already in use.

Identify interested parties - regulators, customers, insurers, and others who have requirements or expectations related to your information security.

**Scope (Clause 4.3):**

Define the boundaries of the ISMS in writing. The scope statement must specify:

- Which parts of the organization are included (all, or specific business units, sites, or services)
- Which information assets and systems are in scope
- What is explicitly excluded and why

A narrow scope is not inherently wrong - it can make certification faster and more manageable - but exclusions must be justified and consistent with the risk treatment decisions you make later. An auditor will scrutinize scope boundaries that appear designed to exclude problem areas.

Document the scope in a standalone ISMS scope document or as a section of the information security policy.

**Outputs from this step:**

- Documented context (internal and external issues, interested parties and their requirements)
- Formal ISMS scope statement

---

### Step 3 - Assess current state (gap analysis)

Use the [ISO 27001:2022 Gap Analysis template](../01-gap-analysis/iso27001-gap-analysis-template.md).

The gap analysis covers two areas:

1. **Management system clauses (4-10):** Whether the organizational requirements for running an ISMS are met - policy, roles, objectives, audit, management review, and so on.
2. **Annex A controls (5-8):** Whether the 93 security controls are in place, partially in place, or absent.

Rate each item honestly. A gap analysis that overstates maturity produces a project plan that will miss gaps and fail at audit. The purpose is to identify where work is needed, not to demonstrate how well things are going.

Use the gap analysis outputs to prioritize work. Not every gap has equal weight. A missing information security policy (Clause 5.2) is a higher priority than a gap in cabling security (Control 7.12) for most organizations.

**Outputs from this step:**

- Completed gap analysis with ratings, gaps, and action owners
- Prioritized list of remediation actions
- Estimated timeline to certification readiness

---

### Step 4 - Establish the information security policy

The information security policy is required by Clause 5.2 and is the foundation document for the ISMS. Without it, nothing else has an authorization context.

The policy does not need to be lengthy. It must:

- State the organization's commitment to information security
- Set the framework for information security objectives
- Commit to meeting applicable legal, regulatory, and contractual requirements
- Commit to continual improvement of the ISMS

The policy must be approved by top management, communicated to all staff, and made available to external parties as appropriate. A policy that exists as a document but has not been communicated does not satisfy this requirement.

Supporting policies (acceptable use, access control, incident response, patch management, and others) sit beneath the top-level policy and provide operational detail. These can be developed in parallel with the implementation work.

**Outputs from this step:**

- Information security policy, approved by senior management
- Communication plan for distributing the policy

---

## Phase 2: Implement

### Step 5 - Define information security objectives

The ISMS must have documented objectives (Clause 6.2). These should be measurable, consistent with the policy, and tied to the risks and gaps identified in the earlier steps.

Objectives are not aspirations. Each objective needs: a metric, a target value, a measurement method, an owner, and a review frequency. A well-formed objective sounds like: "Reduce the mean time to apply critical patches to under 72 hours by [date], measured monthly by the IT operations team against the patch management log."

Objectives feed into monitoring and management review. If you cannot measure it, it is not an objective - it is a statement of intent.

**Outputs from this step:**

- Documented information security objectives with owners and metrics
- Method for collecting and reporting on objective progress

---

### Step 6 - Assess and treat information security risks

Use the [Information Security Risk Assessment template](../02-risk-assessment/information-security-risk-assessment-template.md).

The risk assessment is the core analytical work of the ISMS. It identifies what could go wrong (threats and vulnerabilities), assesses the likelihood and impact of each risk materializing, and determines how each risk will be treated.

**Risk treatment options:**

| Option | Description |
|--------|-------------|
| Treat (Mitigate) | Implement controls to reduce likelihood or impact |
| Accept | Risk is within tolerance; no action taken - decision documented |
| Transfer | Pass risk to a third party (cyber insurance, contractual transfer) |
| Avoid | Eliminate the activity or asset that introduces the risk |

Every treatment decision must be documented and approved by the risk owner. Accepted risks require explicit sign-off - "we know this risk exists and have decided not to treat it for these reasons."

The risk treatment plan lists all risks requiring mitigation, the controls to be applied, owners, and target dates. This plan drives the implementation work in the following steps.

**Outputs from this step:**

- Completed risk register with inherent and residual risk scores
- Risk treatment plan with control selections, owners, and target dates
- Accepted risks log with documented justifications

---

### Step 7 - Produce the Statement of Applicability

Use the [Statement of Applicability template](../03-statement-of-applicability/statement-of-applicability-template.md).

The SoA is a required document under Clause 6.1.3(d). It lists all 93 Annex A controls and records:

- Whether each control is applicable to the organization
- Whether each applicable control has been included in the ISMS
- Justification for any exclusions
- Current implementation status

The SoA must be consistent with the risk treatment plan. Controls selected in the risk treatment process must appear as included in the SoA. Controls excluded must have a documented justification - "not applicable" on its own is not sufficient. Auditors will challenge unsupported exclusions.

The SoA is a living document. It must be updated as the ISMS matures and controls move from planned to implemented.

**Outputs from this step:**

- Completed SoA covering all 93 controls
- SoA approved by ISMS owner and senior management

---

### Step 8 - Implement controls

With the risk treatment plan and SoA in place, this is where the practical implementation work happens. Controls are built, configured, tested, and documented.

Common implementation areas and the control themes they fall under:

- **Access control and identity management** (Annex A 5.15-5.18, 8.2-8.5): User provisioning, privileged access, MFA, access reviews
- **Endpoint and asset security** (Annex A 5.9-5.11, 8.1, 8.7-8.9): Asset inventory, MDM, endpoint protection, patch management
- **Network and infrastructure security** (Annex A 8.20-8.23): Firewall rules, network segmentation, VPN, remote access
- **Data protection** (Annex A 5.12-5.14, 8.10-8.12): Classification, labelling, DLP, encryption, secure disposal
- **Incident management** (Annex A 5.24-5.28): Incident response plan, detection capabilities, reporting procedures
- **Supplier management** (Annex A 5.19-5.23): Vendor assessments, contractual security requirements, supply chain controls
- **Business continuity** (Annex A 5.29-5.30): Backup and recovery, BC plans, ICT continuity
- **Physical security** (Annex A 7.1-7.14): Perimeter controls, access management, equipment security
- **HR security** (Annex A 6.1-6.8): Screening, security awareness training, offboarding procedures

For each control, maintain evidence of implementation. The auditor will ask to see it.

**Outputs from this step:**

- Controls implemented as defined in the risk treatment plan
- Evidence of implementation for each control (policies, configuration records, training records, screenshots, logs)
- Updated SoA reflecting current implementation status

---

### Step 9 - Build awareness and competence

Staff are both a security risk and a control. A well-trained, security-aware workforce directly reduces the likelihood of phishing, credential compromise, and accidental data loss.

Clause 7.2 requires that persons doing ISMS-related work are competent. Clause 7.3 requires that all personnel understand the information security policy, their role in the ISMS, and the consequences of non-conformity.

Minimum requirements:

- Security awareness training for all staff at onboarding and on a recurring basis
- Targeted training for IT and operations staff on their specific ISMS responsibilities
- A mechanism for staff to report security events (Annex A 6.8)

Awareness is not a one-time exercise. A record of training completion is required evidence.

**Outputs from this step:**

- Security awareness training delivered and records retained
- Staff aware of the information security policy and their obligations

---

## Phase 3: Certify

### Step 10 - Conduct an internal audit

Clause 9.2 requires a formal internal audit before management review and before the external certification audit.

The internal audit tests whether the ISMS:

- Conforms to the organization's own ISMS requirements
- Conforms to the requirements of ISO 27001:2022
- Is effectively implemented and maintained

The auditor must be independent of the areas being audited. For small organizations, this may mean engaging an external consultant. The audit must cover the full ISMS scope.

Audit findings (nonconformities and observations) must be documented, reported to management, and tracked to closure. Significant nonconformities found in the internal audit are better found here than by an external auditor.

**Outputs from this step:**

- Internal audit plan and completed audit report
- Nonconformity log with root cause analysis and corrective actions
- Evidence that corrective actions have been completed

---

### Step 11 - Management review

Clause 9.3 requires a formal management review of the ISMS at planned intervals. At minimum, this must occur before seeking certification.

The management review agenda must cover:

- Status of actions from previous reviews
- Changes in internal and external context relevant to the ISMS
- Information security performance (nonconformities, monitoring results, audit findings, objective progress)
- Feedback from interested parties
- Risk assessment results and risk treatment plan status
- Opportunities for continual improvement

The review must produce documented decisions and assigned actions. Minutes or a formal review record are required evidence.

**Outputs from this step:**

- Management review record with attendance, inputs reviewed, and decisions made
- Actions assigned with owners and target dates

---

### Step 12 - Prepare for the external audit

The certification audit is conducted in two stages:

**Stage 1 (documentation review):** The auditor reviews key ISMS documentation to confirm the ISMS is designed to meet the standard requirements. Key documents reviewed typically include: the ISMS scope, information security policy, risk assessment and treatment plan, SoA, internal audit records, management review records, and evidence of control implementation.

**Stage 2 (implementation audit):** The auditor interviews staff, reviews evidence, and tests that the ISMS is operating as documented. This is where controls are tested, not just described.

Common reasons certifications are deferred after Stage 2:

- SoA exclusions that are not adequately justified
- Risk treatment decisions that are not reflected in implemented controls
- No evidence that staff have been trained or are aware of the policy
- Internal audit has not been conducted or findings have not been closed
- Management review has not taken place

Prepare a document pack that maps each major requirement to its evidence. This makes the auditor's work easier and reduces the risk of gaps being overlooked.

**Outputs from this step:**

- Evidence pack organized by clause and control
- All internal audit nonconformities closed
- Management review completed

---

## Common pitfalls

| Pitfall | What goes wrong |
|---------|----------------|
| Treating it as an IT project | HR, legal, and management are not engaged. Personnel security, contractual requirements, and management commitment gaps cause certification to fail. |
| Scope is too narrow | Key risks fall outside scope. Auditor challenges the exclusions. |
| Risk assessment is not evidence-based | Ratings are assigned without justification. Auditor cannot validate the decisions. |
| SoA exclusions are not justified | "Not applicable" without explanation. Auditor challenges every exclusion without a documented reason. |
| Controls are implemented but not documented | The control exists but there is no evidence. Undocumented controls do not satisfy auditor requirements. |
| Internal audit is skipped or rushed | Nonconformities surface in the external audit instead. Stage 2 deferred. |
| Policy is not communicated | Policy exists as a document but staff are unaware of it. Fails Clause 7.3. |
| ISMS is built for the audit, not for operations | Controls are active during the audit period only. Surveillance audits (required annually) find that the ISMS has lapsed. |

---

## Document references

| Document | Purpose |
|----------|---------|
| [Gap Analysis](../01-gap-analysis/iso27001-gap-analysis-template.md) | Assess current maturity against all clauses and Annex A controls |
| [Risk Assessment](../02-risk-assessment/information-security-risk-assessment-template.md) | Identify, rate, and document treatment decisions for information security risks |
| [Statement of Applicability](../03-statement-of-applicability/statement-of-applicability-template.md) | Record inclusion or exclusion and implementation status for all 93 Annex A controls |
