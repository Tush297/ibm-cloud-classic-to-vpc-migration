# IBM Cloud Migration Automation — Portfolio Summary

## Project overview

Designed and tested an infrastructure discovery and migration automation workflow for moving workloads from IBM Cloud Classic toward IBM Cloud VPC. The solution combines Ansible for discovery and pre-migration validation with Python for data transformation and Terraform for target infrastructure provisioning.

## Key contributions

- Built Ansible-based discovery workflows using IBM Cloud CLI to collect Classic infrastructure metadata.
- Worked on inventory collection for VSIs, block and file storage, load balancers, security groups, subnets, and VLANs.
- Structured discovery results as JSON to support repeatable downstream automation.
- Developed the Ansible-to-Terraform integration approach, including a Python transformation step to normalize discovery data into Terraform-compatible inputs.
- Organized target provisioning around Terraform modules for VPC networking, compute, storage, and load balancer resources.
- Investigated pre-migration checks covering OS compatibility, disk capacity, kernel version, management connectivity, and CPU/RAM sizing.
- Troubleshot Ansible output/report generation and IBM Cloud CLI parsing.

## Technology stack

`IBM Cloud` · `Ansible` · `Terraform` · `Python` · `IBM Cloud CLI` · `JSON` · `Linux`

## Results

Recorded project evidence includes a discovery run covering multiple Classic resource categories with no failed discovery items, and a Terraform test apply reporting 11 resources added, 0 changed, and 0 destroyed. These are historical test outcomes and should not be presented as current production metrics.

## Scope clarification

RackWare integration was explored separately but was not a confirmed part of the working migration pipeline. The Excel-to-GitHub Action Tracker automation is intentionally excluded from this portfolio package.
