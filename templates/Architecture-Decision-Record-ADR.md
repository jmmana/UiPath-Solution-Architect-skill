# Architecture Decision Record (ADR) Template

> **Purpose**: Document significant architecture decisions with rationale, alternatives, and consequences
> **Based on**: Michael Nygard's ADR format, enhanced for UiPath solution architecture
> **Reference**: [UiPath Solution Architecture Best Practices](https://docs.uipath.com/)

---

## ADR-[XXX]: [Decision Title]

| Field | Value |
|-------|-------|
| **Status** | [Proposed | Accepted | Deprecated | Superseded] |
| **Date** | [YYYY-MM-DD] |
| **Solution** | [Solution Name] |
| **Architect** | [Decision Author] |
| **Reviewers** | [Reviewer Names] |
| **Superseded By** | [ADR-XXX — if applicable] |

---

## Context

> What is the issue that prompted this decision? Describe the business and technical context.

**Business Context:**
> [Why does this decision matter to the business?]

**Technical Context:**
> [What technical factors influence this decision?]

**Constraints:**
> [Budget, timeline, skills, regulatory, or other constraints]

**Stakeholders:**
> [Who is affected by this decision?]

---

## Decision

> What is the decision? State clearly what has been decided.

**Decision Statement:**
> We will [decision] because [rationale].

**Detailed Description:**
> [Elaborate on the decision with technical details, configuration specifics, and implementation approach]

**Justification:**
> [Why this option over alternatives? Cite data, experience, or official UiPath documentation]

---

## Consequences

### Positive Consequences

| Consequence | Impact | Timeframe |
|-------------|--------|-----------|
| [What becomes easier/better] | [Impact description] | [Immediate / Short-term / Long-term] |
| [Example: Enables horizontal scaling] | [Add robots without code changes] | [Immediate] |

### Negative Consequences

| Consequence | Impact | Mitigation |
|-------------|--------|-----------|
| [What becomes harder/costlier] | [Impact description] | [How to address] |
| [Example: Requires additional VM infrastructure] | [$X,XXX additional cost] | [Use Serverless for burst capacity] |

### Risks Introduced

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| [Risk introduced by this decision] | [H/M/L] | [H/M/L] | [Mitigation strategy] |

---

## Alternatives Considered

### Alternative 1: [Alternative Name]

| Aspect | Details |
|--------|---------|
| **Description** | [What this alternative entails] |
| **Pros** | [Advantages] |
| **Cons** | [Disadvantages] |
| **Cost** | [Estimated cost] |
| **Why Rejected** | [Reason for not selecting] |

### Alternative 2: [Alternative Name]

| Aspect | Details |
|--------|---------|
| **Description** | [What this alternative entails] |
| **Pros** | [Advantages] |
| **Cons** | [Disadvantages] |
| **Cost** | [Estimated cost] |
| **Why Rejected** | [Reason for not selecting] |

---

## Comparison Matrix

| Criteria | **Selected Option** | Alternative 1 | Alternative 2 |
|----------|-------------------|---------------|---------------|
| **Cost (3-year)** | [$X,XXX] | [$X,XXX] | [$X,XXX] |
| **Risk** | [Low/Medium/High] | [Level] | [Level] |
| **Scalability** | [Low/Medium/High] | [Level] | [Level] |
| **Time to Implement** | [X weeks] | [X weeks] | [X weeks] |
| **Maintainability** | [Low/Medium/High] | [Level] | [Level] |
| **Team Skills Match** | [Good/Partial/Poor] | [Level] | [Level] |
| **UiPath Native** | [Yes/Partial/No] | [Level] | [Level] |
| **TOTAL SCORE** | **[X/7]** | [X/7] | [X/7] |

---

## Implementation Notes

> How will this decision be implemented? Any specific steps, timeline, or dependencies?

**Implementation Steps:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Dependencies:**
- [Dependency 1]
- [Dependency 2]

**Timeline:**
- [Milestone 1]: [Date]
- [Milestone 2]: [Date]

---

## Compliance Impact

| Regulation | Impact | Action Required |
|------------|--------|----------------|
| [GDPR/HIPAA/SOX/etc.] | [Does this decision affect compliance?] | [What needs to change?] |

---

## Related ADRs

| ADR ID | Title | Relationship |
|--------|-------|-------------|
| [ADR-XXX] | [Title] | [Prerequisite / Related / Superseded by] |
| [ADR-XXX] | [Title] | [Relationship] |

---

## References

| Source | Link | Relevance |
|--------|------|-----------|
| [UiPath Documentation] | [docs.uipath.com link] | [How this source informed the decision] |
| [Internal Standard] | [Internal link] | [Relevant policy or standard] |

---

## Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Solution Architect | [Name] | [Signature] | [Date] |
| Process Owner | [Name] | [Signature] | [Date] |
| IT Representative | [Name] | [Signature] | [Date] |

---

> **ADR Version**: 1.0
> **Last Updated**: [YYYY-MM-DD]
