# Cost Optimization and Licensing Model

> **Purpose**: TCO calculation and UiPath licensing optimization framework
> **Based on**: UiPath licensing model, enterprise cost optimization best practices
> **Reference**: [UiPath Licensing Documentation](https://docs.uipath.com/)

---

## 1. License Types Reference

### 1.1 Robot Licenses

| License Type | Best For | Cost Model | Limitations |
|-------------|----------|-----------|-------------|
| **Attended** | User-triggered, human-in-the-loop | Per-user, annual | Requires user desktop, business hours only |
| **Unattended** | High-volume, scheduled, 24/7 | Per-robot, annual | Dedicated VM, infrastructure cost |
| **Serverless** (non-prod) | Variable load, testing, burst | Pay-per-execution-minute | Not for production, time-limited |
| **Development/Test** | Development, training, UAT | Named user, annual | Non-production only |
| **Floating** | Shared across environments | Annual, pool-based | Limited concurrent usage |
| **Named User** | Specific developer/analyst | Per-user, annual | Tied to individual |

### 1.2 Platform Licenses

| Component | License Model | Notes |
|-----------|--------------|-------|
| **Orchestrator** | Included with Automation Cloud / Self-hosted | Server license included |
| **AI Center** | Per-ML Skill + compute | GPU cost for model training |
| **Document Understanding** | Per-page or included in platform | [Check current licensing] |
| **Process Mining** | Per-data source + users | [Check current licensing] |
| **Integration Service** | Included in platform | Connector-based |
| **Apps** | Included in platform | [Check current licensing] |
| **Test Suite** | Included in platform | [Check current licensing] |

---

## 2. Current State Cost Analysis

### 2.1 Manual Process Cost

| Cost Component | Calculation | Annual Cost |
|---------------|------------|-------------|
| **Labor** | [FTE Count] × [Fully Loaded Cost] | [$XXX,XXX] |
| **Error Cost** | [Error Rate] × [Volume] × [Cost per Error] | [$XX,XXX] |
| **Rework Labor** | [Rework Hours] × [Hourly Rate] | [$XX,XXX] |
| **Overtime** | [Overtime Hours] × [Overtime Rate] | [$X,XXX] |
| **Total Manual Cost** | | **[$XXX,XXX]** |

---

## 3. Automation Cost Model

### 3.1 Year 1 — Implementation

| Cost Component | Calculation | Cost |
|---------------|------------|------|
| **Licenses (Year 1)** | See Section 4 | [$XX,XXX] |
| **Development** | [Developer Hours] × [Hourly Rate] | [$XX,XXX] |
| **Infrastructure** | [VMs] × [Monthly Cost] × 12 | [$X,XXX] |
| **Training** | [Training Hours] × [Hourly Rate] | [$X,XXX] |
| **Project Management** | [PM Hours] × [Hourly Rate] | [$X,XXX] |
| **Contingency (15%)** | Sum × 15% | [$X,XXX] |
| **Total Year 1** | | **[$XXX,XXX]** |

### 3.2 Year 2+ — Operations

| Cost Component | Calculation | Annual Cost |
|---------------|------------|-------------|
| **License Renewal** | Annual license cost | [$XX,XXX] |
| **Infrastructure** | [VMs] × [Monthly Cost] × 12 | [$X,XXX] |
| **Maintenance** | [15-20% of Dev Cost] | [$X,XXX] |
| **Operations** | [Support Hours] × [Hourly Rate] | [$X,XXX] |
| **Total Annual Ops** | | **[$XX,XXX]** |

---

## 4. Licensing Optimization

### 4.1 Robot Count by Type

| Robot Type | Year 1 | Year 3 | Year 5 | Rationale |
|------------|--------|--------|--------|-----------|
| **Unattended** | [X] | [X] | [X] | [Steady-state processing] |
| **Attended** | [X] | [X] | [X] | [Exception handling, approvals] |
| **Serverless** (non-prod) | [X] | [X] | [X] | [Testing, burst capacity] |
| **Development/Test** | [X] | [X] | [X] | [Development team size] |

### 4.2 Optimization Strategies

| Strategy | Description | Savings | When to Apply |
|----------|------------|---------|--------------|
| **Floating Licenses** | Share licenses across shifts/environments | [20-30%] | [Robots not used 24/7] |
| **Serverless for Burst** | Use Serverless robots for peak loads instead of additional Unattended | [40-60% of peak capacity cost] | [Variable volume, peaks <40% of total] |
| **Consolidate Processes** | Multiple processes on shared robot pool | [15-25%] | [Multiple low-volume processes] |
| **Right-size VMs** | Match VM resources to actual robot needs | [10-20% infra cost] | [After baseline monitoring] |
| **Annual Commitment** | Multi-year license commitment discounts | [10-15%] | [Confirmed multi-year roadmap] |

### 4.3 Optimized vs. Non-Optimized Cost

| Approach | Year 1 | Year 3 | Year 5 | Total 5-Year |
|----------|--------|--------|--------|-------------|
| **Non-Optimized** | [$XX,XXX] | [$XX,XXX] | [$XX,XXX] | [$XXX,XXX] |
| **Optimized** | [$XX,XXX] | [$XX,XXX] | [$XX,XXX] | **[$XXX,XXX]** |
| **Savings** | [X%] | [X%] | [X%] | **[$XXX,XXX]** |

---

## 5. TCO Comparison

### 5.1 5-Year Total Cost of Ownership

| Cost Category | Manual (5-Year) | Automation (5-Year) | Delta |
|--------------|-----------------|-------------------|-------|
| **Labor** | [$X,XXX,XXX] | [$XXX,XXX] | [Savings] |
| **Error/Rework** | [$XXX,XXX] | [$XX,XXX] | [Savings] |
| **Licenses** | [$0] | [$XXX,XXX] | [Cost] |
| **Development** | [$0] | [$XX,XXX] | [Cost] |
| **Infrastructure** | [$0] | [$XX,XXX] | [Cost] |
| **Maintenance** | [$0] | [$XX,XXX] | [Cost] |
| **TOTAL** | **[$X,XXX,XXX]** | **[$XXX,XXX]** | **[Net Savings: $XXX,XXX]** |

### 5.2 Financial Metrics

| Metric | Value |
|--------|-------|
| **5-Year Net Savings** | [$XXX,XXX] |
| **Implementation Cost** | [$XXX,XXX] |
| **Payback Period** | [X.X months] |
| **5-Year NPV** | [$XXX,XXX] (at [X%] discount rate) |
| **5-Year ROI** | [XXX%] |
| **Benefit-Cost Ratio** | [X.X : 1] |

---

## 6. Cost per Transaction Analysis

| Model | Cost per Transaction | Notes |
|-------|---------------------|-------|
| **Manual** | [$X.XX] | [Labor + error + rework] |
| **Automated** | [$0.XX] | [License + infra + maintenance / volume] |
| **Savings per Transaction** | [$X.XX] | [XX% reduction] |

---

## 7. Budget Planning Template

### 7.1 Year 1 Budget Breakdown

| Quarter | Category | Amount | Notes |
|---------|----------|--------|-------|
| **Q1** | Licenses | [$XX,XXX] | [Annual prepay] |
| **Q1** | Development | [$XX,XXX] | [Phase 1 build] |
| **Q1** | Infrastructure | [$X,XXX] | [VM provisioning] |
| **Q2** | Development | [$XX,XXX] | [Phase 2 build] |
| **Q2** | Training | [$X,XXX] | [Team training] |
| **Q3** | Testing | [$X,XXX] | [UAT, performance testing] |
| **Q4** | Deployment | [$X,XXX] | [Production deployment] |

### 7.2 Ongoing Budget (Annual)

| Category | Year 2 | Year 3 | Year 4 | Year 5 |
|----------|--------|--------|--------|--------|
| **Licenses** | [$XX,XXX] | [$XX,XXX] | [$XX,XXX] | [$XX,XXX] |
| **Infrastructure** | [$X,XXX] | [$X,XXX] | [$X,XXX] | [$X,XXX] |
| **Maintenance** | [$X,XXX] | [$X,XXX] | [$X,XXX] | [$X,XXX] |
| **Operations** | [$X,XXX] | [$X,XXX] | [$X,XXX] | [$X,XXX] |
| **Total** | **[$XX,XXX]** | **[$XX,XXX]** | **[$XX,XXX]** | **[$XX,XXX]** |

---

## 8. ROI Sensitivity Analysis

| Scenario | Volume | Efficiency | Annual Savings | Payback | 5-Year NPV |
|----------|--------|-----------|---------------|---------|-----------|
| **Base Case** | [100%] | [XX%] | [$XXX,XXX] | [X mo] | [$XXX,XXX] |
| **Optimistic** | [+20%] | [XX%+5%] | [$XXX,XXX] | [X mo] | [$XXX,XXX] |
| **Pessimistic** | [-20%] | [XX%-10%] | [$XXX,XXX] | [X mo] | [$XXX,XXX] |
| **License Cost +20%** | [100%] | [XX%] | [$XXX,XXX] | [X mo] | [$XXX,XXX] |
| **Dev Cost +50%** | [100%] | [XX%] | [$XXX,XXX] | [X mo] | [$XXX,XXX] |

---

## 9. CoE Cost Model (Multi-Process)

> For Center of Excellence managing multiple automations.

| Cost Category | Per Automation | CoE Shared | Total |
|--------------|---------------|-----------|-------|
| **Licenses** | [$X,XXX × N] | [$XX,XXX] | [$XX,XXX] |
| **Development** | [$XX,XXX × N] | [$XX,XXX] | [$XX,XXX] |
| **Infrastructure** | [$X,XXX × N] | [$X,XXX] | [$X,XXX] |
| **CoE Team** | [$0] | [$XXX,XXX] | [$XXX,XXX] |
| **Total** | | | **[$XXX,XXX]** |

**Number of Automations (N):** [X]
**Average Cost per Automation:** [$XX,XXX]
**CoE Overhead per Automation:** [$X,XXX]

---

## 10. Recommendations

### 10.1 Immediate Cost Optimization Actions

| # | Action | Savings | Effort | Priority |
|---|--------|---------|--------|----------|
| 1 | [Use Serverless robots for burst capacity] | [X%] | [Low] | [High] |
| 2 | [Negotiate multi-year license commitment] | [X%] | [Medium] | [High] |
| 3 | [Consolidate low-volume processes on shared robots] | [X%] | [Medium] | [Medium] |
| 4 | [Right-size VM resources after baseline] | [X%] | [Low] | [Medium] |

### 10.2 Licensing Strategy

| Decision | Recommendation | Rationale |
|----------|---------------|-----------|
| **Robot Mix** | [X Unattended + X Attended + X Serverless] | [Based on volume pattern] |
| **Commitment** | [3-year annual prepay] | [X% discount] |
| **Floating Pool** | [X floating licenses for shared use] | [Maximize utilization] |

---

> **Document Version**: 1.0
> **Last Updated**: [YYYY-MM-DD]
> **Maintained By**: UiPath Solution Architect Skill
