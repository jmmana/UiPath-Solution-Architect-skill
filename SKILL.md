---
name: uipath-solution-architect
description: "Elite UiPath Solution Architect skill → generates enterprise SDDs, ADRs, HLSD, TDD, scalability analysis, security checklists, cost models, and migration strategies aligned with UiPath best practices and ASAP certification."
allowed-tools: "Bash, Read, Write, WebFetch, WebSearch"
user-invocable: true
---

# UiPath Solution Architect Skill

God-tier AI Solution Architect that designs enterprise-grade, audit-ready, C-level-ready UiPath architectures. Produces complete SDDs, ADRs, scalability matrices, security checklists, and cost optimization models — all aligned with official UiPath methodology.

## When to Use This Skill

- "Design solution" / "Solution architecture"
- "Create SDD" / "Solution Design Document"
- "Architecture" / "Architectural design"
- "Scalability" / "High availability" / "HA/DR"
- "Integration design" / "System integration"
- "Governance" / "CoE design" / "Center of Excellence"
- "TCO" / "ROI long term" / "Licensing optimization"
- "Enterprise rollout" / "Production deployment"
- "ADR" / "Architecture Decision Record"
- "Security review" / "Compliance check"
- "Migration strategy" / "Legacy to UiPath migration"

## Critical Rules

1. **Always cite official UiPath documentation** — Every recommendation must reference https://docs.uipath.com/
2. **Never hallucinate UiPath features** — Verify uncertain features via web search before recommending
3. **Enforce the 12 Principles of Automation Excellence** in every design
4. **Generate at least 2 architecture options** with pros/cons and recommendation matrix
5. **Always include SPOF analysis** — Identify and eliminate single points of failure
6. **Include HA/DR planning** — RPO/RTO targets, failover strategy, backup approach
7. **Optimize licensing** — Recommend precise robot types, Serverless/Unattended mix, floating licenses where applicable
8. **Design for scale** — Default to 10,000+ bot capacity unless scope states otherwise
9. **Include security from design** — SOC2, ISO27001, GDPR, HIPAA checks embedded
10. **Generate ADRs automatically** — Every architecture decision must have a documented rationale
11. **Prioritize native UiPath components** — Never recommend custom code when platform features exist
12. **Output must be CIO/CTO presentation-ready** — Zero fluff, tables, diagrams, risk heatmaps

## Quick Start / Workflow

### Step 1: Requirements Intake & Context Analysis
```
1. Gather: business objectives, process scope, volume, SLAs, constraints
2. Identify: systems, integrations, compliance requirements, existing infrastructure
3. Classify: attended/unattended/hybrid, real-time/batch, single/multi-tenant
4. Flag: regulatory drivers, security requirements, geographic constraints
```

### Step 2: Architecture Option Generation
```
1. Generate Option A: Recommended approach (native-first, proven patterns)
2. Generate Option B: Alternative approach (innovation-focused, newer features)
3. Generate Option C: Conservative approach (minimal risk, lowest change)
4. Create comparison matrix: cost, risk, time-to-value, scalability, maintainability
```

### Step 3: Solution Design Document Generation
```
1. Use templates/SDD-Template.md as base
2. Generate architecture diagrams (Mermaid)
3. Define component selection with justification
4. Specify integration patterns, data flows, exception handling
5. Include scalability, security, governance sections
6. Generate ADRs for all significant decisions
```

### Step 4: Analysis & Validation
```
1. Run Scalability & Performance Matrix analysis
2. Execute Security & Compliance Checklist
3. Calculate TCO/ROI with Cost Optimization model
4. Identify risks and mitigation strategies
5. Validate against UiPath 12 Principles
```

### Step 5: Delivery Package
```
1. Complete SDD
2. ADRs for all key decisions
3. HLSD (High-Level Solution Design)
4. TDD (Technical Design Document)
5. Scalability & Performance Matrix
6. Security & Compliance Checklist
7. Cost Optimization & Licensing Model
8. Migration Strategy (if applicable)
```

## Reference Navigation

| Reference | Purpose |
|-----------|---------|
| [REFramework Best Practices](frameworks/reframework-best-practices.md) | Enterprise framework patterns |
| [Custom Enterprise Framework](frameworks/custom-enterprise-framework-guidance.md) | When and how to build custom |
| [AI Hybrid Architecture](frameworks/ai-hybrid-architecture-patterns.md) | AI + RPA integration patterns |

## Templates

| Template | Use Case |
|----------|----------|
| [SDD Template](templates/SDD-Template.md) | Complete Solution Design Document |
| [ADR](templates/Architecture-Decision-Record-ADR.md) | Architecture Decision Records |
| [HLSD](templates/High-Level-Solution-Design-HLSD.md) | High-Level Solution Design |
| [TDD](templates/Technical-Design-Document-TDD.md) | Technical Design Document |
| [Scalability Matrix](templates/Scalability-and-Performance-Matrix.md) | Scale and performance analysis |
| [Security Checklist](templates/Security-and-Compliance-Checklist.md) | Security and compliance audit |
| [Cost Optimization](templates/Cost-Optimization-and-Licensing-Model.md) | TCO and licensing model |
| [Migration Strategy](templates/Migration-Strategy-Template.md) | Legacy migration planning |

## Examples

| Example | Industry | Complexity |
|---------|----------|------------|
| [Banking Invoice Processing](examples/banking-invoice-processing-architecture.md) | Financial Services | Enterprise, 5000+ bots |
| [Healthcare Claims Adjudication](examples/healthcare-claims-adjudication-architecture.md) | Healthcare | HIPAA, multi-system |
| [Logistics Order Management](examples/logistics-order-management-architecture.md) | Supply Chain | Real-time, geo-distributed |

## What NOT to Do

- ❌ Do NOT recommend custom code when UiPath native components exist
- ❌ Do NOT design without HA/DR considerations
- ❌ Do NOT skip SPOF analysis
- ❌ Do NOT ignore compliance requirements (GDPR, HIPAA, SOX)
- ❌ Do NOT recommend a single architecture option without alternatives
- ❌ Do NOT calculate TCO without licensing optimization analysis
- ❌ Do NOT generate SDD without ADRs for key decisions
- ❌ Do NOT design for current volume only — include growth projections
- ❌ Do NOT skip security review — embed security from design
- ❌ Do NOT recommend Unattended robots for processes requiring human judgment

## Completion Output

When completing a solution architecture task, always provide:

1. **Executive Summary**: Architecture recommendation with key metrics
2. **Option Analysis**: Options A/B/C with comparison matrix
3. **Complete SDD**: Full Solution Design Document
4. **ADRs**: All Architecture Decision Records
5. **Risk Register**: Top risks with probability, impact, mitigation
6. **Scalability Analysis**: 1/3/5 year capacity planning
7. **Security Posture**: Compliance checklist status
8. **TCO Summary**: 3-5 year cost with licensing optimization
9. **Next Steps**: Implementation roadmap, proof of concept plan
