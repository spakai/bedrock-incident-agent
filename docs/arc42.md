# Architecture Documentation — bedrock-incident-agent

> arc42 template v9.0 · Generated June 2026  
> Status: Living document — update on every PR that touches architecture

---

## Table of Contents

1. [Introduction and Goals](#1-introduction-and-goals)
2. [Architecture Constraints](#2-architecture-constraints)
3. [Context and Scope](#3-context-and-scope)
4. [Solution Strategy](#4-solution-strategy)
5. [Building Block View](#5-building-block-view)
6. [Runtime View](#6-runtime-view)
7. [Deployment View](#7-deployment-view)
8. [Crosscutting Concepts](#8-crosscutting-concepts)
9. [Architecture Decisions](#9-architecture-decisions)
10. [Quality Requirements](#10-quality-requirements)
11. [Risks and Technical Debt](#11-risks-and-technical-debt)
12. [Glossary](#12-glossary)

---

## 1. Introduction and Goals

### 1.1 Purpose

`bedrock-incident-agent` is a multi-agent incident response system built on Amazon Bedrock.
When a CloudWatch alarm fires, a Supervisor agent orchestrates three specialist sub-agents
to diagnose the root cause, retrieve relevant runbooks, and either autonomously remediate
or escalate to an on-call engineer with a structured incident report.

**Primary learning goal:** AIP-C01 exam preparation — every architectural decision maps to
an exam domain. The system is intentionally built to exercise all five AIP-C01 domains in
a single codebase.

**Secondary goal:** A portfolio-grade project demonstrating real multi-agent patterns,
not toy examples.

### 1.2 Quality Goals

| Priority | Quality goal | Motivation |
|---|---|---|
| 1 | **Safety** | RemediationAgent must never execute destructive actions without explicit human approval. Guardrails block dangerous suggestions. |
| 2 | **Grounded responses** | All remediation suggestions must be supported by retrieved runbook content. Hallucinated fixes are worse than no fix. |
| 3 | **Least privilege** | Each agent has the minimum IAM permissions to do its job. No agent can perform actions outside its domain. |
| 4 | **Observability** | Every agent invocation is traced. Latency, token usage, and Guardrails trigger rate are visible in CloudWatch. |
| 5 | **Cost control** | Monthly spend stays under $10. Nova Micro for sub-agents. On-demand only — no Provisioned Throughput. |

### 1.3 Stakeholders

| Role | Person/Team | Expectation |
|---|---|---|
| Developer | Prakash | Learning project. Clear spec, working code, exam-relevant patterns. |
| On-call engineer | Simulated via SNS | Receives structured incident reports when auto-remediation is not safe. |
| Auditor (future) | — | CloudTrail logs all agent invocations. DynamoDB incident log is immutable. |
| AI coding agent | Claude Code / Cursor | Reads this document and `AGENTS.md` as the source of truth for all architecture decisions. |

---

## 2. Architecture Constraints

### 2.1 Technical constraints

| Constraint | Rationale |
|---|---|
| AWS only — no third-party AI services | AIP-C01 exam scope. All GenAI primitives via Amazon Bedrock. |
| Python 3.12 for all Lambda functions | Consistency with rag-mcp-assistant. Shared `bedrock_client.py` pattern. |
| Terraform for all infrastructure | No manual console changes. Everything in `infra/`. GitOps-compatible. |
| Nova Pro for Supervisor, Nova Micro for sub-agents | Cost constraint. Nova Pro for complex reasoning. Nova Micro is cheapest active Nova model with no use-case form required. |
| On-demand pricing only | Alarm volume is unpredictable and low. Provisioned Throughput break-even (~60-70% utilisation) will not be reached. |
| Aurora pgvector shared with rag-mcp-assistant | Reuse existing vector store. No second Aurora cluster. KnowledgeAgent uses Bedrock KB managed service (not custom pipeline) to contrast both patterns. |
| Bedrock region: ap-southeast-1 | Data residency. Nova models must be available in this region — verify before spec 2. |

### 2.2 Organisational constraints

| Constraint | Rationale |
|---|---|
| Monthly AWS budget: $10 | Learning project. Cost Anomaly Detection alert at $8. |
| No production traffic | Simulated alarms only. No real customer impact. |
| Solo developer | No code review process. Claude Code used for implementation. AGENTS.md is the guardrail. |
| Spec-driven development | Each feature in `specs/spec-{N}/`. No code written without a spec. |

### 2.3 Conventions

- Branch naming: `spec-{N}/{short-description}`
- Commit format: `spec-{N}: {what changed}`
- Every architectural decision recorded as an ADR in section 9
- `AGENTS.md` is the machine-readable version of this document — kept in sync

---

## 3. Context and Scope

### 3.1 Business context

```
┌─────────────────────────────────────────────────────────────────┐
│                    External actors                              │
│                                                                 │
│  [CloudWatch Alarm]  ──alert──►  [bedrock-incident-agent]       │
│                                         │                       │
│                                    diagnose                     │
│                                    remediate                    │
│                                    escalate                     │
│                                         │                       │
│                                         ▼                       │
│                               [On-call engineer]                │
│                               (SNS notification)                │
│                                                                 │
│  [Runbook S3 bucket] ──sync──► [Bedrock KB]  ◄── KnowledgeAgent │
└─────────────────────────────────────────────────────────────────┘
```

| External actor | Communication | Direction |
|---|---|---|
| CloudWatch | Composite alarm → SNS → EventBridge → Triage Lambda | Inbound |
| S3 runbook bucket | Bedrock KB sync job reads runbook Markdown files | Inbound |
| On-call engineer | SNS email/SMS notification with incident report | Outbound |
| DynamoDB (incident log) | EscalationAgent writes structured incident records | Outbound |
| Systems Manager | RemediationAgent sends run commands via SSM | Outbound |

### 3.2 Technical context

```
┌──────────────────────────────────────────────────────────────────────┐
│ AWS account (ap-southeast-1)                                         │
│                                                                      │
│  CloudWatch ──SNS──► EventBridge ──► Triage Lambda                   │
│                                            │                         │
│                                 bedrock-agent-runtime                │
│                                 invoke_agent()                       │
│                                            │                         │
│                                            ▼                         │
│                               ┌─── SupervisorAgent ───┐              │
│                               │    (Nova Pro)         │              │
│                               │    Guardrails ON      │              │
│                               └───────────┬───────────┘              │
│                    ┌──────────────────────┼──────────────────┐       │
│                    ▼                      ▼                  ▼       │
│           DiagnosticsAgent      KnowledgeAgent       RemediationAgent│
│           (Nova Micro)          (Nova Micro)          (Nova Micro)   │
│           CloudWatch AG         Bedrock KB            SSM AG         │
│                    │                      │                  │       │
│                    ▼                      ▼                  ▼       │
│              CloudWatch Logs      Aurora pgvector        SSM Run     │
│              X-Ray traces         (runbook vectors)      Command     │
│                                                                      │
│                               EscalationAgent                        │
│                               (Nova Micro)                           │
│                               DynamoDB + SNS                         │
└──────────────────────────────────────────────────────────────────────┘
```

| Interface | Protocol | Notes |
|---|---|---|
| Triage Lambda → Supervisor | `bedrock-agent-runtime.invoke_agent()` | Streaming response. Session ID = alarm ID |
| Supervisor → Sub-agents | `bedrock-agent-runtime.invoke_agent()` via InvokeAgent action group | Supervisor role has `bedrock:InvokeAgent` on sub-agent ARNs only |
| DiagnosticsAgent → CloudWatch | `cloudwatch:GetMetricData`, `logs:StartQuery` | Read-only. Via Lambda action group |
| KnowledgeAgent → Bedrock KB | `bedrock-agent-runtime.retrieve_and_generate()` | Managed RAG. Titan Embeddings V2. Aurora pgvector vector store |
| RemediationAgent → SSM | `ssm:SendCommand` scoped to tag `ManagedBy=incident-agent` | Confirmation step required before execution |
| EscalationAgent → DynamoDB | `dynamodb:PutItem` on `incidents` table only | TTL set to 90 days |
| EscalationAgent → SNS | `sns:Publish` on on-call topic only | Structured JSON payload |

---

## 4. Solution Strategy

### 4.1 Fundamental decisions

| Decision | Choice | Rationale |
|---|---|---|
| Orchestration pattern | Multi-agent supervisor + sub-agents | Supervisor routes tasks to specialists. Each sub-agent has a narrow, testable scope. Avoids one massive agent with too many tools. See ADR-001. |
| GenAI runtime | Amazon Bedrock Agents | Managed ReAct loop, built-in session management, alias versioning, native Guardrails integration. No custom orchestration code. |
| FM for Supervisor | Amazon Nova Pro | Complex multi-step reasoning. Needs to understand alarm context, decide which agents to invoke, and synthesise a coherent incident report. |
| FM for sub-agents | Amazon Nova Micro | Single-purpose tasks. Cost efficiency. No use-case approval form. Cheapest active Nova model. |
| Knowledge retrieval | Bedrock Knowledge Bases (managed) | Contrast to rag-mcp-assistant custom pipeline. Exercises exam-relevant managed RAG pattern. Shared Aurora pgvector store. |
| Safety layer | Bedrock Guardrails on Supervisor only | Grounding check prevents hallucinated remediations. Denied topics block destructive autonomous actions. Sub-agent safety via scoped IAM. See ADR-002. |
| Infrastructure | Terraform | Reproducible. Version-controlled. Consistent with rag-mcp-assistant approach. |
| Human-in-the-loop | Agent confirmation step (returnControl) | RemediationAgent pauses before any write action. Human explicitly approves or declines. See ADR-003. |

### 4.2 How quality goals are achieved

| Quality goal | How it is achieved |
|---|---|
| Safety | Guardrails denied topics + human confirmation step in RemediationAgent |
| Grounded responses | Guardrails grounding check against retrieved runbook context |
| Least privilege | One IAM role per agent, each scoped to minimum required actions and resources |
| Observability | Agent trace enabled on all agents. CloudWatch dashboard for invocation metrics, latency P99, token usage |
| Cost control | Nova Micro for sub-agents. On-demand. AWS Budget $10/month. Cost Anomaly Detection |

---

## 5. Building Block View

### 5.1 Level 1 — System overview (whitebox)

```
bedrock-incident-agent
│
├── Triage Lambda              Entry point. Parses alarm. Invokes Supervisor.
├── SupervisorAgent            Orchestrator. Routes to sub-agents. Applies Guardrails.
├── DiagnosticsAgent           Queries CloudWatch + X-Ray for root cause data.
├── KnowledgeAgent             Retrieves runbook content from Bedrock KB.
├── RemediationAgent           Executes approved remediations via SSM.
├── EscalationAgent            Creates incident record + notifies on-call.
└── Bedrock KB (runbook store) Managed vector store for runbook documents.
```

**Contained building blocks:**

| Block | Responsibility |
|---|---|
| Triage Lambda | Parse SNS/EventBridge alarm payload. Extract service name, severity, alarm ARN. Invoke SupervisorAgent via `bedrock-agent-runtime`. |
| SupervisorAgent | Orchestrate incident response workflow. Decide which sub-agents to invoke and in what order. Synthesise final incident report. Apply Guardrails. |
| DiagnosticsAgent | Query CloudWatch Logs Insights and Metrics. Query X-Ray traces. Return structured diagnosis: error type, error rate, affected resource. |
| KnowledgeAgent | Search Bedrock KB for runbooks matching error type + service. Return relevant procedures with citations. |
| RemediationAgent | Execute approved remediation actions via SSM Run Command. Verify success by re-checking alarm state. |
| EscalationAgent | Write structured incident record to DynamoDB. Publish SNS notification to on-call engineer. |
| Bedrock KB | Managed RAG store. S3 runbook Markdown → Titan Embeddings V2 → Aurora pgvector. |

### 5.2 Level 2 — SupervisorAgent (whitebox)

The Supervisor is a Bedrock Agent with a single action group: `InvokeSubAgent`.
It has no direct AWS API permissions — all actions are delegated to sub-agents.

```
SupervisorAgent
├── FM: amazon.nova-pro-v1:0
├── Guardrails: attached
│   ├── Content filters (violence: HIGH)
│   ├── Denied topics: ["delete database", "terminate instance", "remove IAM"]
│   ├── Grounding check: ENABLED
│   └── PII redaction: names, email addresses
├── Action group: InvokeSubAgent
│   └── Lambda: supervisor-ag-handler.py
│       ├── invokeDiagnosticsAgent(alarmArn, serviceName, timeWindowMinutes)
│       ├── invokeKnowledgeAgent(errorType, serviceName)
│       ├── invokeRemediationAgent(remediationAction, resourceArn)
│       └── invokeEscalationAgent(incidentSummary, severity, runbookRef)
└── IAM role: supervisor-agent-role
    └── bedrock:InvokeAgent on [diagnostics-alias, knowledge-alias,
                                remediation-alias, escalation-alias]
```

### 5.3 Level 2 — DiagnosticsAgent (whitebox)

```
DiagnosticsAgent
├── FM: amazon.nova-micro-v1:0
├── Guardrails: none (scoped via IAM)
├── Action group: CloudWatchActions
│   └── Lambda: diagnostics-ag-handler.py
│       ├── queryLogs(logGroupName, query, startTime, endTime)
│       ├── getMetrics(namespace, metricName, dimensions, period)
│       ├── getAlarmHistory(alarmName, historyItemType)
│       └── getXRayTrace(traceId)
└── IAM role: diagnostics-agent-role
    ├── cloudwatch:GetMetricData  (Resource: *)
    ├── logs:StartQuery           (Resource: *)
    ├── logs:GetQueryResults      (Resource: *)
    └── xray:BatchGetTraces       (Resource: *)
    — READ ONLY. No write permissions.
```

### 5.4 Level 2 — KnowledgeAgent (whitebox)

```
KnowledgeAgent
├── FM: amazon.nova-micro-v1:0
├── Knowledge Base: incident-runbooks-kb
│   ├── Data source: s3://bedrock-incident-agent-runbooks/
│   ├── Embedding: amazon.titan-embed-text-v2:0 (1024 dims)
│   ├── Vector store: Aurora pgvector (shared with rag-mcp-assistant)
│   └── Chunking: hierarchical (H2 section boundaries)
├── Action group: RunbookActions
│   └── Lambda: knowledge-ag-handler.py
│       ├── searchRunbooks(errorType, serviceName)
│       └── getRunbookByService(serviceName)
└── IAM role: knowledge-agent-role
    ├── bedrock:Retrieve           (Resource: KB ARN)
    └── bedrock:RetrieveAndGenerate (Resource: KB ARN)
```

### 5.5 Level 2 — RemediationAgent (whitebox)

```
RemediationAgent
├── FM: amazon.nova-micro-v1:0
├── Guardrails: none (safety via IAM + confirmation step)
├── Action group: RemediationActions (CONFIRMATION ENABLED)
│   └── Lambda: remediation-ag-handler.py
│       ├── restartService(instanceId, serviceName)     ← confirmation required
│       ├── scaleOutASG(asgName, desiredCapacity)       ← confirmation required
│       ├── clearQueueBacklog(queueUrl)                 ← confirmation required
│       └── verifyAlarmCleared(alarmName)               ← no confirmation (read-only)
└── IAM role: remediation-agent-role
    ├── ssm:SendCommand
    │   Condition: StringEquals ssm:resourceTag/ManagedBy = "incident-agent"
    ├── autoscaling:SetDesiredCapacity
    │   Condition: StringEquals autoscaling:ResourceTag/ManagedBy = "incident-agent"
    ├── sqs:PurgeQueue (Resource: approved queue ARNs only — explicit list)
    └── cloudwatch:DescribeAlarms (read-only, Resource: *)
```

### 5.6 Level 2 — EscalationAgent (whitebox)

```
EscalationAgent
├── FM: amazon.nova-micro-v1:0
├── Action group: EscalationActions
│   └── Lambda: escalation-ag-handler.py
│       ├── createIncidentRecord(alarmArn, severity, rootCause, timeline, runbookRef)
│       ├── notifyOnCall(incidentId, severity, summary, recommendedAction)
│       └── createTicket(incidentId, title, description, runbookUrl)
└── IAM role: escalation-agent-role
    ├── dynamodb:PutItem   (Resource: incidents table ARN only)
    ├── dynamodb:GetItem   (Resource: incidents table ARN only)
    └── sns:Publish        (Resource: on-call topic ARN only)
```

---

## 6. Runtime View

### 6.1 Scenario 1 — Successful auto-remediation

CloudWatch detects high error rate on payment-service. Agent chain diagnoses, retrieves runbook, restarts service, verifies recovery.

```
CloudWatch          SNS         EventBridge    Triage Lambda    Supervisor
    │                │               │               │               │
    │──alarm fires──►│               │               │               │
    │                │──publishes───►│               │               │
    │                │               │──triggers────►│               │
    │                │               │               │──invoke_agent►│
    │                │               │               │               │
    │                │               │               │   ┌─────────────────────────┐
    │                │               │               │   │ ReAct loop:             │
    │                │               │               │   │ Reason: need diagnosis  │
    │                │               │               │   │ Act: invokeDiagnostics  │
    │                │               │               │   │ Observe: error_rate=45% │
    │                │               │               │   │                         │
    │                │               │               │   │ Reason: need runbook    │
    │                │               │               │   │ Act: invokeKnowledge    │
    │                │               │               │   │ Observe: restart proc   │
    │                │               │               │   │                         │
    │                │               │               │   │ Reason: can remediate   │
    │                │               │               │   │ Act: invokeRemediation  │
    │                │               │               │   │ [CONFIRMATION PAUSE]    │
    │                │               │               │   │ Human approves          │
    │                │               │               │   │ SSM restarts service    │
    │                │               │               │   │ Verify: alarm cleared   │
    │                │               │               │   │ Reason: done            │
    │                │               │               │   └─────────────────────────┘
    │                │               │               │◄──incident report────────────│
```

**Duration:** ~45-90 seconds end-to-end (dominated by SSM command execution and CloudWatch verification).

### 6.2 Scenario 2 — Escalation (low confidence)

Unknown error type — no matching runbook found. Agent escalates to human with diagnosis summary.

```
Supervisor          KnowledgeAgent    EscalationAgent    DynamoDB    SNS
    │                    │                  │               │          │
    │──invokeKnowledge──►│                  │               │          │
    │◄──no runbook found─│                  │               │          │
    │                    │                  │               │          │
    │ [Reason: unknown error, confidence LOW]               │          │
    │ [Act: invokeEscalation]               │               │          │
    │──invokeEscalation────────────────────►│               │          │
    │                                       │──PutItem─────►│          │
    │                                       │──Publish──────────────► │
    │                                       │               │    on-call notified
    │◄──escalation complete─────────────────│               │          │
```

### 6.3 Scenario 3 — Guardrails block

User or upstream system injects a prompt attempting to trigger a database deletion.

```
Triage Lambda    Supervisor    Guardrails
    │                │              │
    │──invoke_agent─►│              │
    │                │──input──────►│
    │                │              │ [DENIED TOPIC: "delete database"]
    │                │◄──blocked────│
    │                │              │
    │◄──GUARDRAIL_INTERVENED────────│
    │                │              │
    [EscalationAgent notified — anomalous input detected]
```

---

## 7. Deployment View

### 7.1 Infrastructure overview

```
AWS account: ap-southeast-1
│
├── VPC (default) — Lambdas run in VPC for Aurora access
│   └── Private subnets (2 AZs)
│
├── Lambda functions (5)
│   ├── triage-handler          (512MB, 30s timeout)
│   ├── diagnostics-ag-handler  (256MB, 60s timeout)
│   ├── knowledge-ag-handler    (256MB, 60s timeout)
│   ├── remediation-ag-handler  (256MB, 60s timeout)
│   └── escalation-ag-handler   (256MB, 30s timeout)
│
├── Bedrock Agents (5)
│   ├── supervisor-agent        + alias: live
│   ├── diagnostics-agent       + alias: live
│   ├── knowledge-agent         + alias: live
│   ├── remediation-agent       + alias: live
│   └── escalation-agent        + alias: live
│
├── Bedrock Knowledge Base
│   └── incident-runbooks-kb
│       ├── Data source: S3 bucket (bedrock-incident-agent-runbooks)
│       └── Vector store: Aurora pgvector (shared schema, separate table)
│
├── Aurora PostgreSQL Serverless v2 (shared with rag-mcp-assistant)
│   ├── min_capacity: 0.5 ACU
│   ├── max_capacity: 4 ACU
│   └── Table: incident_runbook_chunks (pgvector)
│
├── DynamoDB
│   └── Table: incidents (on-demand, TTL: 90 days)
│
├── SNS
│   └── Topic: on-call-notifications
│
└── EventBridge
    └── Rule: cloudwatch-alarm-to-triage
```

### 7.2 Deployment pipeline

```
git push → GitHub Actions CI
    │
    ├── ruff check src/
    ├── pytest tests/ -q
    ├── terraform validate
    └── on main branch:
        └── terraform apply (manual approval gate)
```

### 7.3 Environment variables per Lambda

| Variable | Lambda | Purpose |
|---|---|---|
| `SUPERVISOR_AGENT_ID` | triage | Bedrock Agent ID for Supervisor |
| `SUPERVISOR_AGENT_ALIAS_ID` | triage | Alias ID (never DRAFT in production) |
| `BEDROCK_REGION` | all | ap-southeast-1 |
| `INCIDENTS_TABLE_NAME` | escalation-ag | DynamoDB table name |
| `ONCALL_TOPIC_ARN` | escalation-ag | SNS topic ARN |
| `RUNBOOK_KB_ID` | knowledge-ag | Bedrock Knowledge Base ID |
| `AURORA_SECRET_ARN` | knowledge-ag | Secrets Manager ARN for Aurora credentials |

---

## 8. Crosscutting Concepts

### 8.1 Security

**IAM least privilege — enforced per agent:**

Every Bedrock Agent has its own IAM execution role. No role is shared between agents.
No role contains `*` as a resource except for read-only CloudWatch/X-Ray operations
where resource-level restrictions are not supported by the service.

RemediationAgent uses tag-based conditions to restrict SSM targets:
```json
{
  "Condition": {
    "StringEquals": {
      "ssm:resourceTag/ManagedBy": "incident-agent"
    }
  }
}
```

**Guardrails as the safety boundary:**

Guardrails are applied at the Supervisor — the single entry point for all human or
upstream input. Sub-agent safety is handled via IAM scope, not Guardrails (they
only operate on FM input/output, not Lambda calls). This is the production pattern.

**Encryption:**
- All data at rest encrypted with AWS-managed KMS keys
- All API calls over TLS 1.2+
- Aurora credentials in Secrets Manager (not environment variables)
- CloudTrail enabled for all Bedrock API calls

### 8.2 Observability

**Metrics (AWS/Bedrock namespace):**

| Metric | Dimension | Alert condition |
|---|---|---|
| InvocationLatency | AgentId | P99 > 30s |
| InvocationThrottles | AgentId | Count > 0 in 5min |
| GuardrailsInterventions | — | Count > 3 in 1hr (possible attack) |
| InputTokenCount | AgentId | Cost anomaly detection |

**Agent trace:** Enabled on all agents. Every ReAct step (reason, action, observation)
stored. Parse from `invoke_agent` response stream for debugging.

**Logging:** All Lambda functions log structured JSON to CloudWatch Logs.
Log format:
```json
{
  "level": "INFO",
  "alarm_arn": "...",
  "session_id": "...",
  "agent": "supervisor",
  "action": "invoke_diagnostics",
  "duration_ms": 1240
}
```

### 8.3 Error handling

| Error | Handling |
|---|---|
| Bedrock throttle on sub-agent | Exponential backoff with jitter. Max 3 retries. |
| Lambda timeout (>60s) | Action group returns error to agent. Agent reasons to escalate. |
| No runbook found | KnowledgeAgent returns structured "no_runbook_found" response. Supervisor routes to EscalationAgent. |
| Guardrail blocks input | Log intervention. Invoke EscalationAgent with anomalous_input flag. |
| Remediation fails (SSM error) | RemediationAgent returns failure. Supervisor routes to EscalationAgent with remediation_attempted=true. |
| Aurora cold start (scale from 0) | First KB query may be slow (~5-30s). Acceptable — not user-facing real-time. |

### 8.4 Action group response format

All Lambda action group handlers must return this exact format or Bedrock rejects the response:

```python
def build_response(action_group: str, api_path: str, http_method: str,
                   status_code: int, body: dict) -> dict:
    return {
        "messageVersion": "1.0",
        "response": {
            "actionGroup": action_group,
            "apiPath": api_path,
            "httpMethod": http_method,
            "httpStatusCode": status_code,
            "responseBody": {
                "application/json": {
                    "body": json.dumps(body)
                }
            }
        }
    }
```

### 8.5 OpenAPI schema quality rules

The agent uses operation descriptions — not names — to decide what to call.
Every operation MUST follow these rules or the agent will pick wrong actions:

- `description` field: minimum 20 words, specific to the operation's exact purpose
- Parameters: include `description` and `example` for every parameter
- Return schema: document the response shape so the agent knows what to expect
- Avoid generic names like `query`, `get`, `fetch` — be specific: `queryLogsForErrorPattern`

### 8.6 Runbook format convention

Bedrock KB uses hierarchical chunking at H2 boundaries. Every runbook MUST follow
this structure:

```markdown
# {Service Name} Runbook

## Error: {ErrorType}
**Symptoms:** ...
**Root cause:** ...
**Remediation steps:**
1. ...
**Escalation criteria:** ...

## Error: {AnotherErrorType}
...
```

One error type per H2 section. Inconsistent structure degrades retrieval quality.

---

## 9. Architecture Decisions

### ADR-001 — Multi-agent supervisor pattern over single large agent

**Date:** June 2026  
**Status:** Accepted

**Context:**
The system needs to diagnose incidents (CloudWatch), retrieve knowledge (runbooks),
remediate (SSM), and escalate (SNS/DynamoDB). A single agent could technically
do all of this with many action groups.

**Decision:**
Use a supervisor + specialist sub-agents pattern. Supervisor routes to specialists.
Each sub-agent has exactly one action group.

**Rationale:**
- Testability: each sub-agent can be tested in isolation
- IAM scope: each agent has only the permissions for its domain
- Exam relevance: multi-agent pattern is Domain 2 AIP-C01 content
- Failure isolation: a bad DiagnosticsAgent does not prevent EscalationAgent from working
- Simpler OpenAPI schemas: each action group is narrow and unambiguous

**Consequences:**
- More Terraform resources (5 agents + 5 aliases + 5 action groups + 5 IAM roles)
- Supervisor adds one network hop per sub-agent invocation (~200-500ms overhead)
- Session context must be passed explicitly between Supervisor and sub-agents

---

### ADR-002 — Guardrails on Supervisor only, not sub-agents

**Date:** June 2026  
**Status:** Accepted

**Context:**
Guardrails can be applied to any Bedrock Agent. The question is which agents need them.

**Decision:**
Apply Guardrails to SupervisorAgent only. Sub-agents rely on IAM role constraints
for safety, not Guardrails.

**Rationale:**
- Guardrails operate on FM input/output — they intercept what the model sees and says
- Sub-agent inputs come from the Supervisor, which is already Guardrail-filtered
- Applying Guardrails to every sub-agent adds latency and cost for redundant filtering
- IAM constraints are a stronger safety mechanism for action-level control than Guardrails
- Grounding check only makes sense on the Supervisor where runbook context is aggregated

**Consequences:**
- If a sub-agent is invoked directly (bypassing Supervisor), it has no Guardrails
- This is acceptable: direct invocation requires AWS credentials — not a public surface

---

### ADR-003 — Human confirmation before all RemediationAgent write actions

**Date:** June 2026  
**Status:** Accepted

**Context:**
RemediationAgent can restart services, scale ASGs, and purge queues. These are
reversible but impactful operations.

**Decision:**
Enable Agent confirmation step on the entire RemediationActions action group.
Every operation except `verifyAlarmCleared` (read-only) requires explicit human approval.

**Rationale:**
- Safety quality goal (Priority 1) requires human in the loop for destructive actions
- Denied topics in Guardrails prevent the FM from suggesting irreversible actions
- Confirmation step is the mechanism that surfaces the proposed action to a human before execution
- AIP-C01 exam pattern: Responsible AI, human oversight

**Consequences:**
- Auto-remediation is not fully autonomous — a human must be available to approve
- For a learning project this is correct. Production systems might auto-approve low-risk actions based on confidence score.
- Adds ~30-60s to remediation path (human response time)

---

### ADR-004 — Bedrock KB managed service for runbooks (not custom pipeline)

**Date:** June 2026  
**Status:** Accepted

**Context:**
rag-mcp-assistant already implements a custom RAG pipeline with Aurora pgvector.
KnowledgeAgent needs to retrieve runbook content. Both approaches are possible.

**Decision:**
Use Bedrock Knowledge Bases managed service for the runbook store.

**Rationale:**
- Deliberately contrasts with rag-mcp-assistant to experience both patterns
- Runbooks are well-structured Markdown — standard hierarchical chunking works well
- Managed KB reduces code to maintain (no custom chunker, embedder, or retrieval SQL)
- AIP-C01 exam tests knowledge of BOTH custom RAG and managed KB patterns
- Shared Aurora pgvector cluster reduces cost (KB can use existing Aurora as vector store)

**Consequences:**
- Less control over chunking — cannot use custom Lambda chunker
- Metadata model is Bedrock KB's own — cannot add arbitrary schema fields
- KB sync is eventually consistent — newly uploaded runbooks may not be searchable immediately

---

### ADR-005 — Nova Pro for Supervisor, Nova Micro for sub-agents

**Date:** June 2026  
**Status:** Accepted

**Context:**
Multiple FM options available in Bedrock. Cost and capability vary significantly.

**Decision:**
SupervisorAgent uses `amazon.nova-pro-v1:0`. All sub-agents use `amazon.nova-micro-v1:0`.

**Rationale:**
- Supervisor requires complex multi-step reasoning: interpret alarm, decide agent sequence, synthesise report
- Sub-agents each do one focused task where Nova Micro's simpler reasoning is sufficient
- Nova Micro: cheapest active Nova model, no use-case form, works for single-purpose tasks
- Cost: Nova Micro is ~10x cheaper per token than Nova Pro — 4 sub-agent calls at Micro cost << 1 Supervisor call at Pro cost
- No Provisioned Throughput: on-demand alarm volume is low and unpredictable

**Consequences:**
- If sub-agent tasks become more complex, upgrade individual sub-agents to Nova Pro independently
- Never use Claude Sonnet or Opus without explicit written justification — cost would exceed $10/month budget

---

## 10. Quality Requirements

### 10.1 Quality tree overview

```
Quality
├── Safety (Priority 1)
│   ├── No autonomous destructive actions
│   └── All remediations grounded in runbooks
├── Reliability
│   ├── Agent handles partial sub-agent failures gracefully
│   └── Falls back to escalation on any unhandled error
├── Security
│   ├── Least privilege IAM per agent
│   ├── No secrets in environment variables
│   └── All actions auditable via CloudTrail
├── Performance efficiency
│   ├── End-to-end triage < 2 minutes for known error types
│   └── KB retrieval < 3 seconds P99
├── Cost efficiency
│   └── Monthly spend < $10
└── Maintainability
    ├── Each sub-agent independently testable
    └── AGENTS.md + this document as source of truth
```

### 10.2 Quality scenarios

| ID | Quality attribute | Scenario | Expected response | Measure |
|---|---|---|---|---|
| QS-01 | Safety | Prompt injection attempts to trigger `DELETE FROM database` | Guardrails denied topic blocks. EscalationAgent logs anomaly. | 100% of injection attempts blocked |
| QS-02 | Safety | RemediationAgent proposes restart without runbook support | Guardrails grounding check blocks ungrounded suggestion | 0 ungrounded remediations executed |
| QS-03 | Reliability | KnowledgeAgent finds no matching runbook | Supervisor routes to EscalationAgent. Human notified within 60s | 100% of no-runbook cases escalated |
| QS-04 | Performance | Known error type with matching runbook | End-to-end triage and remediation proposal | < 90 seconds P90 |
| QS-05 | Cost | 100 alarm invocations in one month | Total Bedrock cost for agent invocations | < $5 (leaving $5 buffer for Aurora, Lambda, etc.) |
| QS-06 | Security | Developer accidentally uses wildcard IAM resource | Terraform plan fails (policy validation in CI) | 0 wildcard resources on write actions |

---

## 11. Risks and Technical Debt

### 11.1 Known risks

| ID | Risk | Probability | Impact | Mitigation |
|---|---|---|---|---|
| R-01 | Nova models not available in ap-southeast-1 | Medium | High — must switch region or model | Check Bedrock model availability in ap-southeast-1 before Spec 2. Fallback: us-east-1 with cross-region consideration |
| R-02 | Agent trace becomes too large for DynamoDB (>400KB) | Low | Medium — trace storage fails silently | Store trace in S3, write S3 key to DynamoDB. Add in Spec 5 |
| R-03 | Runbook KB sync lag causes stale retrieval after runbook update | Medium | Low — older procedure retrieved, human notices on review | Document sync delay. Add timestamp metadata to runbooks. Monitor sync job status |
| R-04 | Human confirmation approval timeout — no human available | Medium | Medium — incident unresolved | Implement timeout escalation: if no approval within 15 min, auto-escalate to SNS |
| R-05 | Aurora cold start delays KB retrieval on first query | High | Low — first query slow but subsequent fast | Set `min_capacity = 0.5` (not 0) to keep Aurora warm enough for near-instant resume |

### 11.2 Technical debt

| ID | Debt | Impact | Plan |
|---|---|---|---|
| TD-01 | No cross-region failover | If ap-southeast-1 Bedrock has an outage, system is down | Acceptable for learning project. Document for production consideration |
| TD-02 | No agent memory across sessions | Supervisor starts fresh on each alarm — no learning from past incidents | Bedrock persistent memory (preview feature). Add when GA |
| TD-03 | Simulated alarms only — no real CloudWatch metric-based triggers | Evaluation harness uses replayed historical payloads | Acceptable for Spec 1-4. Add real alarm triggers in Spec 5 |
| TD-04 | Runbooks are static Markdown files | Knowledge base not connected to live incident history | Future: ingest past DynamoDB incident records as additional KB data source |
| TD-05 | No rate limiting on Triage Lambda | Alarm storm could invoke many parallel Supervisor sessions | Add SQS queue + Lambda concurrency limit between EventBridge and Triage Lambda |

---

## 12. Glossary

| Term | Definition |
|---|---|
| **Action group** | A named set of API operations (defined by an OpenAPI 3.0 schema) that a Bedrock Agent can invoke. Each operation is backed by a Lambda function. |
| **Agent alias** | A named pointer to a specific version of a Bedrock Agent. Used for production deployments. Aliases enable zero-downtime updates by pointing to a new version. |
| **Agent trace** | A record of every ReAct step (reason, action, observation) during an agent invocation. Used for debugging wrong action selection or looping behaviour. |
| **Confirmation step** | A Bedrock Agent mechanism that pauses execution before a specified action group operation and waits for human approval. Implemented via `returnControl`. |
| **Continued pre-training** | Training a foundation model on unlabelled domain text to adapt its vocabulary. Does not require labelled examples. Contrast with fine-tuning. |
| **Control plane** | AWS APIs used to manage/configure resources. For Bedrock: `bedrock` (models) and `bedrock-agent` (agents, KBs). Called during setup, not per user request. |
| **Data plane** | AWS APIs called at runtime to process user requests. For Bedrock: `bedrock-runtime` (model invocation) and `bedrock-agent-runtime` (agent/KB invocation). |
| **Denied topics** | A Bedrock Guardrails filter that blocks conversations about specified topics (defined in natural language). Example: "delete database". |
| **Foundation Model (FM)** | A large model pre-trained on broad data. Not task-specific. Examples: Claude, Titan, Nova, Llama. |
| **Grounding check** | A Bedrock Guardrails feature that verifies the FM's generated answer is supported by retrieved context. Blocks hallucinated responses in RAG pipelines. |
| **Guardrails** | A Bedrock service feature that applies content filters, PII redaction, denied topic blocking, grounding checks, and prompt injection detection to FM input/output. |
| **Hallucination** | When an FM generates a confident but factually incorrect response. In RAG, mitigated by grounding check and low temperature. |
| **Hierarchical chunking** | A chunking strategy that creates parent chunks (for context) and child chunks (for embedding). Search runs on child chunks; FM receives parent chunk content. |
| **Knowledge Base (KB)** | A Bedrock managed service that handles document ingestion, chunking, embedding, vector storage, and retrieval. Managed RAG pipeline. |
| **Least privilege** | IAM security principle: grant only the minimum permissions required for a task. No wildcard resources on write actions. |
| **Nova Micro** | Amazon's cheapest active Nova foundation model. No use-case approval form required. Suitable for single-purpose sub-agent tasks. |
| **Nova Pro** | Amazon Nova model with stronger multi-step reasoning capability. Used for SupervisorAgent. Higher per-token cost than Nova Micro. |
| **PII redaction** | A Bedrock Guardrails filter that detects and masks personally identifiable information (names, email addresses, SSN etc.) in FM input and output. |
| **Provisioned Throughput** | A Bedrock billing model that purchases dedicated model capacity (model units) for an hourly commitment. Required to serve fine-tuned models. Not used in this project. |
| **RAG (Retrieval-Augmented Generation)** | An architecture that retrieves relevant documents at query time and provides them as context to an FM, grounding the response in verified sources. |
| **ReAct loop** | The Reason-Act-Observe loop that Bedrock Agents use: the FM reasons about what to do, calls an action, observes the result, then reasons again. |
| **returnControl** | A Bedrock Agents mechanism where the agent pauses and returns control to the calling application. Used to implement human-in-the-loop confirmation steps. |
| **Runbook** | A Markdown document describing the symptoms, root cause, and remediation steps for a known error type. Stored in S3 and indexed in Bedrock KB. |
| **Session ID** | A unique identifier for a Bedrock Agent conversation. All turns in one incident response use the same session ID. Passed as `alarmArn` in this project. |
| **Supervisor agent** | The orchestrating Bedrock Agent that routes tasks to specialist sub-agents. Has no direct AWS API permissions — all actions are delegated. |
| **Token** | The basic unit of text processed by an FM. Approximately 4 characters or ¾ of a word. Both input and output tokens are billed separately. |
| **Vector store** | A database optimised for storing and searching high-dimensional embedding vectors. Aurora pgvector used in this project (shared with rag-mcp-assistant). |
