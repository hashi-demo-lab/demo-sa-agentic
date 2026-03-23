## Research: HCP Terraform workspace and deployment configuration for the planned consumer deployment

### Decision

Use a CLI-driven HCP Terraform workspace in `hashi-demos-apj` / project `sandbox`, named `sandbox_consumer_serverlessdemo-sa-agentic`, with **Remote** execution and **AWS dynamic provider credentials (OIDC)**; configure the consumer root with an explicit `cloud {}` block that pins the organization, project, and exact workspace name.

### Modules Identified

- **Primary Module**: None — this topic is workspace/runtime configuration rather than a private registry infrastructure module.
  - **Purpose**: Bind the consumer root module to the correct HCP Terraform workspace and execution model.
  - **Key Inputs**: HCP Terraform organization, project, workspace name, Terraform version, AWS region, dynamic credential environment variables.
  - **Key Outputs**: None consumed cross-module; this research area does not introduce Terraform module outputs.
  - **Secure Defaults**: Prefer short-lived AWS credentials issued by HCP Terraform over static `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` workspace secrets.
- **Supporting Modules**:
  - None required for workspace binding itself.
- **Glue Resources Needed**: None.
- **Wiring Considerations**:
  - The consumer root should use `terraform { cloud { ... } }`, not an S3 backend.
  - Use `workspaces { name = "sandbox_consumer_serverlessdemo-sa-agentic" }` rather than tags because the workspace name is predetermined.
  - Include `project = "sandbox"` in the `cloud` block so the configuration aligns with the intended HCP Terraform project during workspace selection/creation.
  - The AWS provider must receive `region = var.aws_region` (or equivalent) and the workspace must supply `ap-southeast-2`.

### Workspace Settings

| Setting | Recommended Value | Notes |
|---------|-------------------|-------|
| Organization | `hashi-demos-apj` | Matches the requirement and `cloud { organization = ... }` |
| Project | `sandbox` | Keeps this development-only consumer workspace isolated from other environments |
| Workspace | `sandbox_consumer_serverlessdemo-sa-agentic` | Use the exact name rather than deriving it at apply time |
| Execution Mode | `Remote (custom)` | Best fit for dynamic credentials and remote plans/applies; avoids local-mode variable set limitations |
| Terraform Version | `>= 1.14` in code; pin workspace to a compatible exact release or constraint | Consumer constitution requires `>= 1.14`; workspace settings can pin the runtime version |
| Auto-Apply | `false` initially | Safer for early composition/testing; CLI-triggered applies can still use `-auto-approve` later if automation is added |
| VCS Connection | Optional / preferably none for initial composition | This workspace is for development composition; avoid VCS-backed behavior that restricts CLI apply workflows |
| Working Directory | Root of the eventual consumer deployment directory | Only set this if the consumer code lives in a subdirectory when connected through VCS/API uploads |

### Provider Auth Pattern

Use HCP Terraform AWS dynamic provider credentials, not static keys. The minimal workspace/variable-set environment variables are:

| Variable | Category | Value / Pattern | Purpose |
|----------|----------|-----------------|---------|
| `TFC_AWS_PROVIDER_AUTH` | Env | `true` | Enables AWS dynamic provider authentication |
| `TFC_AWS_RUN_ROLE_ARN` | Env (sensitive-ish metadata) | `arn:aws:iam::<account-id>:role/<hcp-terraform-run-role>` | Single role for both plan and apply phases |
| `TFC_AWS_WORKLOAD_IDENTITY_AUDIENCE` | Env | Usually omit; default is `aws.workload.identity` | Only set if the AWS IAM trust policy expects a custom audience |
| `AWS_REGION` or `TF_VAR_aws_region` | Env / Terraform var | `ap-southeast-2` | Ensures provider region is explicit |

Optional split-role pattern if the organization wants tighter separation:

| Variable | Purpose |
|----------|---------|
| `TFC_AWS_PLAN_ROLE_ARN` | Read-oriented or reduced-privilege role for plan |
| `TFC_AWS_APPLY_ROLE_ARN` | Apply-capable role for apply |

Recommended provider shape for later implementation:

```hcl
terraform {
  required_version = ">= 1.14"

  cloud {
    organization = "hashi-demos-apj"
    project      = "sandbox"

    workspaces {
      name = "sandbox_consumer_serverlessdemo-sa-agentic"
    }
  }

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
    tags = var.tags
  }
}
```

### Likely Variable Sets / Workspace Variables

Most likely split for this workspace:

1. **Org or project variable set: common platform metadata**
   - Shared tags / ownership metadata if the organization standardizes them
   - Potentially non-secret defaults such as `TF_VAR_environment = "development"`
   - Reusable across multiple sandbox workspaces

2. **Workspace-specific env vars: AWS dynamic credentials**
   - `TFC_AWS_PROVIDER_AUTH = true`
   - `TFC_AWS_RUN_ROLE_ARN = arn:aws:iam::<account-id>:role/<hcp-terraform-run-role>`
   - Optional `TFC_AWS_PLAN_ROLE_ARN` / `TFC_AWS_APPLY_ROLE_ARN`
   - Optional `AWS_REGION = ap-southeast-2`

3. **Workspace-specific Terraform variables for the consumer root**
   - `aws_region = "ap-southeast-2"`
   - `environment = "development"` or equivalent short form such as `dev`
   - Naming/tag inputs expected by the consumer root once module composition is implemented
   - Any application-level config that should vary per workspace

Variables that should **not** be used here:

- Static `AWS_ACCESS_KEY_ID`
- Static `AWS_SECRET_ACCESS_KEY`
- Long-lived IAM user credentials

### Execution Assumptions

- **Preferred run model**: CLI-driven or API-driven runs against a remote-execution workspace.
- **Not recommended for this use case**: VCS-backed workspace as the primary workflow, because development composition work benefits from explicit CLI/API control and VCS-backed workspaces restrict direct apply behavior.
- **Agent mode**: unnecessary unless the deployment must reach private network endpoints unavailable from HCP Terraform remote runners.
- **State handling**: fully managed by HCP Terraform through the `cloud {}` block; no separate backend configuration is needed.
- **Region handling**: keep `ap-southeast-2` explicit in provider configuration or workspace env/TF vars; do not rely on implicit AWS SDK defaults.

### Repo-to-Workspace Naming / Cloud Block Considerations

- Earlier prompt material used the pattern `sandbox_consumer_serverless<GITHUB_REPO_NAME>`, but the concrete requirement here is the resolved name `sandbox_consumer_serverlessdemo-sa-agentic`; implementation should hardcode or template to this exact final value, not recompute it differently later.
- Because the workspace is explicitly named, prefer `workspaces { name = ... }` over tag-based workspace selection.
- Adding `project = "sandbox"` to the `cloud` block is worthwhile so the workspace is associated with the intended HCP Terraform project, not only the organization.
- If later automation uploads configuration from a repository subdirectory, the workspace working directory must match that subdirectory; otherwise leave it at repository root / consumer root directory.

### Rationale

HashiCorp documentation supports this approach directly:

- The Terraform `cloud` block supports `organization`, `workspaces`, and `project`, so the consumer root can bind itself to the intended HCP Terraform organization/project/workspace without a separate backend definition.
- HCP Terraform workspace settings document that **Remote** execution runs on HashiCorp-managed disposable VMs and preserves workspace features such as variable sets, notifications, and integrations, while **Local** execution does **not** evaluate workspace variables or variable sets. That makes Remote execution the correct default for this consumer workspace.
- HashiCorp’s AWS dynamic provider credentials documentation requires `TFC_AWS_PROVIDER_AUTH=true` and a run role (`TFC_AWS_RUN_ROLE_ARN`, or split plan/apply role ARNs). The same documentation also states that the AWS provider must receive an explicit region via provider configuration or `AWS_REGION`.
- Repository guidance already present in this codebase recommends CLI-driven workspaces as the primary mode for automated plan/apply workflows and explicitly notes that provider credentials should remain in the workspace via dynamic credentials rather than GitHub Actions secrets.

### Alternatives Considered

| Alternative | Why Not |
|-------------|---------|
| Local execution workspace | HCP Terraform does not evaluate workspace variables or variable sets in local mode, which undermines the dynamic-credentials pattern |
| VCS-backed workspace as the primary workflow | Less suitable for development composition workflows and direct CLI/API apply control |
| Static AWS access keys in workspace variables | Violates the preference for short-lived credentials and increases secret-management risk |
| Omitting `project = "sandbox"` from the `cloud` block | Leaves project placement implicit; less clear for later implementation and workspace creation behavior |
| Tag-based workspace selection | Unnecessary because the target workspace name is already fixed and known |

### Sources

- HashiCorp Developer: Terraform language `terraform` block (`cloud` block supports `organization`, `workspaces`, and `project`) — https://developer.hashicorp.com/terraform/language/terraform
- HashiCorp Developer: HCP Terraform workspace settings (execution modes, auto-apply, Terraform version, working directory) — https://developer.hashicorp.com/terraform/cloud-docs/workspaces/settings
- HashiCorp Developer: AWS dynamic provider credentials for HCP Terraform (`TFC_AWS_PROVIDER_AUTH`, `TFC_AWS_RUN_ROLE_ARN`, optional plan/apply role ARNs, explicit region guidance) — https://developer.hashicorp.com/terraform/cloud-docs/workspaces/dynamic-provider-credentials/aws-configuration
- Repository reference: consumer constitution state management and `cloud {}` requirement — `/workspace/.foundations/memory/consumer-constitution.md`
- Repository reference: workspace execution mode compatibility and dynamic credentials rationale — `/workspace/specs/feat-consumer-uplift/implementation-plan.md`
