# Healthcare: Claims Adjudication Architecture

> **Industry**: Healthcare — Insurance  
> **Complexity**: HIPAA-compliant, multi-system integration  
> **Compliance**: HIPAA, SOC2, GDPR (EU members)  
> **Volume**: 100,000 claims/month, 24/7 processing

---

## 1. Business Context

### 1.1 Problem Statement

The health insurance provider processes 100,000 claims monthly from 5,000+ healthcare providers. Claims arrive via multiple channels (EDI 837, fax, portal, email), require validation against complex policy rules, and must be adjudicated within 30 days per regulatory requirements. Current manual process uses 60 FTEs with a 6.2% error rate and average 8-day processing time.

### 1.2 Business Objectives

| Objective | Current | Target | Regulatory Driver |
|-----------|---------|--------|-------------------|
| Processing time | 8 days average | 2 days average | 30-day regulatory requirement |
| Error rate | 6.2% | <1.0% | Claim accuracy mandate |
| FTE allocation | 60 FTEs | 8 FTEs (complex claims) | Cost efficiency |
| Straight-through processing | 35% | 85% | Operational efficiency |
| Audit compliance | Manual audits | Automated audit trail | HIPAA, SOC2 |

---

## 2. Architecture Overview

### 2.1 Architecture Diagram

```mermaid
graph TB
    subgraph Ingestion Layer
        A1[EDI 837 Feed] --> B[Integration Service]
        A2[Fax — Digital] --> B
        A3[Provider Portal] --> B
        A4[Email Claims] --> B
    end
    
    subgraph Classification & Extraction
        B --> C[Document Classification — AI Center]
        C --> D[Data Extraction — DU + Rules Engine]
        D --> E{Claim Type}
    end
    
    subgraph Processing Layer
        E -->|Standard| F[Queue — Standard Claims]
        E -->|Complex| G[Queue — Complex Claims]
        E -->|Incomplete| H[Queue — Incomplete — Notify Provider]
        
        F --> I[Robot Pool A — 50 Unattended]
        G --> J[Robot Pool B — 10 Unattended + Attended]
        
        I --> K[Adjudication Engine]
        J --> L[Complex Adjudication — Human + RPA]
    end
    
    subgraph Adjudication
        K --> M[Policy Validation — Core System]
        K --> N[Eligibility Check — Member DB]
        K --> O[Fee Schedule Lookup]
        K --> P[Coordination of Benefits]
        K --> Q[Payment Calculation]
    end
    
    subgraph Output Layer
        Q --> R[EDI 835 — Payment Advice]
        Q --> S[Denial Letter — if rejected]
        Q --> T[Payment System — ACH]
        Q --> U[Audit Trail — Immutable Log]
    end
    
    subgraph Compliance
        U --> V[HIPAA Audit Log]
        U --> W[SOC2 Evidence Store]
        R --> X[Process Mining — Conformance]
    end
```

### 2.2 Component Selection

| Component | Purpose | Justification |
|-----------|---------|---------------|
| **Integration Service** | Multi-channel ingestion (EDI, fax, email, portal) | Event-driven, native connectors |
| **AI Center — Classifier** | Classify claim type (inpatient, outpatient, pharmacy, dental) | 5,000+ provider formats vary |
| **Document Understanding** | Extract claim data (CPT codes, diagnosis, charges) | Handles varied claim formats |
| **Rules Engine** | Policy rules, fee schedules, eligibility | Externalized rules, business-owned |
| **Orchestrator Queues (3)** | Standard, Complex, Incomplete claim routing | Priority-based processing |
| **Unattended Robots (60)** | Standard (50) + Complex (10) processing | 24/7, high volume |
| **Attended Robots (8)** | Complex claim adjudication with analyst | Human + RPA collaboration |
| **Core Insurance System** | Policy validation, member eligibility | Source of truth |
| **Action Center** | Complex claim review, supervisor approval | Human-in-the-loop |
| **Process Mining** | Conformance to 30-day SLA | Regulatory evidence |

---

## 3. HIPAA Compliance Design

### 3.1 PHI Protection

| PHI Element | Protection Mechanism | Verification |
|------------|---------------------|-------------|
| **Member ID** | Masked in logs (show first/last 4 only) | Log audit sample weekly |
| **Diagnosis Codes** | Encrypted in queue items | Encryption at rest verified |
| **Provider NPI** | Logged in full (required for audit) | Access restricted to audit team |
| **Claim Amounts** | Logged in full (required for payment audit) | SIEM integration |
| **PHI in Documents** | Secure storage, access-controlled, auto-deletion after retention | SharePoint compliance |

### 3.2 HIPAA Technical Safeguards

| Requirement | Implementation |
|------------|---------------|
| **Access Control** | RBAC, unique user IDs, automatic logoff |
| **Audit Controls** | Complete transaction logging, immutable storage |
| **Integrity Controls** | Checksum on claim data, no unauthorized modification |
| **Transmission Security** | TLS 1.2+ for all data in transit |
| **Business Associate Agreement** | BAA with UiPath executed |

---

## 4. Technical Design

### 4.1 Claim Routing Logic

```
Claim Received
      │
      ▼
Complete? ───No──→ Incomplete Queue → Notify Provider → Wait for resubmission
      │
     Yes
      │
      ▼
Standard Rules Met? ───No──→ Complex Queue → Attended Robot + Analyst
      │                          │
     Yes                         ▼
      │                    Action Center — Supervisor Approval
      ▼                          │
Standard Queue                   ▼
      │                     Final Decision
      ▼
Adjudication Engine
      │
      ▼
Payment / Denial
```

### 4.2 Adjudication Workflow (REFramework)

| State | Activity | Systems |
|-------|----------|---------|
| **Init** | Load rules engine, connect to core system | Core Insurance, Rules Engine |
| **GetTransaction** | Dequeue from Standard/Complex queue | Orchestrator Queue |
| **Process** | 1. Validate claim completeness | Rules Engine |
| | 2. Check member eligibility | Member Database |
| | 3. Verify policy coverage | Core Insurance System |
| | 4. Apply fee schedule | Fee Schedule Database |
| | 5. Check coordination of benefits | Claims History DB |
| | 6. Calculate payment | Rules Engine |
| | 7. Generate EOB/835 | EDI Generator |
| **SetStatus** | Mark Success / Business Rule Exception / System Exception | Orchestrator Queue |

### 4.3 SLA Monitoring

| Metric | Target | Monitoring | Escalation |
|--------|--------|-----------|-----------|
| **30-Day Adjudication** | 100% within 30 days | Process Mining dashboard | Alert at 25 days pending |
| **Standard Claim STP** | ≥85% straight-through | Insights dashboard | Review if <80% for week |
| **Complex Claim Resolution** | ≤10 days | Queue analytics | Escalate to supervisor at 7 days |
| **System Availability** | ≥99.9% | Orchestrator monitoring | Alert if <99.5% daily |

---

## 5. Scalability Analysis

| Scenario | Volume | Robots (Standard) | Robots (Complex) | Notes |
|----------|--------|-------------------|-----------------|-------|
| **Current** | 100,000/month | 50 | 10 | Baseline |
| **Open Enrollment (+40%)** | 140,000/month | 70 | 14 | Temporary Serverless burst |
| **Year 3 (+25%)** | 125,000/month | 63 | 13 | Add robots |
| **Year 5 (+50%)** | 150,000/month | 75 | 15 | Scale infrastructure |

---

## 6. Financial Analysis

### 6.1 TCO Summary

| Category | Year 1 | Year 2-5 (Annual) | Notes |
|----------|--------|-------------------|-------|
| **Licenses** | [$360,000] | [$360,000] | 60 Unattended + 8 Attended + platform |
| **Infrastructure** | [$72,000] | [$72,000] | 70 VMs + networking |
| **Development** | [$240,000] | [$48,000] | Complex rules engine, DU training |
| **Maintenance** | [$0] | [$36,000] | 15% of dev cost |
| **Annual Total** | **[$672,000]** | **[$516,000]** | |

### 6.2 ROI

| Metric | Value |
|--------|-------|
| **Current Annual Cost** | [$3,024,000] (60 FTEs × $50,400 + error cost $240K) |
| **Automated Annual Cost** | [$516,000] (Year 2+) |
| **Annual Savings** | [$2,508,000] |
| **Payback Period** | [3.2 months] |
| **5-Year NPV** | [$7,124,000] |
| **5-Year ROI** | [1,058%] |

---

## 7. Key ADRs

| ADR ID | Decision | Rationale |
|--------|----------|-----------|
| ADR-001 | Separate queues for Standard/Complex claims | Different processing paths, SLAs |
| ADR-002 | Rules Engine externalized from RPA | Business-owned rules, IT-independent updates |
| ADR-003 | Action Center for complex claim approval | Existing supervisor workflow, audit trail |
| ADR-004 | Process Mining for 30-day SLA monitoring | Regulatory compliance evidence |
| ADR-005 | PHI masking in logs, encryption at rest | HIPAA technical safeguard requirement |

---

## 8. Risk Register

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| HIPAA breach via log exposure | Low | Critical | PII masking, quarterly log audit, access controls |
| Rules Engine update breaks automation | Medium | High | Versioned rules, pre-deployment testing, rollback |
| Provider format change breaks DU model | Medium | Medium | Model retraining pipeline, exception routing |
| 30-day SLA breach during volume spike | Low | Critical | Serverless burst, queue priority, escalation at 25 days |
| Core system unavailable | Low | High | Retry logic, queue postponement, alert to IT |

---

> **Architecture Version**: 1.0
> **Last Updated**: 2026-04-14
> **Architect**: ULTRA-ARCHITECT-Ω
