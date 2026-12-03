# System Design: Infrastructure as Code

> Part of the [System Design](../index.md) series.

---

## What Infrastructure as Code Means

Infrastructure as Code (IaC) is managing and provisioning infrastructure through machine-readable config files rather than manual UI clicks or ad-hoc scripts. The infrastructure definition lives in version control alongside the application code.

**Without IaC:** an engineer clicks through the AWS console to create a VPC, subnets, security groups, RDS instance, ECS cluster. The next environment requires repeating all those steps. No one knows what changed when. The prod environment drifts from staging.

**With IaC:** the infrastructure is a set of files. `terraform apply` creates it. `git diff` shows what changed. Spinning up a new environment means running the same code with different variables.

---

## Benefits

**Reproducibility:** the same code creates the same infrastructure every time. Eliminate "works in staging, broken in prod" due to environment differences.

**Version control:** infrastructure changes go through code review. `git log` shows who changed what and why. Revert a bad infrastructure change the same way you'd revert a bad code change.

**Drift detection:** IaC tools can compare the desired state (the code) against actual state and report or fix divergence. Someone manually changed a security group? Drift detection finds it.

**Automation:** environments can be created and torn down automatically — for feature branch testing, load testing, disaster recovery drills.

---

## Terraform

Terraform (HashiCorp) is the most widely used IaC tool. It's cloud-agnostic — the same tool manages AWS, GCP, Azure, Cloudflare, Datadog, etc., via providers.

**Declarative:** you describe what you want, not how to get there. Terraform figures out the steps.

```hcl
# main.tf
resource "aws_s3_bucket" "uploads" {
  bucket = "my-app-uploads-${var.environment}"
}

resource "aws_s3_bucket_versioning" "uploads" {
  bucket = aws_s3_bucket.uploads.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_rds_instance" "postgres" {
  identifier        = "myapp-${var.environment}"
  engine            = "postgres"
  engine_version    = "16.1"
  instance_class    = var.db_instance_class
  allocated_storage = 20
  db_name           = "myapp"
  username          = "app"
  password          = var.db_password  # from secrets manager, not hardcoded
  multi_az          = var.environment == "prod"
  skip_final_snapshot = var.environment != "prod"
}
```

**Plan before apply:** `terraform plan` shows what will be created, changed, or destroyed before making any changes. Equivalent to a dry run. Required in CI before `terraform apply`.

### State

Terraform tracks the resources it manages in a **state file** (`terraform.tfstate`). The state maps your config to real infrastructure IDs. State must be:

- **Remote:** stored in S3 + DynamoDB (for locking), not on a local filesystem. Everyone uses the same state.
- **Locked during apply:** prevents two engineers from applying simultaneously, which corrupts state.
- **Not committed to git:** state can contain secrets (passwords, keys).

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "myapp/prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

### Modules

Reusable Terraform components. A `vpc` module encapsulates all the resources for a VPC (subnets, route tables, internet gateway, NAT gateway). Teams share modules to enforce standards without repeating code.

---

## AWS CloudFormation

AWS-native IaC. Declarative YAML or JSON templates. Managed by AWS — no state file to manage yourself; CloudFormation tracks stack state.

**When to use CloudFormation over Terraform:** pure AWS shop, want tight AWS integration (AWS Config rules, Service Control Policies, StackSets for multi-account deployments), or policy requires AWS-managed tooling.

**When to use Terraform:** multi-cloud or managing non-AWS resources (Cloudflare DNS, Datadog monitors, GitHub repos), team preference, or the larger ecosystem of community modules.

---

## CDK (Cloud Development Kit)

AWS CDK lets you write infrastructure in a real programming language (TypeScript, Python, Go, Java). The CDK synthesizes CloudFormation templates. You get type safety, loops, conditionals, and abstractions from a real language instead of YAML.

Pulumi does the same thing but is cloud-agnostic (like Terraform but with real code instead of HCL).

**HCL vs real language:** HCL is simpler for small configs. Real languages shine for complex, conditional, or highly repetitive infrastructure. The tradeoff is learnability vs expressiveness.

---

## IaC in CI/CD

```
PR opened → terraform plan → plan output posted as PR comment → human review
PR merged → terraform apply → infrastructure updated → notify
```

**Never run `terraform apply` from a local machine in production.** Apply should run from CI (GitHub Actions, GitLab CI, Atlantis) with a known state, after a plan was reviewed. Local applies skip code review, bypass audit logs, and use the engineer's personal credentials instead of a service role with least-privilege permissions.

**Drift prevention:** run `terraform plan` on a schedule (nightly) and alert if there's drift. Unexpected drift means someone made a manual change — a security risk and an operational hazard.

---

## GitOps

GitOps extends IaC principles to application deployments (not just infrastructure):

- The desired state of everything (infrastructure + application config) lives in a git repo
- A controller (ArgoCD, Flux) watches the repo and reconciles the cluster to match it
- Changes happen via git commits and PRs, not `kubectl apply` from a laptop

This makes deployments auditable, reviewable, and rollback-able by design.
