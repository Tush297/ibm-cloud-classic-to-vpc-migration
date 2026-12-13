# IBM Cloud Classic-to-VPC Migration Automation

A portfolio-ready documentation set describing an infrastructure migration automation workflow built around **Ansible, IBM Cloud CLI, Python, and Terraform**.

The work documented here focuses on:
- Discovering IBM Cloud Classic infrastructure.
- Running pre-migration checks and recording findings.
- Producing structured JSON for downstream automation.
- Transforming discovery data into Terraform inputs.
- Provisioning equivalent IBM Cloud VPC resources with Terraform.

> **Scope and evidence note:** This repository is a documentation package reconstructed from project notes, presentation material, and recorded playbook execution output. It does not claim that every proposed component was implemented. The status labels in each document distinguish demonstrated work from design-stage items. The original playbook and Terraform source files were not available in the materials reviewed, so this package does not invent replacement source code.

## Repository map

| File | Purpose |
|---|---|
| `docs/architecture.md` | End-to-end workflow and component responsibilities |
| `ansible/discovery-and-prechecks.md` | Ansible discovery framework, resources, checks, outputs |
| `ansible/classic-vsi-discovery.md` | Classic VSI metadata discovery and CLI workflow |
| `terraform/ansible-to-terraform-handoff.md` | JSON transformation and Terraform provisioning workflow |
| `docs/security-and-secret-handling.md` | Safe credential handling and GitHub publication checklist |
| `docs/implementation-status.md` | Demonstrated, in-progress, and design-stage scope |
| `docs/rackware-notes.md` | RackWare integration work and known limitations |
| `docs/portfolio-summary.md` | Concise project summary suitable for a GitHub profile or CV |

## High-level workflow

```text
IBM Cloud Classic
       |
       v
IBM Cloud CLI authentication
       |
       v
Ansible discovery playbooks
       |
       +--> VSI / storage / network / load balancer inventory
       |
       +--> Pre-migration checks and findings
       |
       v
Structured discovery JSON
       |
       v
Python transformation / normalization
       |
       v
Terraform input variables
       |
       v
IBM Cloud VPC modules
       |
       v
Plan, review, apply, and validate
```

## Important safety statement

No API keys, access tokens, passwords, private keys, customer identifiers, IP addresses, or live infrastructure IDs are intentionally included. Use the checklist in [`docs/security-and-secret-handling.md`](docs/security-and-secret-handling.md) before pushing any related source code or logs to a public repository.

## Suggested next step

Add the original sanitized `.yml`, `.py`, and `.tf` source files to the matching folders only after reviewing them locally for secrets and customer-specific data. This documentation package is not a substitute for those source files.
