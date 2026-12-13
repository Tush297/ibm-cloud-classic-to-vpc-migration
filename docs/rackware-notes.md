# RackWare Integration Notes

## Context

RackWare RMM was explored as part of the broader IBM Cloud migration work. The work included setting up a RackWare environment on an IBM Cloud VPC test instance and investigating how source-server metadata could be supplied to RackWare.

## Work and exploration

- Installed and troubleshot RackWare RMM on a Rocky Linux 8 VPC test environment.
- Worked through environment prerequisites and connectivity considerations.
- Investigated obtaining migration/wave input data through CLI export rather than manually using the GUI.
- Considered how discovery data could be adapted for RackWare input and reused across different infrastructures.

## Status and limitations

RackWare was not part of the confirmed working Ansible-to-Terraform migration pipeline. Project notes explicitly requested excluding RackWare from the primary workflow presentation because the integration was not fixed. A CLI-generated CSV approach was discussed, but exact CLI/template compatibility and teammate approval were still pending.

For a public portfolio, describe this as **exploratory integration and environment troubleshooting**, not a completed automated migration.

## Security

Do not publish:
- RackWare credentials or license details
- RMM endpoint addresses or internal hostnames
- SSH private keys
- Source-server inventory or migration wave files
- Customer-specific CSV exports
