# AWS-VPC

## Table of Contents

- [About](#about)
- [Getting Started](#getting_started)
- [Usage](#usage)
- [Contributing](../CONTRIBUTING.md)

## About <a name = "about"></a>

Simple Terraform project to use GitHub Actions to build a base VPC with routes, security groups, and subnets.

## Getting Started <a name = "getting_started"></a>

- git clone this repo to directory of your choice
- edit terraform-vpc.tfvars to values of your choice

### Prerequisites

For local usage and to avoid github actions you might want the following
- Terraform 1.11 or later (needed for S3 state locking)
- AWS CLI + credentials for you repo(s)
- VS Code for editing

Otherwise just the VS Code for edits will work along with AWS CLI + credentials

## Usage <a name = "usage"></a>

Alter variables as needed
Send updates to main
Execute github actions

### Provider versions

The AWS provider version is pinned in `terraform/provider.tf` and locked in `terraform/.terraform.lock.hcl`. Commit the lock file. To upgrade:

- `terraform init -upgrade`
- `terraform providers lock -platform=linux_amd64 -platform=windows_amd64`
