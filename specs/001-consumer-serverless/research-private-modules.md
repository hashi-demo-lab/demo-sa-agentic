## Research: Private registry module selection for an AWS serverless consumer deployment

### Decision

Use the existing private modules `app.terraform.io/hashi-demos-apj/lambda/aws`, `dynamodb-table/aws`, `s3-bucket/aws`, `cloudwatch/aws//modules/metric-alarm`, and `iam/aws//modules/iam-role` + `iam/aws//modules/iam-policy` as the recommended core set, but treat **API Gateway as a current delivery blocker** because no `hashi-demos-apj` private API Gateway module was discoverable in the HCP Terraform registry.

### Modules Identified

- **Primary Module**: `app.terraform.io/hashi-demos-apj/lambda/aws` v8.1.2
  - **Purpose**: Creates the Lambda function, packaging/deployment wiring, Lambda permissions, optional execution role, and the function log group.
  - **Key Inputs**: `function_name`, `handler`, `runtime`, `source_path` or `local_existing_package`, `environment_variables`, `create_role`, `lambda_role`, `allowed_triggers`, `cloudwatch_logs_retention_in_days`, `cloudwatch_logs_log_group_class`, optional `vpc_subnet_ids`, optional `vpc_security_group_ids`.
  - **Key Outputs consumed downstream (actual HCL types)**:
    - `lambda_function_name` — `string`
    - `lambda_function_arn` — `string`
    - `lambda_function_invoke_arn` — `string`
    - `lambda_cloudwatch_log_group_name` — `string`
    - `lambda_cloudwatch_log_group_arn` — `string`
    - `lambda_role_arn` — `string`
    - `s3_object` — `object({ bucket = string, key = string, version_id = string|null })`
  - **Secure Defaults**: log group creation is built in; Lambda Function URL is off by default; current-version trigger permissions are enabled by default. Least-privilege IAM is possible, but if explicit IAM modules are required this module should be configured with `create_role = false`.

- **Supporting Modules**:
  - `app.terraform.io/hashi-demos-apj/iam/aws//modules/iam-policy` v6.2.3 — dedicated least-privilege policy module for Lambda access to DynamoDB table ARN, S3 bucket ARN/prefix, and CloudWatch Logs.
    - **Cross-module outputs (actual HCL types)**:
      - `arn` — `string`
      - `name` — `string`
      - `policy` — `string`
  - `app.terraform.io/hashi-demos-apj/iam/aws//modules/iam-role` v6.2.3 — dedicated execution role module with explicit trust policy and attached policy ARNs.
    - **Cross-module outputs (actual HCL types)**:
      - `arn` — `string`
      - `name` — `string`
      - `unique_id` — `string`
  - `app.terraform.io/hashi-demos-apj/dynamodb-table/aws` v5.2.0 — application data table.
    - **Key Inputs**: `name`, `hash_key`, `attributes`, `billing_mode`, `server_side_encryption_enabled`, `point_in_time_recovery_enabled`, `ttl_enabled`, `deletion_protection_enabled`, `tags`.
    - **Cross-module outputs (actual HCL types)**:
      - `dynamodb_table_arn` — `string`
      - `dynamodb_table_id` — `string`
      - `dynamodb_table_stream_arn` — `string|null`
    - **Secure Defaults**: `billing_mode = "PAY_PER_REQUEST"` is cost-friendly for development. **Important**: encryption at rest and PITR are **not** enabled by default in this module, so they must be set explicitly to satisfy the secure-default requirement.
  - `app.terraform.io/hashi-demos-apj/s3-bucket/aws` v6.0.0 — static asset bucket.
    - **Key Inputs**: `bucket` or `bucket_prefix`, `force_destroy`, `versioning`, `server_side_encryption_configuration`, `attach_deny_insecure_transport_policy`, `attach_require_latest_tls_policy`, `block_public_acls`, `block_public_policy`, `tags`.
    - **Cross-module outputs (actual HCL types)**:
      - `s3_bucket_name` — `string`
      - `s3_bucket_arn` — `string`
      - `s3_bucket_bucket_regional_domain_name` — `string`
      - `aws_s3_bucket_versioning_status` — `string|null`
    - **Secure Defaults**: `block_public_acls = true` and `block_public_policy = true` default to private/public-access-blocked posture. **Important**: TLS-enforcement policies and SSE configuration are available but not automatically enabled by default, so they should be set explicitly.
  - `app.terraform.io/hashi-demos-apj/cloudwatch/aws//modules/metric-alarm` v5.7.2 — low-cost metric alarms for Lambda `Errors`, `Duration`, or DynamoDB/S3 metrics.
    - **Key Inputs**: `alarm_name`, `comparison_operator`, `evaluation_periods`, `namespace`, `metric_name`, `statistic`, `threshold`, `dimensions`, optional `alarm_actions`.
    - **Cross-module outputs (actual HCL types)**:
      - `cloudwatch_metric_alarm_arn` — `string`
      - `cloudwatch_metric_alarm_id` — `string`
  - `app.terraform.io/hashi-demos-apj/cloudwatch/aws//modules/log-group` v5.7.2 — optional separate log group when logs should be managed outside the Lambda module.
    - **Key Inputs**: `name`, `retention_in_days`, `log_group_class`, `kms_key_id`, `tags`.
    - **Cross-module outputs (actual HCL types)**:
      - `cloudwatch_log_group_name` — `string`
      - `cloudwatch_log_group_arn` — `string`
  - `app.terraform.io/hashi-demos-apj/sns/aws` v7.0.0 — optional only if alarm notifications are required; not necessary for basic alarm creation.

- **Unavailable / Uncertain Private Modules**:
  - No discoverable private `hashi-demos-apj` API Gateway module was found via registry search or likely-name version lookups (`apigateway-v2`, `api-gateway`, `apigatewayv2`, `api-gateway-v2` all returned 404 from the HCP Terraform registry API).
  - The Lambda module supports **Lambda permission wiring for API Gateway** via `allowed_triggers`, but it does **not** replace an API Gateway provisioning module.

- **Glue Resources Needed**:
  - `random_id` or `random_string` — recommended for globally unique S3 bucket naming.
  - No raw AWS resources are required for the recommended core set.
  - AWS **data sources** (not resources) are still needed for environment discovery if the design must reference the existing default VPC, e.g. `aws_vpc` and `aws_subnets`.

- **Wiring Considerations**:
  - `module.lambda_policy.arn -> module.lambda_role.policies["app"]`
  - `module.lambda_role.arn -> module.lambda.lambda_role` with `module.lambda.create_role = false`
  - `module.dynamodb_table.dynamodb_table_arn -> IAM policy statement resources`
  - `module.s3_assets.s3_bucket_arn -> IAM policy statement resources`
  - `module.lambda.lambda_function_name -> module.lambda_error_alarm.dimensions.FunctionName`
  - `module.lambda.lambda_cloudwatch_log_group_name -> optional external log metric filters / log-group references`
  - **Public-registry pattern reference for the missing API Gateway module**: the standard HTTP API pattern is `Lambda ARN/invoke ARN -> API integration URI`, and `API execution ARN -> Lambda allowed_triggers[*].source_arn`. This confirms the Lambda module is compatible with an API Gateway module, but the private module itself was not found.
  - **Default VPC constraint**: the Lambda module accepts `vpc_subnet_ids` and `vpc_security_group_ids` as `list(string)`, so type-wise it can consume default VPC subnet/SG IDs. However, attaching Lambda to the default VPC in this design is risky because a Lambda ENI in default subnets still needs NAT or VPC endpoints for outbound access to S3/DynamoDB. No private API Gateway or VPC-endpoint module was researched as available in-scope, so the safest minimal-cost interpretation is to discover the default VPC via data sources but avoid VPC-attaching the function unless a specific network requirement exists.

### Recommended Module Set

Use this set for the consumer design:

1. `app.terraform.io/hashi-demos-apj/iam/aws//modules/iam-policy` `~> 6.2`
2. `app.terraform.io/hashi-demos-apj/iam/aws//modules/iam-role` `~> 6.2`
3. `app.terraform.io/hashi-demos-apj/dynamodb-table/aws` `~> 5.2`
4. `app.terraform.io/hashi-demos-apj/s3-bucket/aws` `~> 6.0`
5. `app.terraform.io/hashi-demos-apj/lambda/aws` `~> 8.1`
6. `app.terraform.io/hashi-demos-apj/cloudwatch/aws//modules/metric-alarm` `~> 5.7`
7. Optional: `app.terraform.io/hashi-demos-apj/cloudwatch/aws//modules/log-group` `~> 5.7`
8. Optional: `app.terraform.io/hashi-demos-apj/sns/aws` `~> 7.0` for alarm notifications

Recommended secure/minimal-cost configuration choices on top of those modules:

- Lambda: `architectures = ["arm64"]`, `memory_size = 128`, short `timeout`, `cloudwatch_logs_retention_in_days = 7` or `14`, `cloudwatch_logs_log_group_class = "INFREQUENT_ACCESS"`, `create_role = false`.
- DynamoDB: `billing_mode = "PAY_PER_REQUEST"`, `server_side_encryption_enabled = true`, `point_in_time_recovery_enabled = true` if security wins over marginal dev cost, otherwise explicitly document if disabled for dev cost.
- S3: keep bucket private, explicitly enable SSE, explicitly enable `attach_deny_insecure_transport_policy = true` and `attach_require_latest_tls_policy = true`, avoid public website hosting.
- CloudWatch alarms: at minimum, one Lambda `Errors` alarm and one Lambda `Duration` alarm using `dimensions = { FunctionName = module.lambda.lambda_function_name }`.

### Rationale

Private registry evidence confirms the required serverless building blocks already exist in `hashi-demos-apj` for Lambda, DynamoDB, S3, CloudWatch, IAM, and optional SNS. The version endpoints returned concrete published versions: Lambda `8.1.2`, DynamoDB Table `5.2.0`, S3 Bucket `6.0.0`, CloudWatch `5.7.2`, IAM `6.2.3`, and SNS `7.0.0`. The Lambda module exposes the exact outputs needed for downstream alarming and IAM wiring, and explicitly supports API Gateway-style invocation permissions through `allowed_triggers`. The IAM submodules allow a cleaner least-privilege split than relying on the Lambda module's built-in role creation, which better matches the requirement for dedicated IAM role/policy modules.

The main gap is API Gateway. Registry search in `hashi-demos-apj` did not surface a private API Gateway module, and direct version lookups for the most likely names all returned 404. Public module patterns (not usable directly here, but useful as architecture evidence) show that a normal HTTP API module would consume a Lambda ARN/invoke ARN and expose an execution ARN for Lambda permission wiring. That matches the private Lambda module's interface, so the design is technically composable, but the required private API Gateway module is currently undiscovered.

A second important finding is that the default VPC requirement is not automatically benign for Lambda. While the Lambda module can accept default VPC subnet and security group IDs, VPC-attaching a Lambda function to default subnets can break outbound access to S3 and DynamoDB unless NAT or VPC endpoints are also present. Given the minimal-cost goal and lack of a researched private API Gateway/VPC-endpoint module, the safest recommendation is to keep Lambda outside the VPC unless a concrete private-network dependency exists, while still discovering the default VPC through data sources if the consumer design must record that environment constraint.

### Alternatives Considered

| Alternative | Why Not |
|-------------|---------|
| Let `app.terraform.io/hashi-demos-apj/lambda/aws` create its own role and policies | Works technically, but does not meet the requirement to use dedicated IAM role/policy modules with explicit least-privilege separation. |
| Use a public API Gateway module such as `terraform-aws-modules/apigateway-v2/aws` | Rejected by the consumer constraint: compose only from private registry modules. |
| Attach Lambda to the default VPC by default | Conflicts with minimal-cost/serverless simplicity and may break outbound access to S3/DynamoDB without NAT or VPC endpoints. |
| Use S3 static website/public bucket settings for assets | Rejected because the requirement assumes S3 private by default and secure defaults without prompting. |
| Treat CloudWatch root module as a single monolith | The published `cloudwatch` module is more useful here through targeted submodules (`metric-alarm`, optional `log-group`) than through the root module. |

### Unavoidable Uncertainty

- I could verify that the private registry contains the modules listed above and confirm their published versions, but I could **not** verify a private API Gateway module because no matching module was discoverable.
- The GitHub source repositories were used to verify variable/output interfaces and output shapes. Those interfaces are highly likely to match the published private modules, but I did not download the exact packaged source bundle for each published version from the registry.
- The requirement "must use existing default VPC always" is underspecified for a Lambda + API Gateway + DynamoDB + S3 architecture. If it means "Lambda must run inside the default VPC," additional private networking modules may be required and were not discoverable in this research scope.

### Sources

- HCP Terraform private registry API:
  - `https://app.terraform.io/api/registry/v1/modules/hashi-demos-apj/lambda/aws/versions`
  - `https://app.terraform.io/api/registry/v1/modules/hashi-demos-apj/dynamodb-table/aws/versions`
  - `https://app.terraform.io/api/registry/v1/modules/hashi-demos-apj/s3-bucket/aws/versions`
  - `https://app.terraform.io/api/registry/v1/modules/hashi-demos-apj/cloudwatch/aws/versions`
  - `https://app.terraform.io/api/registry/v1/modules/hashi-demos-apj/iam/aws/versions`
  - `https://app.terraform.io/api/registry/v1/modules/hashi-demos-apj/sns/aws/versions`
- HCP Terraform registry search checks for missing API Gateway module:
  - Search queries for `api`, `gateway`, `apigateway`, `serverless`
  - Direct version checks for `apigateway-v2`, `api-gateway`, `apigatewayv2`, `api-gateway-v2`
- Source repositories backing the private modules:
  - `https://github.com/hashi-demo-lab/terraform-aws-lambda`
  - `https://github.com/hashi-demo-lab/terraform-aws-dynamodb-table`
  - `https://github.com/hashi-demo-lab/terraform-aws-s3-bucket`
  - `https://github.com/hashi-demo-lab/terraform-aws-cloudwatch`
  - `https://github.com/hashi-demo-lab/terraform-aws-iam`
  - `https://github.com/hashi-demo-lab/terraform-aws-sns`
- Public-registry pattern reference used only for wiring validation:
  - `https://github.com/terraform-aws-modules/terraform-aws-apigateway-v2`
