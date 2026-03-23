## Research: Networking and runtime integration assumptions for a private-module-based AWS serverless consumer deployment using the existing default VPC

### Decision
Use `app.terraform.io/hashi-demos-apj/lambda/aws` v8.1.2 **without** default-VPC attachment as the simplest secure default; only attach the Lambda function to the existing default VPC when it must reach private-only VPC resources, because default-VPC attachment otherwise adds cost and operational complexity without improving API Gateway, S3, DynamoDB, or CloudWatch integration for this development workload.

### Modules Identified

- **Primary Module**: `app.terraform.io/hashi-demos-apj/lambda/aws` v8.1.2
  - **Purpose**: Provisions the Lambda function, execution role, CloudWatch log group, invoke permissions, and optional VPC attachment.
  - **Key Inputs**:
    - `function_name` (`string`)
    - `runtime` (`string`)
    - `handler` (`string`)
    - `environment_variables` (`map(string)`)
    - `allowed_triggers` (`map(any)`) for API Gateway invoke permissions
    - `vpc_subnet_ids` (`list(string)`, optional)
    - `vpc_security_group_ids` (`list(string)`, optional)
    - `attach_network_policy` (`bool`, default `false`)
    - `attach_policy_statements` (`bool`) + `policy_statements` (`any`) for least-privilege access to DynamoDB and S3
    - `cloudwatch_logs_retention_in_days` (`number`)
  - **Key Outputs**:
    - `lambda_function_invoke_arn` (`string`)
    - `lambda_function_name` (`string`)
    - `lambda_function_arn` (`string`)
    - `lambda_cloudwatch_log_group_name` (`string`)
    - `lambda_role_arn` (`string`)
  - **Secure Defaults**: Creates an execution role, attaches CloudWatch Logs policy by default, keeps Function URL disabled by default, and does **not** attach VPC networking permissions unless explicitly enabled.
- **Supporting Modules**:
  - `app.terraform.io/hashi-demos-apj/dynamodb-table/aws` v5.2.0 — DynamoDB table for application state. Relevant outputs: `dynamodb_table_arn` (`string`), `dynamodb_table_id` (`string`).
  - `app.terraform.io/hashi-demos-apj/s3-bucket/aws` v5.8.2 — private S3 bucket for assets/artifacts. Relevant outputs: `s3_bucket_arn` (`string`), `s3_bucket_name` (`string`). Secure defaults include all four public access block settings `true`, `object_ownership = "BucketOwnerEnforced"`, and `force_destroy = false`.
  - `app.terraform.io/hashi-demos-apj/cloudwatch/aws` v5.7.2 — CloudWatch metric alarm/log-group submodules for Lambda and API Gateway observability.
  - `app.terraform.io/hashi-demos-apj/security-group/aws` v5.3.1 — optional dedicated security group if Lambda is attached to the default VPC. Relevant output: `security_group_id` (`string`).
  - `app.terraform.io/hashi-demos-apj/iam/aws` v6.2.3 — optional reusable managed-policy/role module if the consumer must externalize IAM from the Lambda module; not required for the simplest design because the Lambda module already supports inline least-privilege policy statements.
- **Module Gap Identified**:
  - No dedicated private `api-gateway` / `apigateway` module appears in the current `hashi-demos-apj` private registry listing (30 modules fetched from the registry API). The Lambda module can still support API Gateway integration by exposing `lambda_function_invoke_arn` and `lambda_function_name`, and by creating `allowed_triggers` permissions with `service = "apigateway"`; however, a private API Gateway module still needs to exist or be published for a fully constitution-compliant consumer implementation.
- **Glue Resources Needed**:
  - **Recommended default**: none.
  - **If Lambda is VPC-attached**: data lookups for the existing default VPC and its subnet IDs; optional route-table discovery if S3/DynamoDB gateway endpoints are later introduced.
- **Wiring Considerations**:
  - `module.lambda.lambda_function_invoke_arn` (`string`) → API Gateway integration URI.
  - `module.lambda.lambda_function_name` (`string`) → Lambda permission target and CloudWatch alarm `FunctionName` dimension.
  - `module.lambda.lambda_cloudwatch_log_group_name` (`string`) → CloudWatch log queries, metric filters, or retention tuning.
  - `module.dynamodb_table.dynamodb_table_arn` (`string`) → Lambda IAM `policy_statements` resource list for least-privilege table access.
  - `module.s3_bucket.s3_bucket_arn` (`string`) and `"${module.s3_bucket.s3_bucket_arn}/*"` → Lambda IAM `policy_statements` resource list for bucket/object access.
  - **If VPC-attached**: default subnet IDs must be passed as `vpc_subnet_ids` (`list(string)`), and a dedicated SG must be wrapped as `[module.lambda_sg.security_group_id]` to satisfy `vpc_security_group_ids` (`list(string)`). Also set `attach_network_policy = true`.
  - API Gateway itself remains a regional public endpoint; Lambda VPC attachment does **not** require API Gateway VPC Link for standard Lambda proxy integration.
  - If Lambda is VPC-attached and the design requires S3/DynamoDB traffic to stay inside the VPC path, add S3 and DynamoDB **gateway endpoints** to the default VPC; otherwise the function needs NAT for egress.

### Rationale

The private registry already contains the modules needed for Lambda runtime, data storage, object storage, observability, and optional security-group/IAM composition: `lambda`, `dynamodb-table`, `s3-bucket`, `cloudwatch`, `security-group`, and `iam`. The recommended path is to compose those modules while treating the existing default VPC as an **optional attachment target**, not a default dependency.

The Lambda module's implementation is decisive here:

- It only renders `vpc_config` when **both** `vpc_subnet_ids` and `vpc_security_group_ids` are provided.
- It keeps `attach_network_policy` disabled by default.
- When networking is enabled, it attaches AWS Lambda ENI management permissions to the execution role.
- It already exposes the outputs needed for API Gateway and observability wiring: `lambda_function_invoke_arn`, `lambda_function_name`, and `lambda_cloudwatch_log_group_name`.

That makes non-VPC Lambda the lowest-friction default and VPC attachment an explicit opt-in.

For this serverless consumer, the main downstream integrations do **not** require Lambda to sit inside the default VPC:

- **API Gateway**: API Gateway invokes Lambda through a Lambda resource-based permission, not through a VPC network path. AWS documents that API Gateway needs permission via the function resource policy and can scope access to a specific `execute-api` ARN. Therefore, keeping Lambda outside the VPC does not degrade API Gateway integration.
- **DynamoDB**: DynamoDB is a regional managed service. A Lambda function outside the VPC can reach it directly using IAM credentials with no NAT, subnet, route-table, or endpoint management. If Lambda is inside the VPC and the team wants private network routing, DynamoDB gateway endpoints are the right pattern.
- **S3**: Likewise, S3 access from non-VPC Lambda works without NAT. For this consumer, “private S3 access” is most simply enforced through bucket privacy, TLS-only bucket policy, and least-privilege IAM, not by forcing Lambda into the VPC. If Lambda is placed in the VPC and network-private access becomes mandatory, an S3 gateway endpoint is the correct addition.
- **CloudWatch logging/observability**: The Lambda module creates the log group and attaches CloudWatch Logs permissions by default. Standard Lambda logs are emitted by the Lambda service and do not justify VPC attachment. The CloudWatch module can then add alarms on Lambda errors/throttles/duration and API Gateway 4XX/5XX/latency.

AWS guidance also makes the default-VPC tradeoff clear: attaching Lambda to a VPC is primarily for reaching private VPC resources, and **connecting a function to a public subnet does not give it internet access or a public IP address**. In practice, that means “attach Lambda to the default VPC” is not a cheap or free improvement. It creates additional networking assumptions:

1. You must discover and pass default subnet IDs.
2. You should create a dedicated Lambda security group rather than reuse the permissive default SG.
3. If the function needs outbound access to public services, you still need NAT or supported VPC endpoints.
4. If you want private routing to S3 and DynamoDB, you need gateway endpoints and route-table management.
5. You accept extra ENI/cold-start and troubleshooting overhead.

For a **development/minimal-cost** serverless consumer in `ap-southeast-2`, those costs outweigh the benefits unless a future downstream dependency is truly VPC-private (for example: RDS, ElastiCache, OpenSearch in VPC, private ALB/NLB targets, or internal service endpoints).

**Recommended secure default for this consumer design**

- Keep Lambda **outside** the default VPC.
- Keep API Gateway **regional/public** with Lambda proxy integration.
- Use the Lambda module's inline least-privilege IAM policy statements to grant only:
  - specific DynamoDB table actions on `module.dynamodb_table.dynamodb_table_arn`
  - specific S3 actions on `module.s3_bucket.s3_bucket_arn` and `"${module.s3_bucket.s3_bucket_arn}/*"`
  - default CloudWatch Logs permissions supplied by the Lambda module
- Use the S3 bucket module's private/public-access-block defaults and enable TLS-only / latest-TLS bucket policy controls.
- Use the CloudWatch module for basic alarms; keep retention short and cost-aware for dev.
- Treat VPC attachment as a later enhancement only if a private network dependency appears.

### Alternatives Considered

| Alternative | Why Not |
|-------------|---------|
| Attach Lambda to the default VPC always | Adds subnet/SG management, ENI overhead, and potential NAT/endpoint requirements. AWS explicitly notes that putting Lambda in a public subnet still does not give it internet access. Unnecessary for API Gateway + DynamoDB + S3 + CloudWatch in a dev serverless design. |
| Create a custom VPC for “proper” private networking | Conflicts with the requirement to always use the existing default VPC and avoid creating a custom VPC. |
| Use Lambda Function URL instead of API Gateway | Simpler, but does not satisfy the explicit API Gateway integration requirement. |
| Use raw Terraform `aws_api_gateway*` / `aws_apigatewayv2_*` resources | Violates the consumer module-first constitution. Current private registry results indicate an API Gateway module gap that should be closed separately. |
| Force “private S3 access” by VPC-attaching Lambda now | Over-optimizes for a network-isolated path that is not otherwise required. Bucket policy + IAM already satisfy the simpler secure default; true VPC-private S3/DynamoDB access would additionally require gateway endpoints in the default VPC. |

### Sources

- HCP Terraform private registry API for organization `hashi-demos-apj` (`GET /api/v2/organizations/hashi-demos-apj/registry-modules?page[size]=100`) — verified available private modules and latest versions.
- Private module source repos from registry metadata:
  - `https://github.com/hashi-demo-lab/terraform-aws-lambda`
  - `https://github.com/hashi-demo-lab/terraform-aws-dynamodb-table`
  - `https://github.com/hashi-demo-lab/terraform-aws-s3-bucket`
  - `https://github.com/hashi-demo-lab/terraform-aws-cloudwatch`
  - `https://github.com/hashi-demo-lab/terraform-aws-security-group`
  - `https://github.com/hashi-demo-lab/terraform-aws-iam`
- Lambda module code reviewed for actual input/output types and VPC behavior:
  - `/tmp/terraform-aws-lambda/variables.tf`
  - `/tmp/terraform-aws-lambda/main.tf`
  - `/tmp/terraform-aws-lambda/outputs.tf`
  - `/tmp/terraform-aws-lambda/README.md`
- Supporting module code reviewed for actual output types and secure defaults:
  - `/tmp/terraform-aws-dynamodb-table/outputs.tf`
  - `/tmp/terraform-aws-s3-bucket/outputs.tf`
  - `/tmp/terraform-aws-s3-bucket/README.md`
  - `/tmp/terraform-aws-security-group/outputs.tf`
  - `/tmp/terraform-aws-cloudwatch/modules/metric-alarm/variables.tf`
- AWS documentation:
  - https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html
  - https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway.html
  - https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html
