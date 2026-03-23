## Research: Module wiring and composition patterns for the planned AWS serverless consumer deployment

### Decision
Use a private-registry composition centered on a default-VPC context module, DynamoDB module, S3 module, Lambda module, API Gateway v2 module, and an optional observability module; wire data-store outputs into Lambda IAM/environment inputs first, wire the Lambda **static ARN** into API Gateway routes, then wire API execution ARN back into Lambda permissions to avoid a dependency cycle.

### Modules Identified

- **Primary Module**: `app.terraform.io/<org>/lambda/aws` vTBD
  - **Purpose**: Provision the application Lambda function, execution role/policies, log group, and API invoke permissions.
  - **Key Inputs**: `function_name`, `runtime`, `handler`, `source_path` or package reference, `environment_variables`, `policy_statements`, `allowed_triggers`, optional `vpc_subnet_ids`, optional `vpc_security_group_ids`.
  - **Key Outputs**: `lambda_function_arn` (`string`), `lambda_function_arn_static` (`string`), `lambda_function_name` (`string`), `lambda_cloudwatch_log_group_name` (`string`), `lambda_cloudwatch_log_group_arn` (`string`), `lambda_role_arn` (`string`).
  - **Secure Defaults**: Module-level IAM generation, CloudWatch logs support, optional X-Ray tracing, and explicit trigger scoping through `allowed_triggers`.
- **Supporting Modules**:
  - `app.terraform.io/<org>/apigateway-v2/aws` vTBD — HTTP API frontend; consumes Lambda ARN for route integrations and emits execution ARN for Lambda permissions.
  - `app.terraform.io/<org>/dynamodb-table/aws` vTBD — application state store; emits table name/ID and ARN for Lambda environment and IAM policy scoping.
  - `app.terraform.io/<org>/s3-bucket/aws` vTBD — application bucket and/or dedicated artifact bucket; emits bucket name/ID and ARN for Lambda environment and IAM policy scoping.
  - `app.terraform.io/<org>/default-vpc-context/aws` vTBD — discovers and exports the existing default VPC and its subnet/security-group context instead of creating new networking.
  - `app.terraform.io/<org>/observability/aws` vTBD — optional alarms/dashboard/log-retention composition fed from Lambda/API outputs.
- **Glue Resources Needed**: No raw AWS resources should be required for core composition. Use `locals {}` for route maps, environment maps, IAM resource lists, and optional VPC toggles. Use `terraform_data` only if an internal packaging step needs explicit ordering outside the Lambda module.
- **Wiring Considerations**:
  - Prefer the Lambda module's built-in IAM/policy inputs for least-friction composition unless the private registry exposes a dedicated IAM-role module with a `role_arn` output.
  - Reuse the default VPC through a discovery/context module, but keep Lambda **out of the VPC by default** for dev/minimal-cost unless a concrete dependency requires VPC attachment.
  - If Lambda permissions are created inside the Lambda module and API routes consume the Lambda ARN, use `lambda_function_arn_static` for the API integration to break the API↔Lambda cycle.
  - Keep artifact storage separate from application object storage if the Lambda module uses `store_on_s3`; do not mix deployment packages with user/application data unless the private module contract explicitly supports safe partitioning.

### Verified Output Types Used Cross-Module

The private registry catalog was not available in the repository snapshot, so exact internal module names/versions could not be verified here. The direct wiring below is based on the public module contracts most private wrappers usually mirror. These output shapes were verified from upstream module HCL and should be matched by the internal modules you select.

| Output | Verified HCL Type | Evidence | Intended Consumer |
|---|---|---|---|
| `lambda_function_arn` | `string` | Lambda `outputs.tf` returns `try(..., "")` | API route integration URI, observability |
| `lambda_function_arn_static` | `string` | Lambda `outputs.tf` builds a string literal ARN specifically to avoid cycle errors | API route integration URI |
| `lambda_function_name` | `string` | Lambda `outputs.tf` returns function name string | Observability/alarm targeting |
| `lambda_cloudwatch_log_group_name` | `string` | Lambda `outputs.tf` returns local log group name | Observability/log aggregation |
| `lambda_role_arn` | `string` | Lambda `outputs.tf` returns IAM role ARN | Optional downstream IAM/observability wiring |
| `api_execution_arn` | `string` | API Gateway `outputs.tf` returns execution ARN prefix | Lambda `allowed_triggers[*].source_arn` |
| `api_id` | `string` | API Gateway `outputs.tf` returns API identifier | Observability/alarm dimensions |
| `stage_invoke_url` | `string` | API Gateway `outputs.tf` returns invoke URL | Consumer outputs / smoke tests |
| `stage_access_logs_cloudwatch_log_group_name` | `string` | API Gateway `outputs.tf` returns log group name | Observability/log aggregation |
| `dynamodb_table_arn` | `string` | DynamoDB `outputs.tf` returns ARN string | Lambda IAM policy resources |
| `dynamodb_table_id` | `string` | DynamoDB `outputs.tf` returns table ID/name string | Lambda environment variable |
| `dynamodb_table_stream_arn` | `string` | DynamoDB `outputs.tf` returns stream ARN string | Optional event source wiring |
| `s3_bucket_id` | `string` | S3 `outputs.tf` returns bucket name/id string | Lambda environment variable, artifact storage |
| `s3_bucket_arn` | `string` | S3 `outputs.tf` returns bucket ARN string | Lambda IAM policy resources |
| `default_vpc_id` | `string` | Required contract for a default-VPC context wrapper | Optional VPC-aware module inputs |
| `default_subnet_ids` | `list(string)` | Required contract for a default-VPC context wrapper | Lambda `vpc_subnet_ids` if VPC-enabled |
| `default_security_group_id` | `string` | Required contract for a default-VPC context wrapper | Lambda `vpc_security_group_ids` via single-item list |

### Output-to-Input Connections

| Source Module | Output | Type | Target Module | Input | Transformation / Notes |
|---|---|---|---|---|---|
| `module.default_vpc` | `default_subnet_ids` | `list(string)` | `module.lambda` | `vpc_subnet_ids` | Direct only when `local.enable_vpc_lambda = true`; otherwise pass `null`. |
| `module.default_vpc` | `default_security_group_id` | `string` | `module.lambda` | `vpc_security_group_ids` | Wrap as `[module.default_vpc.default_security_group_id]` because Lambda expects `list(string)`. |
| `module.dynamodb` | `dynamodb_table_id` | `string` | `module.lambda` | `environment_variables["TABLE_NAME"]` | Build through `local.lambda_environment = merge(... )`. |
| `module.dynamodb` | `dynamodb_table_arn` | `string` | `module.lambda` | `policy_statements.dynamodb.resources` | Convert to `[table_arn, "${table_arn}/index/*"]` for table + GSI access. |
| `module.s3` | `s3_bucket_id` | `string` | `module.lambda` | `environment_variables["BUCKET_NAME"]` | Direct string injection via locals map. |
| `module.s3` | `s3_bucket_id` | `string` | `module.lambda` | `s3_bucket` | Only if the Lambda module stores build artifacts on S3. Prefer a dedicated artifact bucket. |
| `module.s3` | `s3_bucket_arn` | `string` | `module.lambda` | `policy_statements.s3.resources` | Convert to `[bucket_arn, "${bucket_arn}/*"]` for bucket + object scope. |
| `module.lambda` | `lambda_function_arn_static` | `string` | `module.api` | `routes[*].integration.uri` | Preferred over `lambda_function_arn` when the Lambda module also consumes `api_execution_arn` for permissions, because it breaks the cycle. |
| `module.api` | `api_execution_arn` | `string` | `module.lambda` | `allowed_triggers.AllowExecutionFromAPIGateway.source_arn` | Use `"${module.api.api_execution_arn}/*/*"` for HTTP API route/stage coverage. |
| `module.lambda` | `lambda_function_name` | `string` | `module.observability` | `lambda_function_names` or equivalent | Usually wrap as `[module.lambda.lambda_function_name]`. |
| `module.lambda` | `lambda_cloudwatch_log_group_name` | `string` | `module.observability` | `log_group_names` or equivalent | Usually wrap as single-item list. |
| `module.api` | `api_id` | `string` | `module.observability` | `api_ids` / metric dimensions | Use directly, or build a dimensions map in locals. |
| `module.api` | `stage_access_logs_cloudwatch_log_group_name` | `string` | `module.observability` | `log_group_names` or equivalent | Include alongside Lambda log group name for a complete minimal dashboard/alarm set. |

### Useful Locals / Transformations

```hcl
locals {
  name_prefix = "${var.project_name}-${var.environment}"

  enable_vpc_lambda = false

  lambda_environment = merge(var.extra_environment_variables, {
    TABLE_NAME  = module.dynamodb.dynamodb_table_id
    BUCKET_NAME = module.s3.s3_bucket_id
  })

  lambda_policy_statements = {
    dynamodb_rw = {
      effect    = "Allow"
      actions   = ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:UpdateItem", "dynamodb:DeleteItem", "dynamodb:Query", "dynamodb:Scan"]
      resources = [
        module.dynamodb.dynamodb_table_arn,
        "${module.dynamodb.dynamodb_table_arn}/index/*",
      ]
    }
    s3_rw = {
      effect    = "Allow"
      actions   = ["s3:GetObject", "s3:PutObject", "s3:DeleteObject", "s3:ListBucket"]
      resources = [
        module.s3.s3_bucket_arn,
        "${module.s3.s3_bucket_arn}/*",
      ]
    }
  }

  api_routes = {
    "ANY /" = {
      integration = {
        uri                    = module.lambda.lambda_function_arn_static
        payload_format_version = "2.0"
        timeout_milliseconds   = 12000
      }
    }
  }

  api_source_arn = "${module.api.api_execution_arn}/*/*"

  lambda_vpc_subnet_ids = local.enable_vpc_lambda ? module.default_vpc.default_subnet_ids : null
  lambda_vpc_security_group_ids = local.enable_vpc_lambda ? [module.default_vpc.default_security_group_id] : null
}
```

### Dependency Ordering

1. **Default VPC context**, **DynamoDB**, and **S3** can be planned first because they do not require application outputs.
2. **Lambda** comes next because it consumes DynamoDB/S3 outputs for environment variables and IAM policy scoping.
3. **API Gateway** comes after Lambda because route integrations need the Lambda ARN.
4. **Lambda invoke permissions** depend on **API Gateway** execution ARN. If the private Lambda module manages permissions internally, feed it `api_execution_arn` and use the Lambda static ARN in API routes to avoid a cycle.
5. **Observability** comes last because it consumes Lambda/API outputs only.

### Composition Pitfalls

- **API↔Lambda cycle**: Using `module.lambda.lambda_function_arn` in API routes and `module.api.api_execution_arn` in Lambda `allowed_triggers` creates a dependency cycle. Prefer `lambda_function_arn_static` for the API integration URI.
- **Default VPC + Lambda cost trap**: Default VPC subnets are typically public subnets, but Lambda ENIs do not receive public IPs. If you attach Lambda to those subnets and still need internet egress, you will need NAT, which conflicts with minimal-cost defaults. The safest dev default is `enable_vpc_lambda = false` unless a private dependency forces VPC attachment.
- **Artifact bucket vs app bucket**: If the Lambda module supports `store_on_s3`, do not automatically reuse the application data bucket. Mixing deployment packages and app objects complicates lifecycle and permissions.
- **Broad IAM resources**: Policy statements should target exact ARNs from DynamoDB/S3 outputs. Do not widen to `*`; use `[bucket_arn, "${bucket_arn}/*"]` and `[table_arn, "${table_arn}/index/*"]`.
- **Observability shape drift**: Private observability modules often want lists of names/ARNs even when Lambda/API emit single strings. Normalize with single-item lists in locals.
- **Overusing `depends_on`**: Prefer explicit output-to-input flow. Only add `depends_on` if an internal module has a packaging side effect not expressed through values.

### Rationale

This composition preserves the consumer constitution's module-first rule while keeping the wiring simple and explicit. Public serverless module patterns show the stable contracts that internal private wrappers usually preserve: Lambda accepts `environment_variables`, `allowed_triggers`, optional VPC inputs, and policy statements; API Gateway accepts a `routes` map with Lambda integration URIs; DynamoDB and S3 expose string outputs suitable for both IAM scoping and runtime environment injection. The most important wiring constraint is the Lambda/API permission cycle: the Lambda module explicitly publishes `lambda_function_arn_static` "to avoid cycle errors," which makes it the right output for API route integration when Lambda permissions also reference `api_execution_arn`. For cost control, default-VPC reuse should be treated as contextual reuse rather than mandatory Lambda placement, because attaching Lambda to default public subnets does not provide free internet egress and often introduces NAT cost.

### Alternatives Considered

| Alternative | Why Not |
|---|---|
| Put Lambda directly in the default VPC from day one | Conflicts with minimal-cost defaults unless a real VPC dependency exists; default public subnets do not solve Lambda egress cleanly. |
| Use Lambda `lambda_function_arn` in API routes and API execution ARN in Lambda permissions | Creates a dependency cycle between the API and Lambda modules. |
| Use one S3 bucket for both app data and Lambda artifacts | Works mechanically, but couples lifecycle, access policy, and cleanup concerns unnecessarily. |
| Introduce raw `aws_lambda_permission`, `aws_apigatewayv2_integration`, or networking resources as glue | Violates the consumer module-first constraint and is unnecessary if the private registry mirrors standard module interfaces. |
| Model IAM as a separate mandatory module in all cases | Valid if your private registry exposes it, but not required when the Lambda module already accepts policy statements and trigger permissions directly. |

### Sources

- `/workspace/.foundations/memory/consumer-constitution.md`
- `/workspace/docs/index.html` (private-registry-only composition and HCP Terraform dynamic credentials guidance)
- https://raw.githubusercontent.com/terraform-aws-modules/terraform-aws-lambda/master/outputs.tf
- https://raw.githubusercontent.com/terraform-aws-modules/terraform-aws-lambda/master/variables.tf
- https://raw.githubusercontent.com/terraform-aws-modules/terraform-aws-lambda/master/examples/complete/main.tf
- https://raw.githubusercontent.com/terraform-aws-modules/terraform-aws-apigateway-v2/master/outputs.tf
- https://raw.githubusercontent.com/terraform-aws-modules/terraform-aws-apigateway-v2/master/variables.tf
- https://raw.githubusercontent.com/terraform-aws-modules/terraform-aws-apigateway-v2/master/examples/complete-http/main.tf
- https://raw.githubusercontent.com/terraform-aws-modules/terraform-aws-dynamodb-table/master/README.md
- https://raw.githubusercontent.com/terraform-aws-modules/terraform-aws-dynamodb-table/master/outputs.tf
- https://raw.githubusercontent.com/terraform-aws-modules/terraform-aws-s3-bucket/master/README.md
- https://raw.githubusercontent.com/terraform-aws-modules/terraform-aws-s3-bucket/master/outputs.tf
