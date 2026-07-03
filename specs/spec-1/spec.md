# Spec 1 — Alert Ingestion Skeleton

**Status:** Planned  
**Branch:** `spec-1/alert-ingestion-skeleton`  
**AIP-C01 domain:** Domain 2 (Implementation & Integration), Domain 3 (Security)  
**arc42 sections touched:** 3 (Context), 5 (Building Blocks), 7 (Deployment)

---

## What

Build the alert ingestion path end-to-end without any Bedrock calls.

```
CloudWatch Alarm → SNS → EventBridge → Triage Lambda → DynamoDB
```

When a CloudWatch composite alarm fires, the Triage Lambda receives the
event payload, parses it into a structured incident record, and writes
it to DynamoDB. No agents, no Bedrock, no RAG — just the plumbing.

The Triage Lambda is the entry point for the entire system. Every subsequent
spec builds on top of it. Getting this right first means specs 2-5 have a
stable foundation to plug into.

---

## Why

### Foundation first
The Supervisor agent (spec 2+) needs something to invoke it. The Triage Lambda
is that something. Building it in isolation means it can be tested without
any Bedrock dependency — just EventBridge → Lambda → DynamoDB.

### Alarm parsing is non-trivial
CloudWatch alarm payloads via SNS → EventBridge are not straightforward.
The alarm state, affected resource ARN, service name, and severity must be
extracted from a nested JSON structure. Getting this wrong in spec 1 causes
silent failures in every subsequent spec.

### DynamoDB as incident log
DynamoDB is used throughout the project — EscalationAgent writes to it,
the evaluation harness reads from it. Establishing the table schema now
prevents breaking changes later.

### Exam relevance
- SNS → EventBridge → Lambda is a standard AWS event-driven architecture pattern
- DynamoDB TTL is a common cost-control exam scenario
- IAM least privilege for Lambda execution role is Domain 3 content

---

## Scope

### In scope

- CloudWatch composite alarm (simulated — one child alarm based on a custom metric)
- SNS topic as the alarm notification target
- EventBridge rule routing SNS alarm events to the Triage Lambda
- Triage Lambda (`src/triage/handler.py`):
  - Parse alarm payload
  - Extract: `alarm_arn`, `alarm_name`, `alarm_state`, `service_name`,
    `severity`, `timestamp`
  - Derive `session_id` = `alarm_arn` (used by Bedrock agent in later specs)
  - Write raw incident record to DynamoDB
  - Log structured JSON
- DynamoDB table `incidents`:
  - Partition key: `alarm_arn` (String)
  - Sort key: `timestamp` (String, ISO 8601)
  - TTL attribute: `expires_at` (Number, Unix timestamp, 90 days)
  - Billing: on-demand
- IAM execution role for Triage Lambda (least privilege)
- Unit tests for `alarm_parser.py` (mocked — no real AWS calls)
- Integration test triggering a real alarm and verifying DynamoDB write
  (gated by `RUN_AWS_INTEGRATION=1`)

### Out of scope

- Bedrock agent invocation (spec 2)
- Any remediation or escalation logic
- Real production CloudWatch alarms (simulated only)
- SNS email/SMS subscriptions (on-call notifications are spec 5)

---

## Data model

### DynamoDB — `incidents` table

| Attribute | Type | Description |
|---|---|---|
| `alarm_arn` | String (PK) | CloudWatch alarm ARN. Also used as Bedrock session ID |
| `timestamp` | String (SK) | ISO 8601 UTC. When the alarm fired |
| `alarm_name` | String | Human-readable alarm name |
| `alarm_state` | String | `ALARM`, `OK`, `INSUFFICIENT_DATA` |
| `service_name` | String | Extracted from alarm dimensions or name convention |
| `severity` | String | `CRITICAL`, `HIGH`, `MEDIUM`, `LOW` — derived from alarm name prefix |
| `status` | String | `RECEIVED`, `DIAGNOSING`, `REMEDIATING`, `ESCALATED`, `RESOLVED` |
| `raw_payload` | String | Full alarm payload JSON (for debugging) |
| `expires_at` | Number | Unix timestamp. Now + 90 days. TTL attribute |

### Severity derivation rule

Alarm name convention: `{SEVERITY}-{service-name}-{description}`

Examples:
- `CRITICAL-payment-service-high-error-rate` → severity = `CRITICAL`
- `HIGH-auth-service-latency` → severity = `HIGH`
- `MEDIUM-database-connection-pool` → severity = `MEDIUM`

If no prefix matches, default to `HIGH`.

### Service name extraction

1. From alarm name convention (prefix after severity)
2. From CloudWatch dimensions (`ServiceName` dimension if present)
3. Fallback: `unknown-service`

---

## Alarm payload format

CloudWatch alarm via SNS → EventBridge delivers this structure
to the Lambda event:

```json
{
  "version": "0",
  "source": "aws.cloudwatch",
  "detail-type": "CloudWatch Alarm State Change",
  "detail": {
    "alarmName": "CRITICAL-payment-service-high-error-rate",
    "state": {
      "value": "ALARM",
      "timestamp": "2026-06-01T10:23:45.123+0000"
    },
    "previousState": {
      "value": "OK"
    },
    "configuration": {
      "description": "Error rate exceeded 5% for 2 consecutive periods",
      "metrics": []
    }
  },
  "resources": [
    "arn:aws:cloudwatch:ap-southeast-1:123456789012:alarm:CRITICAL-payment-service-high-error-rate"
  ]
}
```

Note: This is the EventBridge format, NOT the raw SNS format.
The EventBridge rule transforms the SNS notification into this structure.
See plan.md step 3 for the EventBridge rule configuration.

---

## File structure after spec 1

```
bedrock-incident-agent/
├── infra/
│   ├── main.tf          # SNS topic, EventBridge rule, DynamoDB table
│   ├── lambdas.tf       # Triage Lambda, IAM role, Lambda permission
│   ├── variables.tf     # environment, aws_region, project_name
│   └── outputs.tf       # incidents_table_name, triage_lambda_arn
├── src/
│   └── triage/
│       ├── handler.py       # Lambda entry point
│       └── alarm_parser.py  # Parse alarm payload → IncidentRecord dataclass
├── tests/
│   └── unit/
│       └── test_alarm_parser.py
└── specs/
    └── spec-1/
        ├── spec.md   ← this file
        └── plan.md
```

---

## Acceptance criteria

- [ ] Pushing a custom CloudWatch metric above threshold fires the alarm
- [ ] SNS receives the notification
- [ ] EventBridge routes it to the Triage Lambda
- [ ] Lambda parses the payload without error
- [ ] DynamoDB `incidents` table contains a record with correct fields
- [ ] TTL attribute `expires_at` is set to approximately 90 days from now
- [ ] Lambda logs structured JSON to CloudWatch Logs
- [ ] Unit tests pass: `pytest tests/unit/test_alarm_parser.py -v`
- [ ] Integration test passes: `RUN_AWS_INTEGRATION=1 pytest tests/integration/test_spec1.py -v`
- [ ] `terraform validate` passes
- [ ] `ruff check src/` passes

---

## Known gotchas (pre-researched)

1. **EventBridge SNS source format** — EventBridge wraps the SNS notification.
   The alarm payload is in `event["detail"]`, not `event["Records"][0]["Sns"]["Message"]`.
   Do not use the raw SNS Lambda trigger format.

2. **DynamoDB TTL must be a Number** — `expires_at` must be stored as a
   DynamoDB Number type (Unix timestamp integer), not a String.
   `dynamodb:PutItem` with a String TTL value silently fails to expire items.

3. **CloudWatch composite alarms require child alarms to exist first** —
   Create the child metric alarm in Terraform before the composite alarm.
   Terraform `depends_on` is required or the plan errors.

4. **EventBridge rule source for CloudWatch alarms** — use
   `source = ["aws.cloudwatch"]` and
   `detail-type = ["CloudWatch Alarm State Change"]` in the event pattern.
   Not `"aws.sns"` — the event comes from CloudWatch via EventBridge directly
   when using the CloudWatch → EventBridge native integration.

5. **Lambda execution role needs `dynamodb:PutItem` explicitly** —
   `dynamodb:UpdateItem` is a separate permission. If you add update logic
   later, add it explicitly. Do not use `dynamodb:*`.
