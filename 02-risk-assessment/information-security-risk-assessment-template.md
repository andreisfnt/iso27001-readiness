# Information Security Risk Assessment

**Organization:** [Name]  
**Assessment reference:** [RA-XXXX]  
**Version:** 1.0  
**Date:** [Date]  
**Owner:** [CISO / IT Manager]  
**Reviewed by:** [Name]  
**Next review:** [Date - recommend annual or after significant change]

---

## Purpose

This document records the organization's information security risk assessment, conducted in accordance with ISO 27001:2022 Clause 6.1.2. It identifies information security risks, assesses their likelihood and impact, and supports decisions about risk treatment.

The risk assessment is a living document. It must be reviewed at planned intervals and whenever significant changes occur to the organization, its environment, or its systems.

---

## Risk assessment criteria

### Risk scoring

Risks are assessed on two dimensions:

**Likelihood** - the probability that the risk event will occur:

| Score | Label | Description |
|-------|-------|-------------|
| 1 | Low | Unlikely to occur. No known history of this event at the organization. Industry occurrence is rare. |
| 2 | Medium | Could occur. Some history or precedent exists. Industry occurrence is periodic. |
| 3 | High | Likely to occur or has occurred before. Industry occurrence is frequent. |

**Impact** - the consequence to the organization if the risk event occurs:

| Score | Label | Description |
|-------|-------|-------------|
| 1 | Low | Minimal disruption. Limited data exposure. No regulatory consequence. Recoverable quickly with minimal cost. |
| 2 | Medium | Significant operational disruption or data exposure. Potential regulatory attention. Moderate recovery effort and cost. |
| 3 | High | Major disruption to critical operations, significant data breach, regulatory penalty likely, reputational damage, high recovery cost. |

**Risk rating = Likelihood x Impact:**

| | Impact 1 | Impact 2 | Impact 3 |
|-|----------|----------|----------|
| **Likelihood 1** | 1 - Low | 2 - Low | 3 - Medium |
| **Likelihood 2** | 2 - Low | 4 - Medium | 6 - High |
| **Likelihood 3** | 3 - Medium | 6 - High | 9 - Critical |

### Risk acceptance threshold

| Risk rating | Treatment required |
|-------------|-------------------|
| 1-2 (Low) | Accept - monitor at annual review |
| 3-4 (Medium) | Treat or accept with documented justification |
| 6 (High) | Treat - treatment plan required |
| 9 (Critical) | Treat urgently - escalate to senior leadership |

---

## Asset and threat scope

### Information assets in scope

| Asset ID | Asset name | Asset type | Owner | Classification |
|----------|-----------|-----------|-------|----------------|
| A-001 | | [Data / System / Service / Physical] | | [Public / Internal / Confidential / Restricted] |
| A-002 | | | | |
| A-003 | | | | |

**Asset types:**
- Data: databases, files, email, backups, documentation
- Systems: servers, endpoints, network infrastructure, cloud platforms
- Services: business processes, SaaS applications, communications
- Physical: office premises, data rooms, portable equipment

### Threat categories considered

The following threat categories have been considered in this assessment:

- [ ] Malware and ransomware
- [ ] Phishing and social engineering
- [ ] Unauthorized access (external)
- [ ] Unauthorized access (internal / insider threat)
- [ ] Credential compromise
- [ ] Unpatched vulnerabilities / exploitation
- [ ] Third-party / supply chain compromise
- [ ] Data loss or leakage (accidental)
- [ ] Data loss or leakage (deliberate)
- [ ] Physical theft or loss of devices
- [ ] Physical security breach
- [ ] Natural disaster / environmental incident
- [ ] Power or utility failure
- [ ] System or hardware failure
- [ ] Human error
- [ ] Denial of service
- [ ] Regulatory non-compliance
- [ ] AI / shadow AI data exposure
- [ ] Other: ___________________

---

## Risk register

Add one row per identified risk. Risks can be identified from the threat categories above, from the gap analysis, from past incidents, or from business knowledge of the environment.

| Risk ID | Risk description | Asset(s) affected | Threat | Vulnerability exploited | Likelihood (1-3) | Impact (1-3) | Inherent risk score | Current controls | Likelihood after controls | Impact after controls | Residual risk score | Treatment decision | Treatment action | Owner | Target date | Status |
|---------|-----------------|------------------|--------|------------------------|-----------------|--------------|--------------------|-----------------|--------------------------|-----------------------|--------------------|--------------------|-----------------|-------|-------------|--------|
| R-001 | | | | | | | | | | | | Accept / Treat / Transfer / Avoid | | | | |
| R-002 | | | | | | | | | | | | | | | | |
| R-003 | | | | | | | | | | | | | | | | |

**Treatment options:**

| Option | Description |
|--------|-------------|
| Treat (Mitigate) | Implement controls to reduce likelihood or impact to an acceptable level |
| Accept | Residual risk is within acceptable threshold; no further action required. Document the decision. |
| Transfer | Transfer risk to a third party (e.g., cyber insurance, outsourcing) |
| Avoid | Eliminate the activity or asset that introduces the risk |

---

## Risk treatment plan

For all risks where treatment is required, document the planned controls:

| Risk ID | Risk description | Residual risk score | Planned control(s) | Maps to Annex A control(s) | Owner | Target date | Status |
|---------|-----------------|--------------------|--------------------|--------------------------|-------|-------------|--------|
| | | | | | | | |

---

## Accepted risks

Risks accepted without treatment (or with accepted residual risk after treatment) must be documented with explicit approval:

| Risk ID | Risk description | Residual risk score | Justification for acceptance | Accepted by | Date | Review date |
|---------|-----------------|--------------------|-----------------------------|-------------|------|-------------|
| | | | | | | |

---

## Risk summary

| Risk level | Count - inherent | Count - residual |
|------------|-----------------|-----------------|
| Critical (9) | | |
| High (6) | | |
| Medium (3-4) | | |
| Low (1-2) | | |
| **Total** | | |

---

## Assessment sign-off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Risk assessment owner | | | |
| IT Manager / CISO | | | |
| Senior leadership representative | | | |

---

## Revision history

| Version | Date | Author | Summary |
|---------|------|--------|---------|
| 1.0 | | | Initial version |
