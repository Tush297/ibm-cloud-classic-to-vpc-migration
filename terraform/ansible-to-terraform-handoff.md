# Ansible-to-Terraform Integration

## Purpose

Describe the handoff between Ansible discovery and Terraform provisioning for a Classic-to-VPC migration.

## Data flow

```text
Ansible discovery output
        |
        v
Python transformation / normalization
        |
        v
Terraform-compatible variables (JSON)
        |
        v
Terraform modules
        |
        v
IBM Cloud VPC resources
```

## Discovery artifact

Project iterations used output names such as:
- `ansible-output.json`
- `discovery_output.json`

The transformation step was described as reading the Ansible JSON, normalizing field names, resolving references, and writing Terraform-compatible input. One documented script name is `scripts/transform-ansible-to-input.py`.

## Terraform module domains

The project presentation describes a modular Terraform layout covering:
- VPC foundation and networking
- Compute instances
- Storage
- Load balancers

A typical module may contain `main.tf`, `variables.tf`, and `outputs.tf`. Use the actual structure from the source project rather than assuming every module is present.

## Safe execution sequence

```bash
terraform init
terraform validate
terraform plan
# Review the plan and confirm the target account/region/workspace.
terraform apply
```

Use `terraform init -reconfigure` only when reconfiguring the working directory/backend or when the project setup requires it. Never commit Terraform state or plan files to a public repository.

## Recorded test outcome

Project presentation material records one provisioning test with:
- 11 resources added
- 0 changed
- 0 destroyed

The same material describes validation of VPC networking and compute-related components. Treat this as historical project evidence, not a guarantee that the code is currently reproducible or that resources remain deployed.

## Inputs and state hygiene

- Keep API credentials outside `.tf` and `.tfvars` files.
- Do not commit `terraform.tfstate`, backups, plan files, or generated customer-specific variable files.
- Use a secret manager or CI/CD secret store for credentials.
- Keep environment-specific values in ignored local files or securely managed deployment variables.
- Review all resource names, CIDRs, IDs, and regions before making a repository public.
