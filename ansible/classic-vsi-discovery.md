# Ansible: Classic VSI Metadata Discovery

## Purpose

Capture metadata for IBM Cloud Classic virtual server instances (VSIs) so that migration planning and target sizing can be performed from a consistent inventory.

## Recorded work

Project notes and execution logs describe a VSI discovery playbook that:
- Authenticates to IBM Cloud.
- Retrieves a VSI list.
- Iterates over discovered instances to retrieve detailed metadata.
- Builds a normalized VSI inventory.
- Writes migration metadata to JSON for downstream use.

The playbook name `classic_vsi_create.yml` appears in the project history, although the documented function was Classic VSI metadata collection. Confirm the current filename and behavior in source before publishing it.

## Example CLI discovery pattern

The project used IBM Cloud CLI commands in the `ibmcloud sl` command family, including VSI list/detail and VLAN inventory operations. Exact command options can vary by CLI/plugin version.

Illustrative commands:

```bash
ibmcloud sl vs list --output json
ibmcloud sl vs detail <VSI_ID> --output json
ibmcloud sl vlan list --output json
```

These examples use placeholders. Check the installed IBM Cloud CLI and SoftLayer plugin help output for the supported syntax in your environment.

## Metadata fields

Fields discussed or visible in discovery output include:
- VSI identifier
- Hostname
- Datacenter / location
- CPU allocation
- Memory allocation
- Primary private/backend IP metadata
- Public IP metadata, when present
- Domain and status metadata
- OS/image details, where returned by the detail operation

Do not publish real hostnames, IP addresses, customer names, account identifiers, or VSI IDs from operational logs.

## Reliability considerations

- Check the CLI return code before parsing stdout.
- Treat empty output as a valid empty inventory where appropriate.
- Use `from_json` only after validating that output is valid JSON.
- Keep IDs as strings if downstream tooling expects string identifiers.
- Avoid relying on positional fields in CLI output.
- Separate raw API/CLI output from normalized migration metadata.
- Log counts and task status, not sensitive inventory values.

## Status

The VSI discovery workflow is supported by recorded execution output. Dynamic inventory generation and a generalized customer-input file were discussed as design directions; do not label them complete unless confirmed in the repository.
