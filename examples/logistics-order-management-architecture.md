# Logistics: Order Management Architecture

> **Industry**: Supply Chain — Logistics  
> **Complexity**: Real-time, geo-distributed, multi-carrier  
> **Compliance**: SOC2, GDPR (EU operations)  
> **Volume**: 200,000 orders/month across 5 regions (NA, EU, APAC, LATAM, MEA)

---

## 1. Business Context

### 1.1 Problem Statement

The logistics company manages 200,000 orders monthly across 5 global regions. Orders flow through 8 systems (ERP, TMS, WMS, Carrier portals, Customs, Billing, CRM, Analytics). The current process involves 45 FTEs manually reconciling data across systems, with a 5.5% error rate causing shipment delays, billing discrepancies, and customer complaints. Average order processing time is 15 minutes with a 4-hour SLA for order-to-shipment confirmation.

### 1.2 Business Objectives

| Objective | Current | Target | Business Driver |
|-----------|---------|--------|-----------------|
| Order processing time | 15 min/order | 3 min/order | Customer SLA (4-hour end-to-end) |
| Error rate | 5.5% | <1.0% | Cost of errors ($150/order average) |
| FTE allocation | 45 FTEs | 6 FTEs (exception handling) | Operational cost reduction |
| Cross-system reconciliation | Manual (4 hours delay) | Real-time | Customer visibility requirement |
| Multi-region scalability | Limited by local teams | Unlimited (robot pool) | Geographic expansion plan |

---

## 2. Architecture Overview

### 2.1 Geo-Distributed Architecture

```mermaid
graph TB
    subgraph NA Region
        A1[NA Orders — ERP/TMS] --> B1[NA Orchestrator]
        B1 --> C1[NA Robot Pool — 15 Unattended]
        C1 --> D1[NA Systems — ERP, TMS, WMS, Carrier]
    end
    
    subgraph EU Region
        A2[EU Orders — ERP/TMS] --> B2[EU Orchestrator]
        B2 --> C2[EU Robot Pool — 12 Unattended]
        C2 --> D2[EU Systems — ERP, Customs, Carrier]
    end
    
    subgraph APAC Region
        A3[APAC Orders — ERP/TMS] --> B3[APAC Orchestrator]
        B3 --> C3[APAC Robot Pool — 10 Unattended]
        C3 --> D3[APAC Systems — ERP, WMS, Carrier]
    end
    
    subgraph LATAM + MEA (Shared)
        A4[LATAM/MEA Orders] --> B4[Shared Orchestrator]
        B4 --> C4[Shared Robot Pool — 8 Unattended]
        C4 --> D4[LATAM/MEA Systems]
    end
    
    subgraph Global Layer
        B1 --> G[Global Insights Dashboard]
        B2 --> G
        B3 --> G
        B4 --> G
        G --> H[Executive Analytics]
        G --> I[Process Mining — Global Conformance]
    end
```

### 2.2 Component Selection

| Component | Purpose | Justification |
|-----------|---------|---------------|
| **Regional Orchestrators** | Regional robot management | Data residency (GDPR), latency, regional isolation |
| **Integration Service** | ERP/TMS/WMS API integration | API-first more reliable than UI for these systems |
| **Orchestrator Queues** | Order transaction management | Decouples order intake from processing, regional queues |
| **REFramework** | Order processing framework | Proven pattern, error handling, retry |
| **Unattended Robots (45)** | Regional processing (15+12+10+8) | 24/7 operation, regional scaling |
| **Attended Robots (6)** | Exception handling (1-2 per region) | Regional teams handle exceptions |
| **Data Service** | Order reference data, carrier rates | Centralized data model, API access |
| **Insights** | Global KPI dashboard | Real-time visibility across regions |
| **Process Mining** | Cross-region conformance analysis | Identify regional deviations, optimize globally |

---

## 3. Technical Design

### 3.1 Order Processing Pipeline

```mermaid
stateDiagram-v2
    [*] --> OrderReceived
    OrderReceived --> ValidateOrder
    ValidateOrder --> EnrichOrder: Valid
    ValidateOrder --> RejectOrder: Invalid → Notify Customer
    
    EnrichOrder --> CheckInventory
    CheckInventory --> ReserveStock: Available
    CheckInventory --> BackOrder: Unavailable → Notify Sales
    
    ReserveStock --> CreateShipment
    CreateShipment --> AssignCarrier
    AssignCarrier --> GenerateLabel
    GenerateLabel --> UpdateERP
    UpdateERP --> UpdateTMS
    UpdateTMS --> UpdateWMS
    UpdateWMS --> SendConfirmation
    SendConfirmation --> [*]
    
    BackOrder --> [*]
    RejectOrder --> [*]
```

### 3.2 Integration Methods by System

| System | Integration Method | Rationale |
|--------|-------------------|-----------|
| **ERP (SAP)** | API (OData) + UI fallback | API preferred for reliability, UI for screens without API |
| **TMS** | API (REST) | Real-time shipment creation, tracking |
| **WMS** | API (SOAP) | Inventory check, stock reservation |
| **Carrier Portals** | UI Automation (REFramework) | Many carriers lack APIs |
| **Customs** | EDI + UI fallback | Regulatory format required |
| **Billing** | API (REST) | Invoice generation, rate calculation |
| **CRM** | API (REST) | Customer notification, status update |

### 3.3 Exception Handling

| Exception Type | Frequency | Handling | SLA Impact |
|----------------|-----------|----------|-----------|
| **Invalid order data** | 2% | Reject, notify customer, log | No SLA impact (not accepted) |
| **Inventory unavailable** | 5% | Backorder, notify sales team | SLA paused until stock available |
| **Carrier unavailable** | 1% | Alternative carrier, notify customer | SLA +2 hours |
| **System unavailable (ERP/TMS)** | 0.5% | Retry with backoff, queue postponement | SLA paused |
| **Customs rejection** | 1% | Flag for customs team review | SLA +24 hours |
| **Billing discrepancy** | 2% | Flag for finance review | No SLA impact (post-shipment) |

---

## 4. Real-Time Reconciliation Design

### 4.1 Event-Driven Reconciliation

```
Order Event → Integration Service → Regional Queue → Robot Processing
      │                                                      │
      ▼                                                      ▼
Event Log (all systems) ← ← ← ← ← ← ← ← ← ← ← ← ← ← ← Processing Confirmation
      │
      ▼
Reconciliation Engine (continuous)
      │
      ├─ All systems in sync → Mark order complete
      │
      └─ System mismatch → Create reconciliation queue item → Assign to robot
```

### 4.2 Reconciliation Rules

| Rule | Check | Frequency | Action on Mismatch |
|------|-------|-----------|-------------------|
| Order exists in ERP | Order ID present | Per order | Create reconciliation item |
| Shipment matches order | Quantity, destination match | Per order | Flag for review |
| Billing matches shipment | Amount, carrier match | Daily batch | Finance review queue |
| Inventory updated | Stock levels reconciled | Per order | Auto-adjust + alert |
| Customs filed | Declaration present for intl. | Per international order | Customs team notification |

---

## 5. Scalability Analysis

### 5.1 Regional Capacity

| Region | Current Volume | Current Robots | Utilization | Headroom | Year 3 Projection |
|--------|---------------|---------------|-------------|----------|-------------------|
| **NA** | 80,000/month | 15 | 70% | 30% | 120,000 → 22 robots |
| **EU** | 60,000/month | 12 | 65% | 35% | 90,000 → 18 robots |
| **APAC** | 40,000/month | 10 | 55% | 45% | 70,000 → 17 robots |
| **LATAM+MEA** | 20,000/month | 8 | 35% | 65% | 35,000 → 14 robots |

### 5.2 Growth Strategy

| Growth Phase | Action | Investment |
|-------------|--------|-----------|
| **Year 1 (current)** | Optimized regional allocation | Baseline |
| **Year 2 (+25%)** | Add robots per regional projection | +$60,000 licenses |
| **Year 3 (+50%)** | New MEA-dedicated region, split from LATAM | +$36,000 licenses + infra |
| **Year 5 (+100%)** | Double robot count, consider Serverless burst | +$120,000 licenses |

---

## 6. Financial Analysis

### 6.1 TCO Summary

| Category | Year 1 | Year 2-5 (Annual) | Notes |
|----------|--------|-------------------|-------|
| **Licenses** | [$270,000] | [$270,000] | 45 Unattended + 6 Attended + platform |
| **Infrastructure** | [$54,000] | [$54,000] | 55 VMs across 5 regions |
| **Development** | [$200,000] | [$40,000] | Multi-region, 8-system integration |
| **Maintenance** | [$0] | [$30,000] | 15% of dev cost |
| **Annual Total** | **[$524,000]** | **[$394,000]** | |

### 6.2 ROI

| Metric | Value |
|--------|-------|
| **Current Annual Cost** | [$2,397,000] (45 FTEs × $50,400 + error cost $123K) |
| **Automated Annual Cost** | [$394,000] (Year 2+) |
| **Annual Savings** | [$2,003,000] |
| **Payback Period** | [3.1 months] |
| **5-Year NPV** | [$5,687,000] |
| **5-Year ROI** | [982%] |

---

## 7. Key ADRs

| ADR ID | Decision | Rationale |
|--------|----------|-----------|
| ADR-001 | Regional Orchestrators (not global) | GDPR data residency, latency, regional autonomy |
| ADR-002 | API-first integration for ERP/TMS/WMS | More reliable than UI, better performance |
| ADR-003 | UI automation for carrier portals | Many carriers lack APIs; unavoidable |
| ADR-004 | Continuous reconciliation engine | Real-time visibility requirement |
| ADR-005 | Process Mining for cross-region conformance | Identify regional deviations, global optimization |
| ADR-006 | Data Service for carrier rates | Centralized, API-accessible, shared across regions |

---

## 8. Risk Register

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| Regional Orchestrator outage | Low | High | Regional HA, failover to adjacent region |
| Carrier portal UI change breaks automation | Medium | Medium | Versioned selectors, monthly validation |
| Customs regulation change | Medium | High | Rules engine update procedure, regulatory monitoring |
| Data residency violation (GDPR) | Low | Critical | Regional data isolation, annual compliance audit |
| Volume spike during peak season (holiday) | High | Medium | Serverless burst activation, temporary robot scaling |
| Cross-region data sync failure | Low | High | Async reconciliation, eventual consistency model |

---

> **Architecture Version**: 1.0
> **Last Updated**: 2026-04-14
> **Architect**: ULTRA-ARCHITECT-Ω
