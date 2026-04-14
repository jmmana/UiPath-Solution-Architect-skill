# REFramework Best Practices

> **Purpose**: Comprehensive guide to the Robotic Enterprise Framework (REFramework)
> **Based on**: Official UiPath REFramework documentation and best practices
> **Reference**: [UiPath REFramework Documentation](https://docs.uipath.com/robotic-enterprise-framework/)

---

## 1. What is REFramework?

REFramework (Robotic Enterprise Framework) is UiPath's recommended architecture for transaction-based automation. It provides:

- **State machine-based workflow** with 4 states: Init, Get Transaction, Process, End
- **Built-in retry mechanism** for system exceptions
- **Comprehensive logging** at every step
- **Configuration management** via Orchestrator Assets
- **Security best practices** baked in

---

## 2. REFramework Architecture

### 2.1 State Machine Diagram

```mermaid
stateDiagram-v2
    [*] --> Init
    Init --> GetTransaction: Success
    Init --> End: System Exception
    
    GetTransaction --> Process: Transaction Retrieved
    GetTransaction --> End: No More Items
    GetTransaction --> End: System Exception
    
    Process --> GetTransaction: Success
    Process --> Retry: System Exception
    Process --> GetTransaction: Business Rule Exception
    
    Retry --> GetTransaction: Retry Count < Max
    Retry --> End: Max Retries Exceeded
    
    End --> [*]
```

### 2.2 Workflow Files

| File | Purpose | Input | Output |
|------|---------|-------|--------|
| **Main.xaml** | Entry point, runs state machine | Config file path | Execution summary |
| **InitAllSettings.xaml** | Load configuration | Config file path | Config dictionary |
| **InitAllApplications.xaml** | Open/login to applications | Config dictionary | Application handles |
| **GetTransactionData.xaml** | Retrieve next transaction | Queue/Config | TransactionItem |
| **Process.xaml** | Process single transaction | TransactionItem | Transaction status |
| **EndProcess.xaml** | Cleanup, reporting | Statistics | Summary report |
| **SetTransactionStatus.xaml** | Update queue item status | Status, exception | — |
| **TakeScreenshot.xaml** | Capture UI on error | Screenshot name | File path |
| **RetryCurrentTransaction.xaml** | Handle retry logic | Exception, retry count | Retry decision |

---

## 3. When to Use REFramework

| Scenario | Use REFramework? | Rationale |
|----------|-----------------|-----------|
| Queue-based transaction processing | ✅ Yes | Designed for this |
| Single-process, no queue | ⚠️ Modified | Simplify to 2-state machine |
| Real-time event-driven | ⚠️ Adapted | Replace GetTransaction with event trigger |
| Simple linear workflow | ❌ No | Use single workflow |
| Multi-process, shared infrastructure | ✅ Yes | Modular, scalable |
| Attended, user-triggered | ⚠️ Consider | May be overkill for simple attended |

---

## 4. Configuration Best Practices

### 4.1 Orchestrator Asset Setup

| Asset Name | Type | Scope | Example |
|------------|------|-------|---------|
| `ConfigFile` | Text | Process | `\\share\config.xlsx` |
| `App1_Url` | Text | Process | `https://app.company.com` |
| `App1_Credentials` | Credential | Process | [Stored securely] |
| `MaxRetries` | Integer | Process | `3` |
| `ProcessingTimeout` | Integer | Process | `300` |

### 4.2 Config File Structure (Excel/JSON)

```
Settings sheet:
| Name              | Value                    |
|-------------------|--------------------------|
| App1_Url          | https://app.company.com  |
| App1_Timeout      | 30                       |
| MaxRetries        | 3                        |
| LogFolder         | C:\Logs                  |
```

---

## 5. Exception Handling in REFramework

### 5.1 Exception Types

| Exception | State | Action | Retry? | Set Status |
|-----------|-------|--------|--------|-----------|
| **System Exception** | Any | Log, screenshot, retry | Yes (MaxRetries) | [Retry → Failed] |
| **Business Rule Exception** | Process | Log, continue | No | [Business Rule Exception] |
| **Application Exception** | Init, GetTransaction | Log, halt | Depends | [Failed] |

### 5.2 Retry Logic

```
Retry Rules:
1. Max retries: configurable via Config (default: 3)
2. Backoff: exponential (1s, 2s, 4s) or fixed
3. Postpone: if retry count < max, postpone queue item
4. Max exceeded: mark as Failed, log full details
5. Different exception types: separate retry counters
```

---

## 6. Logging Standards

| State | Log Events | Level |
|-------|-----------|-------|
| **Init** | Settings loaded, applications opened | Info |
| **Init (error)** | Settings load failure, app login failure | Error |
| **GetTransaction** | Transaction retrieved, no more items | Info |
| **GetTransaction (error)** | Queue connection failure | Error |
| **Process** | Processing started, processing complete | Info |
| **Process (business exception)** | Rule violated, data invalid | Warn |
| **Process (system exception)** | App error, timeout | Error |
| **Retry** | Retry attempt N of Max | Warn |
| **End** | Final statistics, summary | Info |

---

## 7. Customization Patterns

### 7.1 Adding Pre-Process Validation

```
Insert in Process.xaml BEFORE business logic:
1. Validate transaction data completeness
2. Check prerequisites (system availability, data state)
3. If validation fails → Business Rule Exception
```

### 7.2 Adding Post-Process Actions

```
Insert in Process.xaml AFTER business logic:
1. Update external system/notification
2. Archive processed document
3. Generate output file/email
4. If any post-action fails → System Exception (retry)
```

### 7.3 Multi-Queue Support

```
Modify GetTransactionData.xaml:
1. Check multiple queues in priority order
2. Return transaction from highest-priority queue with items
3. Track queue source in transaction-specific field
```

---

## 8. Anti-Patterns to Avoid

| Anti-Pattern | Symptom | Solution |
|-------------|---------|----------|
| **God Process.xaml** | 200+ activities in single workflow | Split into child workflows |
| **Hardcoded config** | Settings in workflow variables | Move to Orchestrator Assets |
| **No screenshots on error** | Cannot diagnose production failures | Enable TakeScreenshot in system exception handler |
| **Swallowing exceptions** | Errors logged but transaction marked Success | Set correct status per exception type |
| **Infinite retry loop** | Retry count not incremented | Ensure RetryCurrentTransaction increments counter |
| **Missing Init failure handling** | Workflow continues without app connection | Stop and throw in Init |
| **Credential in workflow** | Password in variable | Use Orchestrator Credential Assets |

---

## 9. Performance Optimization

| Technique | Impact | Implementation |
|-----------|--------|---------------|
| **Minimize GetTransaction polling** | Reduce Orchestrator API calls | Use `Get Queue Items` with filter |
| **Batch operations** | Fewer UI interactions | Process multiple items per transaction when possible |
| **Optimize selectors** | Faster UI interactions | Use direct selectors, avoid wildcards |
| **Parallel child workflows** | Linear speedup | Run independent workflows in parallel |
| **Reduce logging verbosity** | Lower I/O overhead | Only log at necessary level |

---

## 10. Testing REFramework

| Test Type | Scenario | Expected Result |
|-----------|----------|----------------|
| **Happy Path** | Valid queue items, no errors | All items processed successfully |
| **Business Rule Exception** | Item fails validation | Item marked "Business Rule Exception", next item processed |
| **System Exception (recoverable)** | Temporary app failure | Retry succeeds within MaxRetries |
| **System Exception (persistent)** | App permanently unavailable | Item marked "Failed" after MaxRetries, alert sent |
| **Empty Queue** | No items in queue | Workflow ends gracefully |
| **Config Missing** | Required asset not found | Workflow fails at Init with clear error |

---

> **Document Version**: 1.0
> **Last Updated**: [YYYY-MM-DD]
> **Maintained By**: UiPath Solution Architect Skill
