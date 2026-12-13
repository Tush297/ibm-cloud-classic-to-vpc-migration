# Architecture: Classic-to-VPC Migration Automation

## Objective

Reduce manual effort in migrating IBM Cloud Classic infrastructure to IBM Cloud Virtual Private Cloud (VPC) by separating the workflow into discovery, validation, data transformation, and infrastructure provisioning stages.

## Component responsibilities

### 1. IBM Cloud CLI
- Authenticates to IBM Cloud using a customer-provided API key.
- Provides access to Classic infrastructure inventory commands.
- Supplies machine-readable JSON where supported by the command.

### 2. Ansible discovery layer
The Ansible layer acts as the inventory and pre-validation engine. The documented discovery scope includes:
- Virtual server instances (VSIs)
- Block storage
- File storage
- Load balancers
- Security groups and rules
- Subnets
- VLANs

The playbooks collect metadata, organize it into structured variables, and generate a JSON artifact for the next stage.

### 3. Pre-migration validation
The framework was designed to flag issues before provisioning or migration. Checks discussed for the framework include:
- Operating system/version compatibility
- Available disk space
- Kernel version
- SSH (TCP/22) or RDP (TCP/3389) reachability, as applicable
- CPU and memory sizing comparison
- Resource state and unsupported configuration checks

The exact implementation depth of each individual check should be confirmed against the original playbook before describing it as fully implemented.

### 4. JSON handoff
Ansible writes discovered metadata and audit results to a JSON file. Names used in project iterations include `ansible-output.json` and `discovery_output.json`. Treat the exact filename as configurable and align it with the source repository.

The JSON handoff is intended to include:
- Compute target metadata
- Storage audit information
- Network and load balancer metadata
- Security group details
- Precheck status and findings
- Resource relationships needed by provisioning

### 5. Python transformation
A Python integration step was described to normalize the Ansible output and generate Terraform-compatible input. The documented presentation identifies a script named `transform-ansible-to-input.py`.

### 6. Terraform provisioning
Terraform is organized into infrastructure domains such as:
- VPC and networking
- Compute
- Storage
- Load balancer

The workflow uses `terraform init`, `terraform plan`, and `terraform apply`. A plan should always be reviewed before apply.

## Design principles
- **Read before write:** discovery and prechecks should not modify source infrastructure.
- **Structured handoff:** use JSON rather than manual copy/paste between tools.
- **Reviewable changes:** use Terraform plan before apply.
- **Repeatability:** keep customer-specific inputs separate from reusable automation.
- **Secret isolation:** never commit credentials or state files.
