# Technical Design Document (TDD) Template

> **Purpose**: Detailed technical specifications for development team handoff
> **Audience**: Developers, Testers, Technical Leads
> **Based on**: UiPath development best practices, REFramework specifications
> **Reference**: [UiPath Documentation](https://docs.uipath.com/)

---

## Document Information

| Field | Value |
|-------|-------|
| **Solution Name** | [Solution Name] |
| **SDD Reference** | [SDD-ID, Version] |
| **Lead Developer** | [Name, Title] |
| **Solution Architect** | [Name, Title] |
| **Date** | [YYYY-MM-DD] |
| **Version** | [1.0] |

---

## 1. Project Structure

### 1.1 Directory Layout

```
[ProjectName]/
├── Main.xaml
├── Framework/
│   ├── InitAllSettings.xaml
│   ├── InitAllApplications.xaml
│   ├── Process.xaml
│   ├── EndProcess.xaml
│   └── RetryCurrentTransaction.xaml
├── Workflows/
│   ├── [Workflow1].xaml
│   ├── [Workflow2].xaml
│   └── [Workflow3].xaml
├── Libraries/
│   └── [Library].xaml
├── Exceptions/
│   ├── BusinessRuleException.xaml
│   └── SystemException.xaml
├── assets/
│   └── [Templates, mappings]
└── project.json
```

### 1.2 Project Dependencies

| Package | Version | Purpose | Source |
|---------|---------|---------|--------|
| UiPath.System.Activities | [Latest] | System activities | [UiPath Feed] |
| UiPath.Mail.Activities | [Latest] | Email integration | [UiPath Feed] |
| UiPath.Excel.Activities | [Latest] | Excel processing | [UiPath Feed] |
| UiPath.AI.Center.Activities | [Latest] | ML model integration | [UiPath Feed] |
| [Custom Package] | [Version] | [Purpose] | [Private Feed] |

---

## 2. Configuration Design

### 2.1 Orchestrator Assets

| Asset Name | Type | Scope | Description | Default Value |
|------------|------|-------|-------------|--------------|
| `App1_Url` | Text | Process | [Application URL] | [https://...] |
| `App1_Credentials` | Credential | Process | [App login credentials] | [—] |
| `MaxRetries` | Int32 | Process | [Maximum retry count] | [3] |
| `ProcessingTimeout` | Int32 | Process | [Timeout in seconds] | [300] |

### 2.2 Orchestrator Queues

| Queue Name | Description | Priority | Retry Strategy | Sensitive Data |
|------------|-------------|----------|---------------|----------------|
| `[QueueName]` | [Queue purpose] | [Medium] | [Retry 3x on system exception] | [Yes — configure encrypted fields] |

### 2.3 Queue Schema

| Field Name | Type | Required | Description | Example |
|------------|------|----------|-------------|---------|
| `InvoiceNumber` | Text | Yes | [Invoice identifier] | [INV-2026-001] |
| `VendorName` | Text | Yes | [Vendor name] | [Acme Corp] |
| `Amount` | Decimal | Yes | [Invoice amount] | [1,250.00] |
| `AttachmentPath` | Text | Yes | [File location] | [\\share\invoices\...] |

---

## 3. Workflow Specifications

### 3.1 Main.xaml

| Aspect | Specification |
|--------|--------------|
| **Purpose** | Entry point, orchestrates framework workflows |
| **Input** | Configuration file path (optional) |
| **Output** | Execution summary, statistics |
| **Error Handling** | Global try-catch, dispatch to framework error handler |

### 3.2 InitAllSettings.xaml

| Aspect | Specification |
|--------|--------------|
| **Purpose** | Load configuration from Orchestrator Assets and config files |
| **Input** | ConfigFilePath (argument) |
| **Output** | Config dictionary |
| **Activities** | [Get Asset], [Read Config File], [Validate Settings] |
| **Error Handling** | [Throw if critical config missing] |

### 3.3 InitAllApplications.xaml

| Aspect | Specification |
|--------|--------------|
| **Purpose** | Open and login to all required applications |
| **Input** | Config dictionary |
| **Output** | Application session handles |
| **Activities** | [Open Browser], [Start Process], [Login] |
| **Error Handling** | [Kill processes on failure, throw system exception] |

### 3.4 Process.xaml

| Aspect | Specification |
|--------|--------------|
| **Purpose** | Core transaction processing logic |
| **Input** | Queue item (TransactionItem) |
| **Output** | Transaction status (Success/Business Rule Exception/System Exception) |
| **Activities** | [Extract Data], [Validate], [Update Systems], [Log Results] |
| **Error Handling** | [Business rule exception → continue; System exception → retry] |

### 3.5 EndProcess.xaml

| Aspect | Specification |
|--------|--------------|
| **Purpose** | Graceful shutdown — close applications, send reports |
| **Input** | Statistics, session handles |
| **Output** | Summary report |
| **Activities** | [Close Applications], [Send Email Report], [Log Statistics] |
| **Error Handling** | [Log errors, continue shutdown] |

### 3.6 RetryCurrentTransaction.xaml

| Aspect | Specification |
|--------|--------------|
| **Purpose** | Retry failed transaction with incremented counter |
| **Input** | TransactionItem, Exception |
| **Output** | Retry decision |
| **Activities** | [Check Retry Count], [Increment Counter], [Set Postpone] |
| **Error Handling** | [Max retries exceeded → mark as failed] |

---

## 4. Integration Specifications

### 4.1 [System A] Integration

| Aspect | Detail |
|--------|--------|
| **System** | [SAP ECC 6.0] |
| **Method** | [UI Automation — SAP GUI] |
| **Transaction** | [MIRO — Invoice Verification] |
| **Selectors** | [Use SAP-specific selectors, version-controlled] |
| **Error Handling** | [Retry on SAP GUI timeout, alert on SAP unavailable] |
| **Data Mapping** | [Queue Field → SAP Field mapping table] |

### 4.2 [System B] Integration

| Aspect | Detail |
|--------|--------|
| **System** | [Email — Outlook/IMAP] |
| **Method** | [IMAP API — Get Mail activity] |
| **Operations** | [Read, Download Attachment, Move to Folder] |
| **Error Handling** | [Retry on connection failure, log on auth failure] |
| **Credentials** | [Orchestrator Asset — Email_Credentials] |

---

## 5. Exception Handling Specifications

### 5.1 Exception Classification

| Exception Type | Detection Method | Action | Retry | Set Transaction Status |
|----------------|-----------------|--------|-------|----------------------|
| **Business Rule** | [Validation fails business rule] | [Log, continue] | No | [Business Rule Exception] |
| **System** | [Application error, timeout] | [Retry with backoff] | Yes (3x) | [Retry → Failed after max] |
| **Application** | [UI element not found] | [Retry, alternative path] | Yes (2x) | [Retry → Failed after max] |
| **Infrastructure** | [Network, server failure] | [Halt, alert] | No | [Failed — infrastructure] |

### 5.2 Business Rule Exceptions

| Rule ID | Rule | Detection | Action | Escalation |
|---------|------|-----------|--------|-----------|
| BR-001 | [Invoice amount exceeds PO by >tolerance] | [Amount comparison] | [Flag, route to Action Center] | [AP Manager approval] |
| BR-002 | [PO number not found] | [SAP PO lookup returns null] | [Flag, email procurement] | [Procurement resolves] |

### 5.3 System Exceptions

| Exception | Cause | Detection | Recovery | Prevention |
|-----------|-------|-----------|----------|-----------|
| [SAP GUI timeout] | [SAP server overloaded] | [Activity timeout] | [Retry with exponential backoff] | [Schedule during off-peak] |
| [Element not found] | [UI changed, wrong screen] | [Selector fails] | [Retry, navigate to expected screen] | [Versioned selectors] |

---

## 6. Logging Specifications

### 6.1 Logging Standards

| Event | Log Level | Message Format | Data Included |
|-------|-----------|---------------|---------------|
| Transaction start | Info | `[{TransactionID}] Processing started` | [Transaction ID, type] |
| Transaction complete | Info | `[{TransactionID}] Processing completed in {X}s` | [Transaction ID, duration] |
| Business rule exception | Warn | `[{TransactionID}] Business rule violated: {RuleID}` | [Transaction ID, rule, data] |
| System exception | Error | `[{TransactionID}] System error: {ExceptionType} — {Message}` | [Transaction ID, exception] |
| Application login | Info | `Login to {Application} successful` | [Application name] |
| Application login failure | Error | `Login to {Application} failed: {Reason}` | [Application, reason] |

### 6.2 PII & Sensitive Data Handling

| Data Type | Log Treatment | Example |
|-----------|--------------|---------|
| PII (name, address) | [Masked — show first/last char only] | `Name: J***n D**` |
| Financial amounts | [Logged in full — required for audit] | `Amount: $1,250.00` |
| Credentials | [NEVER logged] | [Not applicable] |
| Invoice numbers | [Logged in full — required for tracking] | `INV-2026-001` |

---

## 7. Selector Design

### 7.1 Selector Standards

| Rule | Standard | Example |
|------|----------|---------|
| **Prefer ID/name over position** | Use stable attributes | `id='submitBtn'` not `idx='5'` |
| **Avoid wildcards where possible** | Exact match when feasible | `name='InvoiceNumber'` not `name='*Number*'` |
| **Use application model** | Centralized selector management | [UiPath Object Repository] |
| **Version selectors** | Track changes, enable rollback | [Selector version in Git] |
| **Test selector resilience** | Validate across scenarios | [Test with different data states] |

### 7.2 Selector Registry

| Screen | Element | Selector Strategy | Fallback | Version |
|--------|---------|----------------|----------|---------|
| [SAP MIRO — Initial] | [PO Number field] | [id + name] | [aaname wildcard] | [v1.0] |
| [SAP MIRO — Results] | [Status indicator] | [class + idx] | [aaname] | [v1.0] |

---

## 8. Testing Strategy

### 8.1 Test Cases

| Test ID | Scenario | Input | Expected Result | Test Type |
|---------|----------|-------|----------------|-----------|
| TC-001 | Happy path — valid PO invoice | [Valid invoice PDF] | [Invoice posted, status = Success] | [Unit] |
| TC-002 | Business rule — amount mismatch | [Invoice > PO by 10%] | [Flagged, routed to Action Center] | [Unit] |
| TC-003 | System exception — SAP timeout | [Simulate SAP timeout] | [Retry 3x, then fail with alert] | [Unit] |
| TC-004 | Volume test — 500 invoices/hour | [500 invoices queued] | [All processed within SLA] | [Performance] |

### 8.2 Test Environment

| Environment | Purpose | Data | Access |
|-------------|---------|------|--------|
| **Development** | Unit testing, debugging | [Sample test data] | [Developers] |
| **Testing** | Integration, UAT | [Anonymized production data] | [Testers, SMEs] |
| **Production** | Live execution | [Live data] | [Robots only] |

---

## 9. Deployment Specifications

### 9.1 Deployment Process

```
1. Developer commits to feature branch
2. Code review by peer developer
3. Merge to main → auto-build in CI/CD
4. Deploy package to Testing environment
5. UAT execution and sign-off
6. Deploy approved package to Production
7. Monitor hypercare period (4 weeks)
```

### 9.2 Orchestrator Package

| Field | Value |
|-------|-------|
| **Package Name** | [ProjectName] |
| **Version** | [1.0.0] |
| **Environment** | [Testing → Production] |
| **Dependencies** | [List of required packages] |
| **Robot Requirements** | [Unattended, Windows, .NET 6+] |

### 9.3 Rollback Plan

| Scenario | Action | Responsible |
|----------|--------|-------------|
| Deployment fails | [Revert to previous package version] | [IT Ops] |
| Critical bug in production | [Disable schedule, revert package, hotfix] | [Developer + IT Ops] |

---

## 10. Operational Runbook

### 10.1 Daily Operations

| Task | Frequency | Responsible | Procedure |
|------|-----------|-------------|-----------|
| Robot health check | Daily | IT Ops | [Check Orchestrator dashboard] |
| Queue backlog review | Daily | Support Team | [Review queue analytics] |
| Exception report review | Daily | Support Team | [Review failed items, triage] |

### 10.2 Incident Response

| Incident | Severity | Response Time | Resolution Target | Escalation |
|----------|----------|--------------|-------------------|-----------|
| All robots down | [Critical] | [15 min] | [2 hours] | [IT Director] |
| Application unavailable | [High] | [30 min] | [4 hours] | [App Owner + Architect] |
| Exception rate spike | [Medium] | [1 hour] | [Same business day] | [Support Lead] |

---

## 11. Appendices

### A: Variable Naming Conventions

| Type | Convention | Example |
|------|-----------|---------|
| Arguments | `in_` / `out_` / `io_` prefix | `in_ConfigFilePath` |
| Local variables | CamelCase | `invoiceNumber` |
| Configuration keys | PascalCase with underscores | `App1_Url` |
| Queues | PascalCase | `AP_InvoiceProcessing` |

### B: Code Review Checklist

- [ ] No hardcoded credentials
- [ ] No hardcoded selectors (use application model)
- [ ] All workflows documented
- [ ] Error handling implemented per specification
- [ ] Logging implemented per specification
- [ ] Variable naming conventions followed
- [ ] No unused variables or dead code
- [ ] Unit tests pass

---

> **Document End** | Version: [1.0] | Last Updated: [YYYY-MM-DD]
