# aws-vpc

Terraform project that builds the base AWS network: a VPC across three Availability Zones with public and private subnets, routing, security groups, network ACLs, gateway endpoints and flow logs. GitHub Actions plans and deploys it.

Deploy this project first. Other projects that need a network depend on the VPC and subnets it creates.

## Contents

- [What it creates](#what-it-creates)
- [Network layout](#network-layout)
- [Traffic rules](#traffic-rules)
- [Prerequisites](#prerequisites)
- [Deploy with GitHub Actions](#deploy-with-github-actions)
- [Run locally](#run-locally)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [State and locking](#state-and-locking)
- [Provider versions](#provider-versions)
- [Cost](#cost)
- [Known limitations](#known-limitations)
- [Project files](#project-files)

## What it creates

- A VPC with DNS support and DNS hostnames enabled
- Three public and three private subnets, one of each per Availability Zone
- An internet gateway, with one route table per subnet
- An optional NAT gateway, off by default
- Gateway endpoints for S3 and DynamoDB, attached to the private route tables
- Security groups for the web, app, database, bastion and internal SSH roles
- The VPC's default security group, managed with no rules so nothing gets network access by accident
- Separate network ACLs for the public and private subnets
- VPC flow logs for all traffic, sent to CloudWatch Logs and kept for 30 days

## Network layout

The GitHub Actions workflows deploy a `10.0.0.0/16` VPC to `us-east-2` with these subnets:

| Subnet | CIDR | Availability Zone | Internet access |
|---|---|---|---|
| `public-subnet-a` | `10.0.0.0/19` | First | Internet gateway |
| `private-subnet-a` | `10.0.32.0/19` | First | NAT gateway, if enabled |
| `public-subnet-b` | `10.0.64.0/19` | Second | Internet gateway |
| `private-subnet-b` | `10.0.96.0/19` | Second | NAT gateway, if enabled |
| `public-subnet-c` | `10.0.128.0/19` | Third | Internet gateway |
| `private-subnet-c` | `10.0.160.0/19` | Third | NAT gateway, if enabled |

`10.0.192.0/18` is unused and available for more subnets.

Instances launched in a public subnet get a public IP automatically.

## Traffic rules

### Security groups

| Name | Inbound | Outbound |
|---|---|---|
| `web-tier-sg` | 80 and 443 from anywhere | All |
| `app-tier-sg` | 8080 and 8443 from the web tier; all traffic from itself | All |
| `db-tier-sg` | 5432, 3306 and 6379 from the app tier | VPC only |
| `bastion-sg` | 22 from `allowed_ssh_cidr_blocks`; no rule when the list is empty | All |
| `internal-ssh-sg` | 22 from the bastion | All |
| Default group | None | None |

### Network ACLs

| ACL | Inbound | Outbound |
|---|---|---|
| `public-nacl` | Denies 3389. Allows 80, 443, 1024-65535 and ICMP from anywhere, and 22 from `allowed_ssh_cidr_blocks` | 80, 443, 1024-65535 and ICMP to anywhere; all TCP to the VPC |
| `private-nacl` | All TCP and ICMP from the VPC; 1024-65535 from anywhere for return traffic | All TCP and ICMP to the VPC; 80, 443 and 1024-65535 to anywhere |

Port rules are TCP only. The ACLs don't allow UDP, so UDP traffic between subnets or to the internet is blocked.

## Prerequisites

- An S3 bucket for Terraform state. The bucket name is set in `terraform/provider.tf`; change it if you deploy to a different AWS account.
- For GitHub Actions: an IAM role that trusts GitHub's OIDC provider, with its ARN saved as the repository secret `AWS_TERRAFORM_ROLE_ARN`.
- For local use: Terraform 1.11 or later, and AWS credentials for the target account.

## Deploy with GitHub Actions

The workflows call shared ones in [aws-github-workflows](https://github.com/rdavis542/aws-github-workflows).

| Workflow | Runs on | What it does |
|---|---|---|
| AWS VPC Build | Pull requests and pushes to `main` that change Terraform files | Plan only; pull requests get the plan as a comment |
| AWS VPC Build | Manual run | Plan, then apply unless `plan_only` is ticked |
| AWS VPC Destroy | Manual run, after typing `destroy` | Destroys everything, or a single resource if you name one |
| Security Scanning (tfsec) | Pull requests and pushes to `main` that change Terraform files, weekly, and manual runs | Scans the Terraform and uploads results to the Security tab |

To deploy a change:

1. Open a pull request to `main` and review the plan.
2. Merge it. This runs another plan but does not apply it.
3. Run **AWS VPC Build** manually with `plan_only` ticked and check the plan.
4. Run it again without `plan_only`. It applies straight after planning, with no approval step.

The workflows get their input values from `tf_vars` in `tf-create.yml` and `tf-destroy.yml`, not from a `.tfvars` file. Change both files together.

GitHub disables scheduled workflows in public repositories after 60 days without activity, which also stops the tfsec workflow running on pull requests. Re-enable it from the Actions tab.

## Run locally

Local runs use the same remote state as GitHub Actions, so an apply changes the deployed network.

```bash
cd terraform
cp terraform-vpc.tfvars.orig terraform-vpc.tfvars
terraform init
terraform plan -var-file=terraform-vpc.tfvars -out=tf.plan
terraform apply tf.plan
```

Edit `terraform-vpc.tfvars` before planning if you need different values. Git does not ignore this file, so take care not to commit it.

## Inputs

| Name | Type | Default | Description |
|---|---|---|---|
| `region` | `string` | Required | AWS region to deploy to |
| `cidr_block` | `string` | Required | CIDR range for the VPC |
| `subnet_public_a` | `string` | Required | CIDR range for public subnet A |
| `subnet_public_b` | `string` | Required | CIDR range for public subnet B |
| `subnet_public_c` | `string` | Required | CIDR range for public subnet C |
| `subnet_private_a` | `string` | Required | CIDR range for private subnet A |
| `subnet_private_b` | `string` | Required | CIDR range for private subnet B |
| `subnet_private_c` | `string` | Required | CIDR range for private subnet C |
| `allowed_ssh_cidr_blocks` | `list(string)` | `[]` | CIDR ranges allowed to SSH to bastion hosts |
| `enable_nat_gateway` | `bool` | `false` | Create a NAT gateway so private subnets can reach the internet |

The region needs at least three Availability Zones.

## Outputs

| Name | Description |
|---|---|
| `vpc_id` | VPC ID |
| `vpc_arn` | VPC ARN |
| `vpc_owner_id` | AWS account that owns the VPC |
| `public_subnet_ids` | List of all public subnet IDs |
| `public_subnet_id_a`, `public_subnet_id_b`, `public_subnet_id_c` | Individual public subnet IDs |
| `private_subnet_ids` | List of all private subnet IDs |
| `private_subnet_id_a`, `private_subnet_id_b`, `private_subnet_id_c` | Individual private subnet IDs |
| `internet_gateway_id` | Internet gateway ID |
| `nat_gateway_id` | NAT gateway ID, or null when disabled |
| `nat_gateway_public_ip` | NAT gateway public IP, or null when disabled |
| `sg_web_id`, `sg_app_id`, `sg_db_id`, `sg_bastion_id`, `sg_internal_ssh_id` | Security group IDs |
| `nacl_public_id`, `nacl_private_id` | Network ACL IDs |
| `flow_log_group_name` | CloudWatch log group that receives the flow logs |

Other projects can find the network by its `Name` tags (`vpc-east-2`, `public-subnet-a` and so on) or read these outputs from the remote state.

## State and locking

State is stored encrypted in S3 under the key `terraform-vpc.tfstate`. S3 state locking (`use_lockfile`) stops two runs changing the state at the same time.

If a run is interrupted and leaves the lock behind, first make sure nothing else is running, then use the lock ID from the error message:

```bash
terraform force-unlock <lock-id>
```

## Provider versions

The AWS provider is constrained in `terraform/provider.tf` and locked in `terraform/.terraform.lock.hcl`. Commit the lock file so every run uses the same version. To upgrade:

```bash
cd terraform
terraform init -upgrade
terraform providers lock -platform=linux_amd64 -platform=windows_amd64
```

## Cost

With default settings, the main charge from this project is CloudWatch Logs for the flow logs, which grows with traffic. The VPC, subnets, route tables, security groups, network ACLs and gateway endpoints are free.

Setting `enable_nat_gateway` to `true` adds about $33 a month plus data processing charges.

## Known limitations

This network suits development and personal use. Consider these points before using it for production:

- With NAT off, private subnets reach only S3 and DynamoDB. Package installs, Systems Manager and most other AWS APIs need NAT or interface endpoints.
- There is at most one NAT gateway, in the first Availability Zone. If that zone fails, all private subnets lose internet access.
- Databases have no dedicated subnets and would share the private subnets with applications.
- Resource names such as `web-tier-sg` and `vpc-flow-logs-role` are fixed. The IAM role name allows only one copy of this project per AWS account.
- Tags set the environment to `development`, and the VPC's `Name` tag is `vpc-east-2` whatever region you use.
- The network is IPv4 only.

## Project files

| Path | Contents |
|---|---|
| `terraform/provider.tf` | Terraform and provider versions, S3 backend, default tags |
| `terraform/variables.tf` | Inputs |
| `terraform/locals.tf`, `terraform/data.tf` | Shared values and AWS lookups |
| `terraform/vpc.tf` | VPC and internet gateway |
| `terraform/subnets.tf` | Public and private subnets |
| `terraform/vpc_public_routes.tf` | Public route tables |
| `terraform/vpc_private_routes.tf` | Private route tables, NAT gateway and gateway endpoints |
| `terraform/sg.tf` | Security groups |
| `terraform/nacl.tf` | Network ACLs |
| `terraform/flow_logs.tf` | Flow logs, log group and IAM role |
| `terraform/outputs.tf` | Outputs |
| `terraform/terraform-vpc.tfvars.orig` | Sample input values |
| `.github/workflows/` | Build, destroy and security scan workflows |
