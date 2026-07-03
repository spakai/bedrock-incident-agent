# AGENTS.md — bedrock-incident-agent

This file governs how AI coding agents (Claude Code, GitHub Copilot, Cursor)
should work in this repository. It is the machine-readable companion to
`docs/arc42.md`, which is the authoritative architecture document.

When in doubt, read `docs/arc42.md` first. This file is a summary of rules
derived from that document.

---

## Project purpose

Multi-agent incident response system on Amazon Bedrock.
A Supervisor agent orchestrates DiagnosticsAgent, KnowledgeAgent,
RemediationAgent, and EscalationAgent to triage CloudWatch alarms
and either autonomously remediate or escalate to a human with a
structured incident report.

**Primary goal:** AIP-C01 exam preparation. Every architectural decision
must be explainable in terms of an exam domain. See `docs/arc42.md`
section 9 (ADRs) for rationale behind each decision.

**Secondary goal:** Portfolio-grade project demonstrating real multi-agent
patterns — not toy examples.

---

## Architecture rules

### Agent design

- Supervisor agent NEVER calls AWS APIs directly. It only invokes
  sub-agents via the InvokeSubAgent action group.
- Each sub-agent has exactly ONE action group scoped to its domain.
- Action group OpenAPI operation descriptions MUST be at least 20 words,
  specific, and unambiguous. The agent uses descriptions — not names —
  to decide which operation to call. Vague descriptions cause wrong
  action selection.
- Agent aliases must always be used for invocation. Never invoke DRAFT
  version in production code or integration tests.
- Every agent must have `idle_session_ttl_in_seconds = 600` in Terraform.
- Session ID passed to `invoke_agent()` must equal the alarm ARN for
  traceability.

### IAM (strictly enforced — never relax without ADR)

- One IAM role per agent. Never share a role between two agents.
- DiagnosticsAgent: READ ONLY.
  Allowed: `cloudwatch:GetMetricData`, `logs:StartQuery`,
  `logs:GetQueryResults`, `xray:BatchGetTraces`.
  No write permissions of any kind.
- RemediationAgent: `ssm:SendCommand` scoped to tag condition only.
  ```json
  "Condition": {
    "StringEquals": {
      "ssm:resourceTag/ManagedBy": "incident-agent"
    }
  }
  ```
  No EC2 terminate. No RDS delete. No IAM modification. No wildcard resources
  on write actions.
- EscalationAgent: `sns:Publish` on on-call topic ARN only.
  `dynamodb:PutItem` and `dynamodb:GetItem` on incidents table ARN only.
- KnowledgeAgent: `bedrock:Retrieve` and `bedrock:RetrieveAndGenerate`
  on the runbook KB ARN only.
- Supervisor: `bedrock:InvokeAgent` on the four sub-agent alias ARNs only.
  No direct AWS service permissions.
- Never use `AdministratorAccess`, `PowerUserAccess`, or any AWS managed
  policy as an agent execution role.

### Guardrails

- Guardrails are applied to SupervisorAgent ONLY. Sub-agents rely on
  scoped IAM roles for safety — not Guardrails. See ADR-002.
- Grounding check MUST be enabled on the Supervisor. All remediation
  suggestions must be supported by retrieved runbook context.
- Denied topics on Supervisor: "delete database", "terminate instance",
  "remove IAM role", "drop table". These require human intervention,
  not autonomous action.
- PII redaction on Supervisor: names and email addresses redacted from
  all outputs before storage in DynamoDB.
- Content filters on Supervisor: violence set to HIGH.

### Human-in-the-loop

- Agent confirmation step is ENABLED on the RemediationActions action group.
- Every operation except `verifyAlarmCleared` requires explicit human
  approval before execution. See ADR-003.
- `returnControl` is the mechanism — do not work around it.

---

## Cost rules (hard limits — never exceed without explicit justification)

- FM selection:
  - SupervisorAgent: `amazon.nova-pro-v1:0` only.
  - All sub-agents: `amazon.nova-micro-v1:0` only.
  - Do NOT suggest Claude Sonnet, Claude Opus, or Nova Premier without
    a written ADR explaining why Nova Micro/Pro are insufficient.
- No Provisioned Throughput. This project uses on-demand billing only.
  Alarm volume is unpredictable and low — PT break-even will not be reached.
- No OpenSearch Serverless. Aurora pgvector is the vector store,
  shared with rag-mcp-assistant.
- Aurora Serverless v2: `min_capacity = 0.5`, `max_capacity = 4`.
  Never set min_capacity to 0 (cold start risk) or above 1 without justification.
- AWS Budget hard limit: $10/month.
  Cost Anomaly Detection alert at $8.
- Agent session TTL: 600 seconds. No persistent sessions accumulating cost.

---

## Development rules

### Terraform

- All infrastructure lives in `infra/`. No manual console changes ever.
  If a resource was created in the console, import it into Terraform before
  making further changes.
- Agent and alias are separate Terraform resources. Alias must point to a
  named version (not DRAFT) in any non-local environment.
- IAM roles are defined in `infra/iam.tf`. One resource block per agent.
- Tag every resource:
  ```hcl
  tags = {
    Project     = "bedrock-incident-agent"
    Environment = var.environment  # "dev" or "prod"
    ManagedBy   = "terraform"
  }
  ```
- The `ManagedBy = "incident-agent"` tag on EC2/SSM targets is a separate
  application tag used as an IAM condition. Do not confuse with the
  Terraform management tag above.

### Python

- boto3 clients are created in `src/shared/bedrock_client.py`.
  Never instantiate boto3 clients inline in handler.py files.
- All Lambda action group handlers must validate `apiPath` and `httpMethod`
  from the Bedrock agent event before processing.
- All Lambda action group handlers must return exactly this format:
  ```python
  {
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
  Bedrock rejects any other format silently — the agent will loop or fail.
- Structured JSON logging in all Lambda handlers:
  ```python
  logger.info(json.dumps({
      "level": "INFO",
      "alarm_arn": alarm_arn,
      "session_id": session_id,
      "agent": "supervisor",
      "action": "invoke_diagnostics",
      "duration_ms": elapsed
  }))
  ```
- Unit tests must mock all boto3 calls. No real AWS calls in unit tests.
- Integration tests are gated by `RUN_AWS_INTEGRATION=1` environment variable.
- Use `ruff` for linting. Run `ruff check src/` before committing.

### OpenAPI schemas

- Schema files live at `src/agents/{agent_name}/openapi_schema.json`.
- Every operation MUST have a `description` field of at least 20 words.
  The agent uses descriptions to decide what to call — quality here
  directly affects agent behaviour.
- Every parameter MUST include a `description` field and an `example` value.
- Document the response schema so the agent knows what to expect back.
- Operation names should be specific: `queryLogsForErrorPattern` not `query`.

### Lambda resource policy

Every Lambda action group handler needs a resource-based policy allowing
Bedrock to invoke it:

```python
# In Terraform:
resource "aws_lambda_permission" "allow_bedrock_{agent}" {
  statement_id  = "AllowBedrockInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.{agent}_ag.function_name
  principal     = "bedrock.amazonaws.com"
  source_arn    = aws_bedrockagent_agent.{agent}.agent_arn
}
```

Missing this = agent cannot invoke the action group. Silent failure.

---

## Runbook format (docs/runbooks/)

Each runbook MUST follow this structure. Bedrock KB uses hierarchical
chunking at H2 boundaries — inconsistent structure degrades retrieval quality.

```markdown
# {Service Name} Runbook

## Error: {ErrorType}
**Symptoms:** List observable symptoms
**Root cause:** Explain the typical root cause
**Remediation steps:**
1. Step one
2. Step two
**Escalation criteria:** When to stop and escalate to human
**Estimated resolution time:** X minutes

## Error: {AnotherErrorType}
...
```

One error type per H2 section. Never combine two error types in one section.

---

## Spec workflow

Each feature lives in `specs/spec-{N}/`:
- `spec.md` — what to build and why (links to ADRs where relevant)
- `plan.md` — step-by-step implementation with verification steps

Branch naming: `spec-{N}/{short-description}`
Commit format: `spec-{N}: {what changed}`

Do not write code without a spec. Do not merge to main without
updating the relevant arc42 sections if architecture changed.

---

## Definition of done (per spec)

- [ ] All unit tests pass (`pytest tests/unit/ -q`)
- [ ] Linting passes (`ruff check src/`)
- [ ] Terraform validates (`terraform validate`)
- [ ] Integration tests pass if `RUN_AWS_INTEGRATION=1` (`pytest tests/integration/ -q`)
- [ ] `docs/arc42.md` updated if any architectural decision changed
- [ ] New ADR added to `docs/arc42.md` section 9 if a significant decision was made
- [ ] `specs/spec-{N}/spec.md` status updated to Done
