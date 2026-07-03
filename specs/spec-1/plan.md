# Plan — Spec 1: Alert Ingestion Skeleton

**Estimated time:** 1 weekend (4-6 hours)  
**AWS services touched:** CloudWatch, SNS, EventBridge, Lambda, DynamoDB, IAM  
**Real AWS required:** Yes — LocalStack does not support CloudWatch composite alarms
or EventBridge CloudWatch source rules reliably.

Work through these steps in order. Each step has a verification — do not
proceed to the next step until the verification passes.

---

## Step 1 — Terraform variables and provider

**Files:** `infra/variables.tf`, `infra/main.tf` (provider block only)

```hcl
# infra/variables.tf
variable "aws_region" {
  default = "ap-southeast-1"
}

variable "environment" {
  default = "dev"
}

variable "project_name" {
  default = "bedrock-incident-agent"
}

locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}
```

```hcl
# infra/main.tf — provider block
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
  default_tags {
    tags = local.common_tags
  }
}
```

**Verification:**
```bash
cd infra && terraform init && terraform validate
```
Expected: `Success! The configuration is valid.`

---

## Step 2 — DynamoDB table

**File:** `infra/main.tf`

```hcl
resource "aws_dynamodb_table" "incidents" {
  name         = "${var.project_name}-incidents"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "alarm_arn"
  range_key    = "timestamp"

  attribute {
    name = "alarm_arn"
    type = "S"
  }

  attribute {
    name = "timestamp"
    type = "S"
  }

  ttl {
    attribute_name = "expires_at"
    enabled        = true
  }

  tags = local.common_tags
}
```

**Verification:**
```bash
terraform plan   # should show 1 resource to add
terraform apply -target=aws_dynamodb_table.incidents
```
In AWS console → DynamoDB → Tables → confirm `bedrock-incident-agent-incidents`
exists with TTL enabled on `expires_at`.

---

## Step 3 — SNS topic + EventBridge rule

**File:** `infra/main.tf`

```hcl
resource "aws_sns_topic" "alarm_notifications" {
  name = "${var.project_name}-alarm-notifications"
  tags = local.common_tags
}

# EventBridge rule — CloudWatch alarm state changes only
# Source: aws.cloudwatch (NOT aws.sns)
# This uses the native CloudWatch → EventBridge integration
resource "aws_cloudwatch_event_rule" "alarm_to_triage" {
  name        = "${var.project_name}-alarm-to-triage"
  description = "Route CloudWatch alarm state changes to Triage Lambda"

  event_pattern = jsonencode({
    source      = ["aws.cloudwatch"]
    detail-type = ["CloudWatch Alarm State Change"]
    detail = {
      state = {
        value = ["ALARM"]
      }
    }
  })

  tags = local.common_tags
}

# EventBridge target — wired to Lambda (created in step 5)
# Add this AFTER the Lambda exists
# resource "aws_cloudwatch_event_target" "triage_lambda" { ... }
```

**Verification:**
```bash
terraform apply -target=aws_sns_topic.alarm_notifications \
                -target=aws_cloudwatch_event_rule.alarm_to_triage
```
In AWS console → EventBridge → Rules → confirm rule exists with
correct event pattern. Click "Test event pattern" with a sample payload.

---

## Step 4 — alarm_parser.py

**File:** `src/triage/alarm_parser.py`

This is pure Python with no AWS dependencies — write and test it first
before touching Lambda infrastructure.

```python
from dataclasses import dataclass, field
from datetime import datetime, timezone, timedelta
import json


SEVERITY_PREFIXES = ["CRITICAL", "HIGH", "MEDIUM", "LOW"]


@dataclass
class IncidentRecord:
    alarm_arn: str
    timestamp: str
    alarm_name: str
    alarm_state: str
    service_name: str
    severity: str
    status: str = "RECEIVED"
    raw_payload: str = ""
    expires_at: int = field(default_factory=lambda: int(
        (datetime.now(timezone.utc) + timedelta(days=90)).timestamp()
    ))


def parse_alarm_event(event: dict) -> IncidentRecord:
    """
    Parse a CloudWatch alarm state change event from EventBridge.

    Event shape (EventBridge CloudWatch Alarm State Change):
    {
        "source": "aws.cloudwatch",
        "detail-type": "CloudWatch Alarm State Change",
        "detail": {
            "alarmName": "CRITICAL-payment-service-high-error-rate",
            "state": {"value": "ALARM", "timestamp": "..."},
        },
        "resources": ["arn:aws:cloudwatch:...:alarm:..."]
    }
    """
    detail = event.get("detail", {})
    alarm_name = detail.get("alarmName", "unknown-alarm")
    alarm_state = detail.get("state", {}).get("value", "UNKNOWN")
    timestamp = detail.get("state", {}).get(
        "timestamp",
        datetime.now(timezone.utc).isoformat()
    )
    resources = event.get("resources", [])
    alarm_arn = resources[0] if resources else f"arn:unknown:{alarm_name}"

    severity = _extract_severity(alarm_name)
    service_name = _extract_service_name(alarm_name, detail)

    return IncidentRecord(
        alarm_arn=alarm_arn,
        timestamp=timestamp,
        alarm_name=alarm_name,
        alarm_state=alarm_state,
        service_name=service_name,
        severity=severity,
        raw_payload=json.dumps(event),
    )


def _extract_severity(alarm_name: str) -> str:
    """
    Extract severity from alarm name prefix convention.
    Format: {SEVERITY}-{service-name}-{description}
    Default: HIGH if no matching prefix found.
    """
    upper = alarm_name.upper()
    for prefix in SEVERITY_PREFIXES:
        if upper.startswith(f"{prefix}-"):
            return prefix
    return "HIGH"


def _extract_service_name(alarm_name: str, detail: dict) -> str:
    """
    Extract service name from:
    1. CloudWatch dimensions (ServiceName dimension)
    2. Alarm name convention (second segment after severity prefix)
    3. Fallback: unknown-service
    """
    # Try dimensions first
    metrics = detail.get("configuration", {}).get("metrics", [])
    for metric in metrics:
        dimensions = metric.get("metricStat", {}).get(
            "metric", {}
        ).get("dimensions", {})
        if "ServiceName" in dimensions:
            return dimensions["ServiceName"]

    # Try alarm name convention
    parts = alarm_name.split("-")
    if len(parts) >= 2 and parts[0].upper() in SEVERITY_PREFIXES:
        # e.g. CRITICAL-payment-service-... → payment-service
        # Take segments 1 and 2 joined (assumes two-word service names)
        if len(parts) >= 3:
            return f"{parts[1]}-{parts[2]}"
        return parts[1]

    return "unknown-service"
```

**Verification:**
```bash
python3 -c "
from src.triage.alarm_parser import parse_alarm_event
event = {
    'source': 'aws.cloudwatch',
    'detail-type': 'CloudWatch Alarm State Change',
    'detail': {
        'alarmName': 'CRITICAL-payment-service-high-error-rate',
        'state': {'value': 'ALARM', 'timestamp': '2026-06-01T10:23:45.123+0000'}
    },
    'resources': ['arn:aws:cloudwatch:ap-southeast-1:123456789012:alarm:CRITICAL-payment-service-high-error-rate']
}
record = parse_alarm_event(event)
print(record)
assert record.severity == 'CRITICAL'
assert record.service_name == 'payment-service'
assert record.alarm_state == 'ALARM'
print('OK')
"
```

---

## Step 5 — Unit tests

**File:** `tests/unit/test_alarm_parser.py`

```python
import pytest
from src.triage.alarm_parser import parse_alarm_event, IncidentRecord


def _make_event(alarm_name: str, state: str = "ALARM",
                resources: list = None) -> dict:
    resources = resources or [
        f"arn:aws:cloudwatch:ap-southeast-1:123456789012:alarm:{alarm_name}"
    ]
    return {
        "source": "aws.cloudwatch",
        "detail-type": "CloudWatch Alarm State Change",
        "detail": {
            "alarmName": alarm_name,
            "state": {
                "value": state,
                "timestamp": "2026-06-01T10:23:45.123+0000"
            },
            "configuration": {"metrics": []}
        },
        "resources": resources
    }


class TestSeverityExtraction:
    def test_critical_prefix(self):
        r = parse_alarm_event(_make_event("CRITICAL-payment-service-errors"))
        assert r.severity == "CRITICAL"

    def test_high_prefix(self):
        r = parse_alarm_event(_make_event("HIGH-auth-service-latency"))
        assert r.severity == "HIGH"

    def test_medium_prefix(self):
        r = parse_alarm_event(_make_event("MEDIUM-db-connections"))
        assert r.severity == "MEDIUM"

    def test_low_prefix(self):
        r = parse_alarm_event(_make_event("LOW-cache-miss-rate"))
        assert r.severity == "LOW"

    def test_no_prefix_defaults_to_high(self):
        r = parse_alarm_event(_make_event("payment-service-errors"))
        assert r.severity == "HIGH"

    def test_case_insensitive(self):
        r = parse_alarm_event(_make_event("critical-payment-service-errors"))
        assert r.severity == "CRITICAL"


class TestServiceNameExtraction:
    def test_two_part_service_name(self):
        r = parse_alarm_event(_make_event("CRITICAL-payment-service-errors"))
        assert r.service_name == "payment-service"

    def test_single_part_service_name(self):
        r = parse_alarm_event(_make_event("HIGH-database-errors"))
        assert r.service_name == "database-errors"

    def test_no_severity_prefix_fallback(self):
        r = parse_alarm_event(_make_event("some-random-alarm"))
        assert r.service_name == "unknown-service"


class TestIncidentRecord:
    def test_alarm_arn_from_resources(self):
        arn = "arn:aws:cloudwatch:ap-southeast-1:123456789012:alarm:CRITICAL-test"
        r = parse_alarm_event(_make_event("CRITICAL-test", resources=[arn]))
        assert r.alarm_arn == arn

    def test_default_status_is_received(self):
        r = parse_alarm_event(_make_event("HIGH-test-alarm"))
        assert r.status == "RECEIVED"

    def test_ttl_is_approximately_90_days(self):
        from datetime import datetime, timezone
        r = parse_alarm_event(_make_event("HIGH-test-alarm"))
        now = datetime.now(timezone.utc).timestamp()
        days_90 = 90 * 24 * 60 * 60
        assert abs(r.expires_at - (now + days_90)) < 60  # within 60 seconds

    def test_raw_payload_stored(self):
        event = _make_event("HIGH-test-alarm")
        r = parse_alarm_event(event)
        assert "aws.cloudwatch" in r.raw_payload

    def test_empty_resources_uses_fallback_arn(self):
        event = _make_event("HIGH-test-alarm", resources=[])
        r = parse_alarm_event(event)
        assert r.alarm_arn.startswith("arn:unknown:")
```

**Verification:**
```bash
pytest tests/unit/test_alarm_parser.py -v
```
Expected: all tests pass.

---

## Step 6 — Triage Lambda handler

**File:** `src/triage/handler.py`

```python
import json
import logging
import os
import time
import boto3
from alarm_parser import parse_alarm_event

logger = logging.getLogger()
logger.setLevel(logging.INFO)

dynamodb = boto3.resource("dynamodb")


def handler(event: dict, context) -> dict:
    start = time.time()
    table_name = os.environ["INCIDENTS_TABLE_NAME"]
    table = dynamodb.Table(table_name)

    try:
        record = parse_alarm_event(event)

        table.put_item(Item={
            "alarm_arn":    record.alarm_arn,
            "timestamp":    record.timestamp,
            "alarm_name":   record.alarm_name,
            "alarm_state":  record.alarm_state,
            "service_name": record.service_name,
            "severity":     record.severity,
            "status":       record.status,
            "raw_payload":  record.raw_payload,
            "expires_at":   record.expires_at,
        })

        logger.info(json.dumps({
            "level":        "INFO",
            "alarm_arn":    record.alarm_arn,
            "alarm_name":   record.alarm_name,
            "service_name": record.service_name,
            "severity":     record.severity,
            "status":       record.status,
            "duration_ms":  int((time.time() - start) * 1000),
        }))

        return {
            "statusCode": 200,
            "alarm_arn": record.alarm_arn,
            "session_id": record.alarm_arn,  # used by Bedrock agent in spec 2+
        }

    except Exception as e:
        logger.error(json.dumps({
            "level":   "ERROR",
            "error":   str(e),
            "event":   json.dumps(event)[:500],  # truncate for log safety
        }))
        raise
```

**Note on imports:** Lambda runs `handler.py` at the root of the zip package.
`alarm_parser` is imported without the `src.triage.` prefix inside the Lambda.
Unit tests run from repo root so use `from src.triage.alarm_parser import ...`.
Handle this with a `Makefile` or `scripts/package_lambda.sh` that zips
`src/triage/` contents flat.

---

## Step 7 — Lambda Terraform

**File:** `infra/lambdas.tf`

```hcl
data "archive_file" "triage" {
  type        = "zip"
  source_dir  = "${path.module}/../src/triage"
  output_path = "${path.module}/../build/triage.zip"
}

resource "aws_lambda_function" "triage" {
  function_name    = "${var.project_name}-triage"
  filename         = data.archive_file.triage.output_path
  source_code_hash = data.archive_file.triage.output_base64sha256
  handler          = "handler.handler"
  runtime          = "python3.12"
  timeout          = 30
  memory_size      = 512
  role             = aws_iam_role.triage_lambda.arn

  environment {
    variables = {
      INCIDENTS_TABLE_NAME = aws_dynamodb_table.incidents.name
    }
  }

  tags = local.common_tags
}

# IAM role — least privilege
resource "aws_iam_role" "triage_lambda" {
  name = "${var.project_name}-triage-lambda-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })

  tags = local.common_tags
}

resource "aws_iam_role_policy" "triage_lambda" {
  name = "${var.project_name}-triage-lambda-policy"
  role = aws_iam_role.triage_lambda.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        # CloudWatch Logs — Lambda writes logs here
        Effect = "Allow"
        Action = [
          "logs:CreateLogGroup",
          "logs:CreateLogStream",
          "logs:PutLogEvents"
        ]
        Resource = "arn:aws:logs:*:*:*"
      },
      {
        # DynamoDB — write incident records only
        Effect   = "Allow"
        Action   = ["dynamodb:PutItem"]
        Resource = aws_dynamodb_table.incidents.arn
      }
    ]
  })
}

# Allow EventBridge to invoke the Lambda
resource "aws_lambda_permission" "eventbridge_triage" {
  statement_id  = "AllowEventBridgeInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.triage.function_name
  principal     = "events.amazonaws.com"
  source_arn    = aws_cloudwatch_event_rule.alarm_to_triage.arn
}

# Wire EventBridge rule to Lambda target
resource "aws_cloudwatch_event_target" "triage_lambda" {
  rule      = aws_cloudwatch_event_rule.alarm_to_triage.name
  target_id = "TriageLambda"
  arn       = aws_lambda_function.triage.arn
}
```

**Verification:**
```bash
mkdir -p build
terraform apply
```
In AWS console → Lambda → `bedrock-incident-agent-triage` → confirm function exists.
Check Configuration → Environment variables → `INCIDENTS_TABLE_NAME` is set.
Check Permissions → Resource-based policy → EventBridge rule is listed.

---

## Step 8 — CloudWatch test alarm

Create a simple alarm to test the pipeline. Use a custom metric so you
can trigger it manually without waiting for a real service to fail.

```hcl
# infra/main.tf — add after existing resources

# Push a custom metric to trigger manually during testing
# aws cloudwatch put-metric-data --namespace BIA/Test \
#   --metric-name ErrorRate --value 100 --unit Percent

resource "aws_cloudwatch_metric_alarm" "test_child" {
  alarm_name          = "HIGH-payment-service-test-error-rate"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "ErrorRate"
  namespace           = "BIA/Test"
  period              = 60
  statistic           = "Maximum"
  threshold           = 50
  alarm_description   = "Test alarm for spec 1 — triggers on manual metric push"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alarm_notifications.arn]
  tags                = local.common_tags
}
```

**Verification:**
```bash
terraform apply -target=aws_cloudwatch_metric_alarm.test_child
```

---

## Step 9 — Integration test

**File:** `tests/integration/test_spec1.py`

```python
import os
import json
import time
import pytest
import boto3

SKIP_REASON = "Set RUN_AWS_INTEGRATION=1 to run against real AWS"
pytestmark = pytest.mark.skipif(
    os.environ.get("RUN_AWS_INTEGRATION") != "1",
    reason=SKIP_REASON
)

TABLE_NAME = os.environ.get(
    "INCIDENTS_TABLE_NAME",
    "bedrock-incident-agent-incidents"
)
ALARM_NAME = "HIGH-payment-service-test-error-rate"
NAMESPACE   = "BIA/Test"


def test_alarm_triggers_lambda_and_writes_dynamodb():
    cw = boto3.client("cloudwatch", region_name="ap-southeast-1")
    db = boto3.resource("dynamodb", region_name="ap-southeast-1")
    table = db.Table(TABLE_NAME)

    # Push metric above threshold to trigger alarm
    cw.put_metric_data(
        Namespace=NAMESPACE,
        MetricData=[{
            "MetricName": "ErrorRate",
            "Value": 100,
            "Unit": "Percent"
        }]
    )

    # Wait for alarm to fire and Lambda to process (up to 90 seconds)
    alarm_arn = None
    for _ in range(18):
        time.sleep(5)
        response = cw.describe_alarms(AlarmNames=[ALARM_NAME])
        alarms = response.get("MetricAlarms", [])
        if alarms and alarms[0]["StateValue"] == "ALARM":
            alarm_arn = alarms[0]["AlarmArn"]
            break

    assert alarm_arn, f"Alarm {ALARM_NAME} did not reach ALARM state within 90s"

    # Wait for Lambda to write to DynamoDB (up to 30 more seconds)
    item = None
    for _ in range(6):
        time.sleep(5)
        response = table.query(
            KeyConditionExpression="alarm_arn = :arn",
            ExpressionAttributeValues={":arn": alarm_arn},
            Limit=1,
            ScanIndexForward=False
        )
        if response.get("Items"):
            item = response["Items"][0]
            break

    assert item, f"No DynamoDB record found for alarm_arn={alarm_arn}"
    assert item["severity"] == "HIGH"
    assert item["service_name"] == "payment-service"
    assert item["status"] == "RECEIVED"
    assert item["alarm_state"] == "ALARM"
    assert "expires_at" in item
    assert int(item["expires_at"]) > int(time.time())

    # Reset alarm by pushing metric below threshold
    cw.put_metric_data(
        Namespace=NAMESPACE,
        MetricData=[{
            "MetricName": "ErrorRate",
            "Value": 0,
            "Unit": "Percent"
        }]
    )
```

**Verification:**
```bash
RUN_AWS_INTEGRATION=1 pytest tests/integration/test_spec1.py -v
```

---

## Step 10 — Final checks before merging

```bash
# Linting
ruff check src/

# Unit tests
pytest tests/unit/ -q

# Terraform
cd infra && terraform validate && terraform plan

# Integration (needs real AWS)
RUN_AWS_INTEGRATION=1 pytest tests/integration/test_spec1.py -v

# Update spec status
# Edit specs/spec-1/spec.md: Status: Done
```

Then open a PR from `spec-1/alert-ingestion-skeleton` into `main`.

---

## Outputs to expose for spec 2

Add to `infra/outputs.tf`:

```hcl
output "incidents_table_name" {
  value = aws_dynamodb_table.incidents.name
}

output "incidents_table_arn" {
  value = aws_dynamodb_table.incidents.arn
}

output "triage_lambda_arn" {
  value = aws_lambda_function.triage.arn
}

output "alarm_notification_topic_arn" {
  value = aws_sns_topic.alarm_notifications.arn
}

output "test_alarm_name" {
  value = aws_cloudwatch_metric_alarm.test_child.alarm_name
}
```

Spec 2 (DiagnosticsAgent) will read `incidents_table_arn` to add
`dynamodb:UpdateItem` permission to the agent role when updating
incident status from `RECEIVED` to `DIAGNOSING`.
