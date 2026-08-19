---
name: iso27001-grc-compliance
description: "Implement, assess, and audit Information Security Management Systems (ISMS / SGSI) based on ISO/IEC 27001:2022, ISO/IEC 27002:2022, and adjacent frameworks (LGPD/GDPR, ISO 27701, NIST CSF 2.0, SOC 2 Type II). Covers scope definition, ISO 27005 risk assessment with explicit appetite thresholds, Statement of Applicability (SoA) across all 93 controls, prerequisite baseline documents (Asset Inventory, ROPA/DPIA, CIS Baselines, IRP, Vendor Register), internal audit workflows (ISO 19011), and corrective action plans (CAPA). Use when the user mentions 'ISO 27001', 'ISO 27002', 'SGSI', 'ISMS', 'SoA', 'Declaração de Aplicabilidade', 'Gap Analysis', 'auditoria interna', 'adequação ISO', 'tratamento de risco', 'ROPA', 'DPIA', 'não conformidade', 'exceção de segurança', or needs to design, audit, or operate an enterprise GRC framework."
allowed-tools: Read, Grep, Glob, Bash, Write, WebSearch
---

# ISO/IEC 27001:2022 GRC Framework — Pragmatic ISMS Implementation & Audit Readiness

This skill operationalizes Information Security Management System (ISMS / SGSI) governance under **ISO/IEC 27001:2022**. It bridges executive-level policy with technical control implementation, prioritizing audit-defensible evidence over superficial checklist compliance.

Cross-references: `threat-modeling` for technical risk identification; `incident-triage` and `breach-patterns` for incident management controls (A.5.24–A.5.28); `privacy-engineering` for ISO/IEC 27701 and LGPD/GDPR mappings; `ai-risk-management` for ISO/IEC 42001 alignment.

---

## 1. Foundational Baseline Documents (Prerequisites Architecture)

Before evaluating controls or executing audits, the ISMS requires formal baseline artifacts. These documents prevent arbitrary scoring and provide the objective criteria required by external auditors:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ISMS BASELINE ARTIFACT TAXONOMY                      │
├──────────────────────────┬──────────────────────────┬───────────────────┤
│ 1. Governance & Criteria │ 2. Environment Context   │ 3. Tech Baselines │
│  • ISO 27005 5x5 Matrix  │  • Asset Inventory (CIA) │  • CIS Baselines  │
│  • Risk Appetite Policy  │  • ROPA / DPIA (LGPD)    │  • IRP (P1-P4)    │
│  • Data Classification   │  • Third-Party Register  │  • Secure SDLC    │
└──────────────────────────┴──────────────────────────┴───────────────────┘
```

### 1.1 Governance & Decision Criteria
- **Risk Assessment & Treatment Methodology (ISO 27005):** Formally approved $5 \times 5$ Impact vs. Likelihood matrix with quantified thresholds (Financial, Operational, Regulatory/LGPD, Reputational).
- **Risk Appetite & Tolerance Thresholds:** Documented boundary establishing which risk scores require mandatory technical mitigation versus those eligible for formal C-level risk acceptance.
- **Information Classification & Handling Standard:** Clear taxonomy (`Public`, `Internal`, `Confidential`, `Restricted`) with explicit handling rules for encryption at rest/in transit, DLP tagging, and retention.

### 1.2 Environment Context & Asset Registers
- **Information Asset Inventory (A.5.9):** Complete register mapping Asset ID, Owner (Asset Custodian), Classification, Location (AWS/Azure/GCP/On-Prem/SaaS), and C-I-A impact ratings.
- **Record of Processing Activities (ROPA) & DPIA (ISO 27701 / LGPD Art. 37 & 38):** Processing lifecycle mapping identifying legal basis, data categories, cross-border transfers, and security controls.
- **Critical Vendor & Third-Party Register (A.5.19–A.5.22):** Vendor tiering matrix tracking active DPAs, NDAs, SOC 2 Type II / ISO 27001 certifications, and annual assessment dates.

### 1.3 Technical Security Baselines & Operational Playbooks
- **Hardening Baselines (A.8.9):** Standard configuration baselines built on CIS Benchmarks or vendor-hardened guides for OS endpoints, server nodes, containers, and cloud IAM.
- **Incident Response Playbook & Communication Matrix (A.5.24–A.5.28):** Severity triage matrix (P1–P4), containment playbooks, and strict regulatory notification workflows (e.g., ANPD / Bacen 72h SLA).
- **Secure SDLC & Change Management Standard (A.8.28 & A.8.32):** Policy mandating CI/CD security gates (SAST, DAST, SCA dependency scanning, and mandatory PR approvals).

### 1.4 Continuous Improvement & Exception Mechanisms
- **Internal Audit Procedure (ISO 19011 / Clause 9.2):** Annual audit calendar, auditor independence criteria, sampling methodology, and Non-Conformity scoring.
- **Security Exception & Technical Debt Workflow:** Formal intake and approval mechanism for temporary deviations (e.g., legacy systems unable to support MFA), enforcing compensating controls, risk acceptance, and strict expiration dates (maximum 180 days).

---

## 2. Core Structure: Clauses (4–10) vs. Annex A Controls

ISO 27001:2022 splits requirements into mandatory management system clauses and reference controls.

```
┌─────────────────────────────────────────────────────────────┐
│                 Mandatory Clauses (4 to 10)                 │
│  4. Context  •  5. Leadership  •  6. Planning (Risk/SoA)    │
│  7. Support  •  8. Operation   •  9. Eval  •  10. Improve   │
└──────────────────────────────┬──────────────────────────────┘
                               │ Governs & Mandates
┌──────────────────────────────▼──────────────────────────────┐
│              Annex A: 93 Controls in 4 Themes               │
│  • Organizational (37)   • People (8)                       │
│  • Physical (14)         • Technological (34)               │
└─────────────────────────────────────────────────────────────┘
```

| Domain | Scope & Focus | Audit Focus / Artifacts |
|---|---|---|
| **Organizational (A.5)** | Policies, asset management, access governance, supplier risk, incident response | Approved InfoSec policies, asset inventory, third-party vendor assessments, NDA registers |
| **People (A.6)** | Screening, employment terms, awareness training, remote working | Signed contracts, background check records, phishing simulation logs, training rosters |
| **Physical (A.7)** | Physical perimeter, secure areas, equipment siting, clear desk/screen | Access badge logs, CCTV retention policies, visitor logs, clean desk audit sampling |
| **Technological (A.8)** | Endpoint security, access control, cryptography, secure coding, network defense | SIEM/Wazuh alert logs, IAM RBAC matrices, pentest reports, CI/CD SAST/DAST evidence |

---

## 3. Operational Workflow

### Step 1 — Scope & Context Definition (Clauses 4 & 5)
1. **Context Analysis (4.1 & 4.2):** Identify internal/external issues, statutory requirements (LGPD, Bacen, PCI-DSS), and build the interested parties matrix.
2. **ISMS Scope Document (4.3):** Delineate boundaries: organizational units, physical facilities, cloud infrastructures, and core services.
3. **Leadership Commitment (5.1 & 5.2):** Publish the Information Security Policy approved by C-level/Board; assign RACI matrices for ISMS roles.

### Step 2 — Risk Assessment & Treatment Methodology (Clause 6.1 / ISO 27005)
1. **Risk Scoring Engine:**
   $$\text{Risk Score} = \text{Impact} \times \text{Likelihood}$$
   - **Impact (1–5):** Financial loss, operational downtime, data breach volume (LGPD), reputational damage.
   - **Likelihood (1–5):** Threat actor motivation, vulnerability exploitability, historical frequency.
2. **Treatment Options:**
   - **Mitigate:** Implement Annex A controls to reduce residual risk below tolerance threshold.
   - **Transfer:** Pass liability through cybersecurity insurance or contractual vendor indemnity.
   - **Avoid:** Decommission the vulnerable asset or terminate the high-risk activity.
   - **Accept:** Formal sign-off by Asset Owner and CISO if residual risk is within approved appetite.
3. **Risk Treatment Plan (RTP):** Assign explicit owners, implementation milestones, target residual risk, and due dates.

### Step 3 — Statement of Applicability (SoA) & Gap Analysis (Clause 6.1.3)
Assess all 93 controls in Annex A:2022. For each control:
1. **Inclusion/Exclusion Status:** Document clear business or technical justification.
2. **Implementation Status:** Implemented, In Progress, or Planned.
3. **Evidence Link:** Specific policy ID, technical configuration file, or SIEM log source.

#### Critical 2022 New Controls Checklist (High Audit Scrutiny)
- [ ] **A.5.7 Threat intelligence:** Threat feed ingestion, IoC matching, active threat actor profiling.
- [ ] **A.5.23 Cloud services security:** Cloud security baselines, shared responsibility alignment.
- [ ] **A.5.30 ICT readiness for business continuity:** RTO/RPO validation and disaster recovery failover drill logs.
- [ ] **A.7.4 Physical security monitoring:** Physical intrusion alarms, automated surveillance triggers.
- [ ] **A.8.9 Configuration management:** Infrastructure as Code (IaC) linting, CIS drift monitoring.
- [ ] **A.8.10 Information deletion:** Data purge schedules, cryptoshredding logs (LGPD Art. 16 compliance).
- [ ] **A.8.11 Data masking:** Pseudonymization, tokenization, dynamic masking on lower environments.
- [ ] **A.8.12 Data leakage prevention (DLP):** Endpoint/email DLP policies, egress blocking rules.
- [ ] **A.8.16 Monitoring activities:** Anomaly detection, baseline behavioral monitoring (SIEM/Wazuh).
- [ ] **A.8.23 Web filtering:** Managed DNS filtering, URL category blocking, malicious payload inspection.
- [ ] **A.8.28 Secure coding:** Automated SAST/DAST in CI/CD, SCA vulnerability gates, mandatory code reviews.

### Step 4 — Operationalization & Evidence Gathering (Clauses 7 & 8)
Gather concrete, time-stamped operational artifacts:

| Control Area | Required Operational Evidence |
|---|---|
| **Access Control (A.5.15–A.5.18)** | Quarterly user access review (UAR) sign-offs, MFA enforcement logs, PAM session recordings. |
| **Patch & Vulnerability (A.8.8)** | Monthly vulnerability scan diffs, patch deployment reports, SLA exception approvals. |
| **Change Management (A.8.32)** | PR approval traces, pipeline deployment logs, emergency change post-mortem tickets. |
| **Incident Management (A.5.24–A.5.28)** | Incident post-mortem documents, root-cause analysis (RCA), timeline reconstruction. |
| **Third-Party Risk (A.5.19–A.5.22)** | Vendor risk tiering matrix, annual SOC 2/ISO 27001 certificate repository of critical SaaS. |

### Step 5 — Internal Audit & Management Review (Clause 9)
1. **Internal Audit Program (9.2 / ISO 19011):** Independent auditor assignment, rigorous evidence sampling, non-conformity classification (**Major NC**, **Minor NC**, **OFI**).
2. **Management Review Meeting (9.3):** Formal executive review assessing audit results, risk treatment progress, KPI performance, security incidents, and resource allocation. Signed minutes required.

### Step 6 — Corrective Actions & Continuous Improvement (Clause 10)
- Perform 5 Whys / Fishbone Root Cause Analysis on all Non-Conformities and P1 incidents.
- Track Corrective and Preventive Actions (CAPA).
- Re-audit closed actions after 30/60/90 days to formally verify effectiveness.

---

## 4. Regulatory & Framework Crosswalk

```
┌─────────────────────────────────────────────────────────────┐
│                       ISO/IEC 27001:2022                    │
│                 (Baseline Management System)                │
└───────┬──────────────────────┬──────────────────────┬───────┘
        │                      │                      │
        ▼                      ▼                      ▼
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│  LGPD / GDPR │       │ NIST CSF 2.0 │       │  SOC 2 (TSC) │
│ (ISO 27701)  │       │ (GV/ID/PR/DE/│       │ (CC Series / │
│ Privacy ext. │       │   RS/RC)     │       │ Trust Ops)   │
└──────────────┘       └──────────────┘       └──────────────┘
```

- **ISO 27701 (Privacy) / LGPD:** A.8.10 (Deletion) + A.8.11 (Masking) map directly to Art. 16 (Eliminação) and Art. 46 (Segurança) of LGPD.
- **NIST CSF 2.0:** Maps Annex A operational controls into the Govern, Identify, Protect, Detect, Respond, Recover lifecycle.
- **SOC 2 Type II:** ISO 27001 clauses satisfy the Common Criteria (CC series) governance requirements; technical evidence overlaps by ~75%.

---

## 5. Standardized Output Templates

### 5.1 Statement of Applicability (SoA) Entry Template

```markdown
| Control ID | Control Name | Status | Justification | Implementation Evidence / Reference | Owner |
|---|---|---|---|---|---|
| A.5.23 | Cloud Services Security | Included | Critical cloud infrastructure in AWS | Policy POL-SEC-08; Terraform baseline scripts; AWS Security Hub findings export | DevOps / Cloud Sec |
| A.7.11 | Supporting Utilities | Excluded | Organization is 100% remote; no company-owned data center or server room | N/A (Cloud-only architecture) | CISO |
```

### 5.2 Audit Finding & Non-Conformity Record (CAPA)

```markdown
### Finding Record: [NC-YYYY-MM-XXX]
- **Target Clause / Control:** [e.g., A.8.8 Management of technical vulnerabilities]
- **Classification:** [Major NC | Minor NC | Opportunity for Improvement (OFI)]
- **Condition (What was found):** [e.g., 14 production servers missing critical security patches older than the 30-day policy SLA.]
- **Criteria (What was required):** [e.g., Policy POL-SEC-04 Section 3.2 requires critical patches to be applied within 14 days of release.]
- **Cause (Root cause):** [e.g., Lack of automated patching pipelines for legacy OS nodes and absence of alert escalation.]
- **Corrective Action Plan:** [Immediate remediation + systemic control fix]
- **Action Owner:** [Name / Role]
- **Target Resolution Date:** [Date]
- **Verification of Effectiveness:** [Pass/Fail criteria evaluated after 60 days]
```

### 5.3 Security Exception / Technical Debt Record

```markdown
### Security Exception Request: [EXC-YYYY-XXX]
- **Requested By:** [Name / Team]
- **Target Asset / System:** [Asset ID & Description]
- **Policy / Control Deviated:** [e.g., A.5.15 Access Control - MFA Requirement]
- **Business Justification:** [Why standard control cannot be applied]
- **Compensating Controls:** [e.g., Source IP allowlist, aggressive rate limiting, continuous PAM monitoring]
- **Residual Risk Level:** [Low | Medium | High]
- **Approval Sign-Off:** [Asset Owner + CISO Signature]
- **Expiration Date:** [Hard limit ≤ 180 days]
```

---

## 6. Operational Boundaries

- This skill produces governance structures, gap analyses, policy templates, risk treatment strategies, and internal audit plans.
- It does **not** grant formal accredited ISO certification (formal certificates require an accredited third-party certification body like BSI, DNV, Bureau Veritas, SGS).
- Legal liability interpretations (e.g., fine exposure under LGPD/GDPR sanctions) must be reviewed with corporate legal counsel.
- Refuse to produce falsified compliance artifacts, backdated evidence logs, or deceptive documentation designed to mislead external auditors.

---

## 7. Key References

- **ISO/IEC 27001:2022** — Information security, cybersecurity and privacy protection — Information security management systems — Requirements.
- **ISO/IEC 27002:2022** — Information security controls (Reference code of practice).
- **ISO/IEC 27005:2022** — Guidance on managing information security risks.
- **ISO/IEC 27701:2019** — Privacy Information Management System (PIMS) extension.
- **ISO 19011:2018** — Guidelines for auditing management systems.
- **NIST SP 800-53 Rev. 5** — Security and Privacy Controls for Information Systems.
- **CIS Critical Security Controls v8** — Prescriptive technical baseline mapping.
