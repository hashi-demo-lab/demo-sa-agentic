# Consumer Design: 001-consumer-serverless

**Branch**: feat/001-consumer-serverless
**Date**: 2026-03-23
**Status**: Approved
**Provider**: aws ~> 5.0
**Terraform**: >= 1.14
**HCP Terraform Org**: hashi-demos-apj

---

## Table of Contents

1. [Purpose & Requirements](#1-purpose--requirements)
2. [Module Selection & Architecture](#2-module-selection--architecture)
3. [Module Wiring](#3-module-wiring)
4. [Security Controls](#4-security-controls)
5. [Implementation Checklist](#5-implementation-checklist)
6. [Open Questions](#6-open-questions)

---

## 1. Purpose & Requirements

This deployment provisions a development-focused serverless application foundation in `ap-southeast-2` for a service that needs an HTTPS API entry point, stateless request handling, a key-value data store, private object storage for static assets, and baseline operational visibility. It exists to give the service a low-cost sandbox deployment path in HCP Terraform while preserving secure defaults, least-privilege access, and clear module-to-module composition boundaries.

**Scope boundary**: This design excludes custom VPC creation, bespoke raw AWS resources, CDN, WAF, custom domain configuration, cross-workspace dependencies, and any workaround that bypasses private registry modules. It also excludes publishing a new private API Gateway module; that prerequisite is deferred separately.

### Requirements

**Functional requirements** -- what the deployment must provision:

- Provision one Lambda-based application runtime that can serve as the request handler for the service.
- Provision one API endpoint path for Lambda integration so the service can be invoked over HTTPS.
- Provision one DynamoDB table for application state with a stable table identifier available to the runtime.
- Provision one private S3 bucket for static assets with a stable bucket name available to the runtime.
- Provision CloudWatch log collection for the runtime and at least two CloudWatch alarms covering Lambda errors and Lambda duration.
- Provision an execution identity for the runtime that grants only the S3, DynamoDB, and logging permissions required by this deployment.
- Use the existing default VPC context for environment awareness and do not create a new VPC; the default runtime posture must avoid unnecessary VPC attachment unless a private-only dependency later requires it.
- Bind the deployment to the HCP Terraform workspace `sandbox_consumer_serverlessdemo-sa-agentic` in organization `hashi-demos-apj` using remote execution.

**Non-functional requirements** -- constraints like compliance, performance, availability, cost:

- Compose the deployment only from private Terraform registry modules and approved glue resources; do not use raw AWS resources.
- Keep the deployment in `ap-southeast-2`.
- Optimize for minimal development cost through on-demand/serverless defaults, small runtime sizing, short log retention, and avoidance of unnecessary NAT or VPC endpoint costs.
- Enable encryption at rest where supported, block S3 public access by default, keep CloudWatch logging enabled, and prefer HCP Terraform dynamic credentials over static keys.
- Apply consistent default tags that include `ManagedBy`, `Environment`, `Project`, and `Owner`.
- Keep the design implementable as a consumer root module using standard Terraform files, remote HCP Terraform state, and direct output-to-input wiring.

---

## 2. Module Selection & Architecture

### Architectural Decisions

**Private-module-only serverless composition**: Compose the deployment from private registry modules for IAM, DynamoDB, S3, Lambda, and CloudWatch alarms.
*Rationale*: `research-private-modules.md` verified published private modules and concrete versions for `iam`, `dynamodb-table`, `s3-bucket`, `lambda`, and `cloudwatch`, which satisfies the constitution's module-first rule while keeping the consumer implementable without raw AWS resources. Using dedicated IAM submodules also matches the resolved requirement for explicit least-privilege role/policy composition.
*Rejected*: Letting the Lambda module create its own role and policies, or using raw `aws_*` resources as glue, because both weaken the explicit least-privilege boundary and violate the preferred private-module-first composition model.

**Default VPC as discovered context, not default Lambda attachment**: Discover the existing default VPC during implementation, but keep Lambda outside the VPC unless a later private-only dependency requires attachment.
*Rationale*: `research-networking-integration.md` and `research-private-modules.md` both conclude that always attaching Lambda to default public subnets adds ENI and egress complexity, and can introduce NAT or endpoint cost without improving API Gateway, S3, DynamoDB, or CloudWatch integration for this development workload. This is the simplest secure default that still honours the requirement to use the existing default VPC context.
*Rejected*: Always attaching Lambda to the default VPC, because that conflicts with minimal-cost goals and creates avoidable outbound networking requirements; creating a custom VPC, because it is explicitly out of scope.

**Minimal-cost development defaults with explicit security toggles**: Use pay-per-request DynamoDB, a private S3 bucket, ARM64 Lambda sizing, short log retention, and no alarm notification fan-out by default.
*Rationale*: `research-private-modules.md` recommends `billing_mode = "PAY_PER_REQUEST"`, small Lambda sizing, short log retention, and an SNS-free baseline alarm posture as the lowest-cost development setup, while also noting that DynamoDB encryption and S3 TLS/SSE settings should be explicitly enabled because those modules do not enforce every desired security setting by default.
*Rejected*: Provisioned DynamoDB capacity, larger runtime sizes, longer retention, or extra notification infrastructure, because they increase cost without a stated requirement.

**Remote HCP Terraform execution with dynamic credentials**: Bind the consumer root to `hashi-demos-apj` / `sandbox` / `sandbox_consumer_serverlessdemo-sa-agentic` and rely on HCP Terraform remote execution plus AWS dynamic provider credentials.
*Rationale*: `research-workspace-deployment.md` identifies remote execution with `cloud {}` configuration and `TFC_AWS_PROVIDER_AUTH`/run-role variables as the correct workspace pattern for this consumer, and the constitution requires HCP Terraform state management and dynamic credentials.
*Rejected*: Local execution, VCS-first workspace control, or static AWS access keys, because they either reduce workspace-variable support or violate the preferred authentication model.

**API Gateway integration reserved behind a private-module prerequisite**: Design the runtime interface and Lambda permissions so a private API Gateway module can be wired in cleanly once it is published or discovered.
*Rationale*: The feature requires API Gateway integration, but `research-private-modules.md` found no discoverable private `hashi-demos-apj` API Gateway module. `research-module-wiring.md` still confirms the expected contract shape: Lambda exposes an invoke ARN and the API module must return an execution ARN for scoped invoke permissions. Capturing that contract now keeps the design implementable for every available component and makes the remaining blocker explicit.
*Rejected*: Using a public registry API Gateway module or raw API Gateway resources, because both violate the private-registry-only constraint.

### Module Inventory

| Module | Registry Source | Version | Purpose | Conditional | Key Inputs | Key Outputs |
|--------|-----------------|---------|---------|-------------|------------|-------------|
| iam_policy | app.terraform.io/hashi-demos-apj/iam/aws//modules/iam-policy | ~> 6.2 | Least-privilege managed policy for Lambda access to the application table, asset bucket, and logs; selected because `research-private-modules.md` verified version `6.2.3` and an `arn` output for downstream attachment. | always | policy name/path, policy JSON built from DynamoDB and S3 ARNs | `arn` |
| iam_role | app.terraform.io/hashi-demos-apj/iam/aws//modules/iam-role | ~> 6.2 | Dedicated Lambda execution role with an explicit trust policy and attached managed policy ARNs; selected because `research-private-modules.md` verified version `6.2.3` and an `arn` output consumed by Lambda. | always | role name, Lambda trust policy, `policies` map keyed to managed policy ARNs | `arn`, `name` |
| dynamodb_table | app.terraform.io/hashi-demos-apj/dynamodb-table/aws | ~> 5.2 | Application state table; selected because `research-private-modules.md` verified version `5.2.0`, `dynamodb_table_arn`, and `dynamodb_table_id`, and `research-private-modules.md` recommends pay-per-request for low-cost development. | always | table name, `hash_key`, `attributes`, `billing_mode`, `server_side_encryption_enabled`, `point_in_time_recovery_enabled`, tags | `dynamodb_table_arn`, `dynamodb_table_id` |
| s3_assets_bucket | app.terraform.io/hashi-demos-apj/s3-bucket/aws | ~> 6.0 | Private S3 bucket for static assets; selected because `research-private-modules.md` verified version `6.0.0`, `s3_bucket_name`, `s3_bucket_arn`, and secure public-access-block controls. | always | bucket name/prefix, SSE configuration, TLS enforcement flags, tags | `s3_bucket_name`, `s3_bucket_arn` |
| lambda_function | app.terraform.io/hashi-demos-apj/lambda/aws | ~> 8.1 | Lambda runtime, deployment package wiring, invoke permissions, and log group; selected because `research-private-modules.md` verified version `8.1.2` and the outputs required for alarms and future API wiring. | always | function name, runtime, handler, source path, environment variables, `create_role = false`, `lambda_role`, `allowed_triggers`, `architectures`, `cloudwatch_logs_retention_in_days` | `lambda_function_name`, `lambda_function_arn`, `lambda_function_invoke_arn`, `lambda_cloudwatch_log_group_name` |
| private_api_gateway | app.terraform.io/hashi-demos-apj/<api-gateway-module>/aws | ~> 1.0 | Reserved private API Gateway module slot for the required HTTPS entry point; `research-private-modules.md` and `research-module-wiring.md` confirm the expected Lambda/API contract but did not discover the exact published private module name or version, so implementation must substitute the approved private source before apply. | deferred until module is published or identified | Lambda integration URI, route/stage configuration, access logging settings, tags | `api_execution_arn`, `stage_invoke_url` |
| lambda_error_alarm | app.terraform.io/hashi-demos-apj/cloudwatch/aws//modules/metric-alarm | ~> 5.7 | CloudWatch alarm for Lambda error count; selected because `research-private-modules.md` verified version `5.7.2` and the metric-alarm module is the lowest-cost alarming path. | always | alarm name, namespace, metric name, comparison operator, threshold, dimensions | `cloudwatch_metric_alarm_arn`, `cloudwatch_metric_alarm_id` |
| lambda_duration_alarm | app.terraform.io/hashi-demos-apj/cloudwatch/aws//modules/metric-alarm | ~> 5.7 | CloudWatch alarm for Lambda duration; selected because `research-private-modules.md` verified version `5.7.2` and the same submodule can monitor duration without extra infrastructure. | always | alarm name, namespace, metric name, comparison operator, threshold, dimensions | `cloudwatch_metric_alarm_arn`, `cloudwatch_metric_alarm_id` |

### Glue Resources

| Resource Type | Logical Name | Purpose | Depends On |
|---------------|--------------|---------|------------|
| random_id | bucket_suffix | Provide a deterministic random suffix for globally unique S3 bucket naming, as recommended by `research-private-modules.md`. | -- |

### Workspace Configuration

| Setting | Value | Notes |
|---------|-------|-------|
| Organization | `hashi-demos-apj` | HCP Terraform organization from the resolved requirement and `research-workspace-deployment.md` |
| Project | `sandbox` | Development project placement recommended by `research-workspace-deployment.md` |
| Workspace | `sandbox_consumer_serverlessdemo-sa-agentic` | Exact workspace name from the resolved requirement |
| Execution Mode | `Remote` | Required for workspace variable support and dynamic credentials |
| Terraform Version | `>= 1.14` | Matches the constitution and workspace research |
| Variable Sets | Common platform metadata (`Environment`, `Project`, `Owner`) plus workspace environment variables for `TFC_AWS_PROVIDER_AUTH`, `TFC_AWS_RUN_ROLE_ARN`, and region | Exact variable-set names are workspace-managed; the design fixes their contents |
| VCS Connection | Optional / none required initially | `research-workspace-deployment.md` recommends CLI-driven remote runs for this sandbox workflow |

---

## 3. Module Wiring

### Wiring Diagram

```text
module.dynamodb_table.dynamodb_table_arn   ──→ module.iam_policy.policy_json
module.s3_assets_bucket.s3_bucket_arn      ──→ module.iam_policy.policy_json
module.iam_policy.arn                      ──→ module.iam_role.policies["app"]
module.iam_role.arn                        ──→ module.lambda_function.lambda_role
module.dynamodb_table.dynamodb_table_id    ──→ module.lambda_function.environment_variables["TABLE_NAME"]
module.s3_assets_bucket.s3_bucket_name     ──→ module.lambda_function.environment_variables["ASSETS_BUCKET_NAME"]
module.lambda_function.lambda_function_name ─→ module.lambda_error_alarm.dimensions["FunctionName"]
module.lambda_function.lambda_function_name ─→ module.lambda_duration_alarm.dimensions["FunctionName"]
[DEFERRED] module.lambda_function.lambda_function_invoke_arn ──→ private API Gateway integration URI
[DEFERRED] private API Gateway execution ARN                  ──→ module.lambda_function.allowed_triggers["apigateway"].source_arn
```

### Wiring Table

| Source Module | Output | Target Module | Input | Type | Transformation |
|--------------|--------|--------------|-------|------|----------------|
| dynamodb_table | `dynamodb_table_arn` | iam_policy | `policy_json` | `string` | Insert into the generated IAM policy document as the table ARN and `"${table_arn}/index/*"` for index scope. |
| s3_assets_bucket | `s3_bucket_arn` | iam_policy | `policy_json` | `string` | Insert into the generated IAM policy document as the bucket ARN and `"${bucket_arn}/*"` for object scope. |
| iam_policy | `arn` | iam_role | `policies["app"]` | `string` | Direct map assignment to the role module's policy attachment map. |
| iam_role | `arn` | lambda_function | `lambda_role` | `string` | Direct; paired with `create_role = false`. |
| dynamodb_table | `dynamodb_table_id` | lambda_function | `environment_variables["TABLE_NAME"]` | `string` | Merge into a local map with user-supplied environment variables. |
| s3_assets_bucket | `s3_bucket_name` | lambda_function | `environment_variables["ASSETS_BUCKET_NAME"]` | `string` | Merge into the same local environment map. |
| lambda_function | `lambda_function_name` | lambda_error_alarm | `dimensions.FunctionName` | `string` | Direct. |
| lambda_function | `lambda_function_name` | lambda_duration_alarm | `dimensions.FunctionName` | `string` | Direct. |
| lambda_function | `lambda_function_invoke_arn` | `[DEFERRED] private_api_gateway` | `integration_uri` | `string` | Direct once a private API Gateway module is published or discovered. |
| `[DEFERRED] private_api_gateway` | `api_execution_arn` | lambda_function | `allowed_triggers["apigateway"].source_arn` | `string` | Append `/*/*` for stage-and-route coverage. |

**Default VPC discovery note**: The implementation should use AWS data sources in `data.tf` to discover the existing default VPC and its default subnet/security-group context. These lookups are not module-to-module wiring, so they are not listed above. If `var.enable_vpc_lambda` is `false`, the Lambda module receives `null` for VPC inputs. If it is `true`, the implementation passes discovered subnet IDs directly to `vpc_subnet_ids` and wraps the discovered security group ID in a single-item list for `vpc_security_group_ids`.

### Provider Configuration

```hcl
provider "aws" {
  region = var.aws_region

  default_tags {
    tags = merge(var.additional_tags, {
      ManagedBy   = "terraform"
      Environment = var.environment
      Project     = var.project_name
      Owner       = var.owner
    })
  }

  # Dynamic credentials are supplied by the HCP Terraform workspace:
  # TFC_AWS_PROVIDER_AUTH=true
  # TFC_AWS_RUN_ROLE_ARN=arn:aws:iam::<account-id>:role/<hcp-terraform-run-role>
}
```

### Variables

| Variable | Type | Required | Default | Validation | Sensitive | Description |
|----------|------|----------|---------|------------|-----------|-------------|
| `aws_region` | `string` | No | `"ap-southeast-2"` | Must equal `ap-southeast-2`. | No | AWS region for all provider and module operations. |
| `environment` | `string` | No | `"development"` | Must equal `development` for this sandbox consumer. | No | Environment tag and naming discriminator. |
| `project_name` | `string` | No | `"consumer-serverlessdemo"` | Must be 3-32 lowercase characters, digits, or hyphens. | No | Base project name used for tags and resource naming locals. |
| `owner` | `string` | Yes | -- | Must be a non-empty string. | No | Human or team owner used for mandatory tagging. |
| `lambda_source_path` | `string` | Yes | -- | Must be a non-empty relative or absolute path. | No | Path to the Lambda source directory or deployment package input expected by the private Lambda module. |
| `lambda_runtime` | `string` | Yes | -- | Must be a non-empty AWS Lambda runtime identifier. | No | Runtime for the application function. |
| `lambda_handler` | `string` | Yes | -- | Must contain at least one `.` separator. | No | Lambda handler entry point. |
| `lambda_memory_size` | `number` | No | `128` | Must be between `128` and `10240`. | No | Memory allocation for the function; defaults to the lowest practical dev cost. |
| `lambda_timeout_seconds` | `number` | No | `10` | Must be between `1` and `29` to remain API Gateway compatible. | No | Function timeout in seconds. |
| `lambda_log_retention_days` | `number` | No | `7` | Must be one of `7`, `14`, or `30`. | No | CloudWatch log retention for the Lambda log group. |
| `lambda_environment_variables` | `map(string)` | No | `{}` | -- | No | Additional application environment variables merged with storage identifiers. |
| `enable_vpc_lambda` | `bool` | No | `false` | May only be set to `true` when a documented private-only dependency requires VPC attachment. | No | Opt-in switch for default-VPC Lambda attachment. |
| `dynamodb_hash_key` | `string` | No | `"id"` | Must be a non-empty attribute name. | No | Partition key name for the application table. |
| `dynamodb_point_in_time_recovery_enabled` | `bool` | No | `false` | -- | No | Optional resilience toggle kept off by default to minimize development cost. |
| `additional_tags` | `map(string)` | No | `{}` | Keys must not override `ManagedBy`, `Environment`, `Project`, or `Owner`. | No | Extra non-sensitive tags merged with mandatory provider default tags. |

### Outputs

| Output | Type | Source | Description |
|--------|------|--------|-------------|
| `lambda_function_name` | `string` | `module.lambda_function.lambda_function_name` | Name of the deployed Lambda function. |
| `lambda_function_arn` | `string` | `module.lambda_function.lambda_function_arn` | ARN of the deployed Lambda function. |
| `dynamodb_table_name` | `string` | `module.dynamodb_table.dynamodb_table_id` | Application DynamoDB table name/identifier. |
| `s3_bucket_name` | `string` | `module.s3_assets_bucket.s3_bucket_name` | Private S3 bucket name for static assets. |
| `lambda_log_group_name` | `string` | `module.lambda_function.lambda_cloudwatch_log_group_name` | CloudWatch log group name for the Lambda runtime. |
| `lambda_error_alarm_arn` | `string` | `module.lambda_error_alarm.cloudwatch_metric_alarm_arn` | ARN of the Lambda errors alarm. |
| `lambda_duration_alarm_arn` | `string` | `module.lambda_duration_alarm.cloudwatch_metric_alarm_arn` | ARN of the Lambda duration alarm. |
| `api_invoke_url` | `string` | `[DEFERRED] private_api_gateway.stage_invoke_url` | HTTPS invoke URL to expose once the required private API Gateway module is available. |

---

## 4. Security Controls

| Control | Enforcement | Module Config | Reference |
|---------|-------------|---------------|-----------|
| Encryption at rest | DynamoDB server-side encryption is explicitly enabled, S3 default encryption is explicitly configured, and Lambda logs remain in CloudWatch with provider-managed encryption. | `module.dynamodb_table: server_side_encryption_enabled = true`; `module.s3_assets_bucket: server_side_encryption_configuration = { ... }`; `module.lambda_function: cloudwatch log group enabled by module default` | AWS Well-Architected Security Pillar - protect data at rest; CIS AWS Foundations Benchmark - S3 bucket default encryption guidance |
| Encryption in transit | S3 denies insecure transport and requires modern TLS; Lambda/API invocation remains HTTPS-only once the private API Gateway module is available; DynamoDB and CloudWatch use AWS service TLS endpoints. | `module.s3_assets_bucket: attach_deny_insecure_transport_policy = true, attach_require_latest_tls_policy = true`; `module.lambda_function: allowed_triggers["apigateway"]` scoped to the API execution ARN when available | AWS Well-Architected Security Pillar - protect data in transit; CIS AWS Foundations Benchmark - S3 bucket policy should deny HTTP requests |
| Public access | The asset bucket stays private with public access blocks, Lambda Function URL remains disabled by default, and no website/CDN/custom-domain features are introduced. | `module.s3_assets_bucket: block_public_acls = true, block_public_policy = true`; `module.lambda_function: Function URL left at secure default`; `[DEFERRED] private API module must keep a standard regional HTTPS endpoint only` | CIS AWS Foundations Benchmark - S3 Block Public Access; AWS Well-Architected Security Pillar - network and edge protection |
| IAM least privilege | A dedicated IAM policy scopes access to the exact DynamoDB table ARN and S3 bucket/object ARNs, a dedicated IAM role is trusted only for Lambda, and workspace authentication uses short-lived dynamic credentials. | `module.iam_policy: statements limited to module.dynamodb_table.dynamodb_table_arn and module.s3_assets_bucket.s3_bucket_arn`; `module.iam_role: Lambda trust policy only`; `module.lambda_function: create_role = false` | AWS Well-Architected Security Pillar - implement least privilege and short-lived credentials |
| Logging | Lambda logging is enabled by the Lambda module, and two CloudWatch metric alarms monitor runtime failures and latency pressure. API access logging is required once the deferred private API Gateway module is available. | `module.lambda_function: cloudwatch_logs_retention_in_days = var.lambda_log_retention_days`; `module.lambda_error_alarm` and `module.lambda_duration_alarm` target `FunctionName = module.lambda_function.lambda_function_name`; `[DEFERRED] private API module must enable access logs` | AWS Well-Architected Security Pillar - enable traceability |
| Tagging | Provider `default_tags` enforces the mandatory metadata set across all modules, with only additive non-sensitive tags allowed from input. | `provider.aws.default_tags` with `ManagedBy`, `Environment`, `Project`, `Owner`; module `tags` inputs merge `var.additional_tags` without overriding mandatory keys | AWS Well-Architected Operational Excellence and Cost Optimization guidance for governance tagging |

No security-weakening overrides are planned in this design.

---

## 5. Implementation Checklist

- [ ] **A: Workspace and provider scaffold** -- Create `versions.tf`, `backend.tf`, `providers.tf`, and `variables.tf` with Terraform/HCP Terraform constraints, the `cloud {}` workspace binding, AWS provider configuration, default tags, and all input variables from this design.
- [ ] **B: Discovery and naming foundations** -- Create `locals.tf`, `data.tf`, and `terraform.auto.tfvars.example` for naming, merged environment maps, IAM policy document assembly, and default VPC discovery data sources.
- [ ] **C: Data, storage, and IAM composition** -- Create `main.tf` with `random_id.bucket_suffix`, `module.dynamodb_table`, `module.s3_assets_bucket`, `module.iam_policy`, and `module.iam_role` wired exactly as defined in the wiring table.
- [ ] **D: Compute, monitoring, and outputs composition** -- Create `serverless.tf` and `outputs.tf` with `module.lambda_function`, `module.lambda_error_alarm`, `module.lambda_duration_alarm`, all exported outputs, and the reserved API integration interface for the deferred private API Gateway module.
- [ ] **E: Consumer documentation and validation polish** -- Create `README.md` describing remote workspace usage, required variables, the deferred API Gateway prerequisite, and the expected validation flow (`terraform fmt`, `terraform validate`, `tflint`, security scan, remote plan/apply).

---

## 6. Open Questions

- [DEFERRED] A private API Gateway module for organization `hashi-demos-apj` was not discoverable in the on-disk research inputs. Implementation should stop short of full API integration until a private module is published or an approved existing private source is identified. The reserved interface in this design assumes the module will accept a Lambda integration URI and return an `api_execution_arn` plus `stage_invoke_url`.

---
