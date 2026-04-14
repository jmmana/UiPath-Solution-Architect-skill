# Custom Enterprise Framework Guidance

> **Purpose**: When and how to build custom automation frameworks beyond REFramework
> **Based on**: UiPath Enterprise Framework patterns, real-world architecture experience
> **Reference**: [UiPath Documentation](https://docs.uipath.com/)

---

## 1. When to Build a Custom Framework

| Scenario | REFramework Sufficient? | Custom Framework Needed? | Rationale |
|----------|----------------------|----------------------|----------|
| Queue-based, transaction processing | ✅ Yes | ❌ No | REFramework is designed for this |
| Event-driven, real-time processing | ⚠️ Modified | ✅ Yes | REFramework is polling-based |
| Multi-agent orchestration | ❌ No | ✅ Yes | Requires custom coordination |
| Streaming data processing | ❌ No | ✅ Yes | Requires continuous processing |
| Complex state management | ⚠️ Modified | ✅ Yes | State machine too limiting |
| Agentic AI workflows | ❌ No | ✅ Yes | Requires tool-use, planning loops |
| Integration Service-heavy | ⚠️ Modified | ✅ Yes | API-first, different patterns |
| Citrix/VDI with Computer Vision | ✅ Yes | ⚠️ Maybe | REFramework works, may need CV optimization |

---

## 2. Custom Framework Design Principles

### 2.1 Core Principles (Apply to Any Framework)

1. **Separation of Concerns**: Isolate configuration, business logic, infrastructure
2. **Configuration over Code**: Externalize all settings
3. **Fail Fast, Fail Explicitly**: Detect and report errors immediately
4. **Idempotent Operations**: Safe to retry without side effects
5. **Observable**: Comprehensive logging, metrics, alerting
6. **Scalable**: Horizontal scaling without redesign
7. **Testable**: Unit-testable components, mockable dependencies
8. **Versioned**: Framework version tracked, changes documented

### 2.2 Framework Layers

```
┌─────────────────────────────────────────┐
│           Orchestrator Layer             │
│  (Queues, Assets, Schedules, Robots)     │
├─────────────────────────────────────────┤
│          Framework Infrastructure         │
│  (Logging, Error Handling, Retry, Config) │
├─────────────────────────────────────────┤
│          Business Logic Layer            │
│  (Process-specific workflows, rules)      │
├─────────────────────────────────────────┤
│          Integration Layer               │
│  (System adapters, APIs, UI automation)   │
├─────────────────────────────────────────┤
│          Data Layer                      │
│  (Queue items, reference data, output)    │
└─────────────────────────────────────────┘
```

---

## 3. Event-Driven Framework Pattern

### 3.1 Architecture

```mermaid
graph LR
    A[Webhook/Event] --> B[Integration Service]
    B --> C[Orchestrator Queue]
    C --> D[Event Processor Robot]
    D --> E[Business Logic]
    E --> F[System Updates]
    E --> G[Response/Notification]
```

### 3.2 Workflow Structure

```
EventDrivenFramework/
├── Main.xaml
├── Framework/
│   ├── InitInfrastructure.xaml      # Setup logging, config, connections
│   ├── ListenForEvents.xaml         # Event subscription/polling
│   ├── RouteEvent.xaml              # Event classification, routing
│   ├── ProcessEvent.xaml            # Event-specific business logic
│   ├── SendResponse.xaml            # Response/notification
│   └── HandleError.xaml             # Error handling, alerting
├── Handlers/
│   ├── [EventType1]Handler.xaml     # Specific event handler
│   ├── [EventType2]Handler.xaml
│   └── [EventType3]Handler.xaml
└── project.json
```

### 3.3 Key Differences from REFramework

| Aspect | REFramework | Event-Driven Framework |
|--------|-------------|----------------------|
| **Trigger** | Scheduled/polling queue | Event/webhook |
| **State Machine** | 4 states | Event router → handler |
| **Latency** | Polling interval dependent | Near real-time |
| **Scaling** | Add robots to pool | Add event processors |
| **Error Handling** | Retry queue item | Retry event, dead letter queue |

---

## 4. Multi-Agent Orchestration Pattern

### 4.1 Architecture

```mermaid
graph TB
    subgraph Orchestrator
        A[Orchestrator Queue]
    end
    
    subgraph Agent Pool
        A --> B[Agent 1 — Extractor]
        A --> C[Agent 2 — Validator]
        A --> D[Agent 3 — Processor]
        A --> E[Agent 4 — Notifier]
    end
    
    subgraph Coordination
        B --> F[Coordinator Workflow]
        C --> F
        D --> F
        E --> F
    end
    
    F --> G[Final Output]
```

### 4.2 Coordination Strategy

| Strategy | When to Use | Implementation |
|----------|-------------|---------------|
| **Sequential Pipeline** | Agents must run in order | Single queue, each agent processes and re-enqueues |
| **Parallel Pipeline** | Agents can run concurrently | Multiple queues, coordinator aggregates results |
| **Fan-Out/Fan-In** | One input, multiple parallel processes, aggregate | Parent queue → child queues → aggregator |
| **Dynamic Routing** | Processing path depends on data | Router agent classifies and routes to appropriate queue |

---

## 5. AI-Hybrid Framework Pattern

### 5.1 Architecture (RPA + AI + Human)

```
AIHybridFramework/
├── Main.xaml
├── Framework/
│   ├── InitAIModels.xaml           # Load AI Center models
│   ├── ExtractWithAI.xaml          # Document Understanding / ML extraction
│   ├── ValidateConfidence.xaml     # Check confidence thresholds
│   ├── HumanValidation.xaml        # Action Center for low-confidence items
│   ├── ProcessWithRPA.xaml         # RPA processing of validated data
│   └── TrainModel.xaml             # Feedback loop for ML improvement
├── project.json
```

### 5.2 Confidence-Based Routing

```
Extracted Document
       │
       ▼
Confidence Score
       │
       ├─ High (≥90%) → Auto-process with RPA
       │
       ├─ Medium (70-89%) → Flag for review, auto-process with caveat
       │
       └─ Low (<70%) → Route to Action Center for human validation
```

---

## 6. Custom Framework Checklist

Before building a custom framework:

- [ ] REFramework evaluated and found insufficient
- [ ] Requirements documented for why custom is needed
- [ ] Framework layers defined (infrastructure, business logic, integration, data)
- [ ] Error handling strategy documented
- [ ] Logging strategy defined
- [ ] Configuration management designed
- [ ] Testing strategy defined
- [ ] Version control and change management planned
- [ ] Migration path from existing framework (if applicable)
- [ ] Documentation complete for development team

---

## 7. Framework Selection Decision Tree

```
START: What type of automation?
│
├─ Transaction-based, queue-driven
│     → REFramework
│
├─ Event-driven, real-time
│     → Event-Driven Framework
│
├─ Multi-system coordination, API-first
│     → Integration Service + Custom Orchestration
│
├─ AI-heavy, ML models, document processing
│     → AI-Hybrid Framework
│
├─ Multiple robots coordinating
│     → Multi-Agent Orchestration
│
├─ Simple, linear, single-system
│     → Single Workflow (no framework needed)
│
└─ Complex state machine, custom logic
      → Custom State Machine Framework
```

---

> **Document Version**: 1.0
> **Last Updated**: [YYYY-MM-DD]
> **Maintained By**: UiPath Solution Architect Skill
