# Ansible: IBM Cloud Classic Discovery and Prechecks

## Purpose

Document the Ansible automation used to inventory IBM Cloud Classic resources and prepare structured migration metadata for a Classic-to-VPC workflow.

## Playbook names recorded in project notes

- `discovery_precheck.yaml` — discovery and precheck workflow, with a `discovery_output.json` artifact.
- `classic_metadata.yml` — Classic metadata collection with an `ansible-output.json` artifact.
- `classic_vsi_create.yml` — earlier VSI metadata discovery work.

These names reflect project notes and iterations. Confirm the current canonical filenames in the source repository before publishing corresponding code.

## Discovery scope

| Resource | Information captured / intended |
|---|---|
| VSI | Instance identifiers, hostname, CPU, memory, OS/image and network metadata where available |
| Block storage | Volume metadata and attachment/audit information |
| File storage | File volume metadata |
| Load balancer | Load balancer metadata and network-facing configuration |
| Security groups | Security group metadata and rules |
| Subnets | Subnet metadata and network relationships |
| VLANs | VLAN inventory and associated network metadata |

## Execution pattern

The documented execution pattern is:

1. Run the playbook from a secured automation host.
2. Authenticate to IBM Cloud using a protected API key.
3. Query Classic resources through IBM Cloud CLI commands.
4. Parse command output as JSON.
5. Build normalized Ansible facts/variables for each resource category.
6. Run the configured prechecks and record status/findings.
7. Write the discovery result to a JSON file.
8. Print a concise human-readable report.

Illustrative command pattern (use the actual playbook name in your checkout):

```bash
ansible-playbook discovery_precheck.yaml
```

Do not place a real API key in the command line, playbook, inventory, or shell history.

## Precheck categories

The project discussed the following checks:

| Check | Goal | Suggested result |
|---|---|---|
| OS compatibility | Identify operating systems that may not be supported by the target | PASS / WARNING / FAIL |
| Disk capacity | Check available capacity against migration requirements | PASS / WARNING / FAIL |
| Kernel version | Identify older or unsupported kernels | PASS / WARNING |
| SSH/RDP connectivity | Confirm required management access | PASS / FAIL |
| CPU and RAM | Compare source sizing with target profile options | PASS / WARNING |
| Resource state | Flag stopped, transitional, or otherwise unsuitable resources | PASS / WARNING / FAIL |

A check should only be marked implemented after confirming it exists in the actual playbook and has been tested. The list above records the intended framework scope, not a claim that every check was completed.

## Output contract

The output is intended to be machine-readable and consumable by a later transformation step. Suggested top-level structure:

```json
{
  "metadata": {
    "source_platform": "IBM Cloud Classic",
    "target_platform": "IBM Cloud VPC"
  },
  "compute_targets": [],
  "storage_audit": [],
  "network_lb_audit": [],
  "security_groups": [],
  "precheck_status": "REVIEW_REQUIRED",
  "precheck_findings": []
}
```

This is a **documentation example**, not a copy of the original generated output. Populate it from actual discovery results and avoid committing customer inventory.

## Execution evidence recorded

A recorded discovery run reported:
- 16 VSIs
- 2 block volumes
- 1 file volume
- 1 load balancer
- 5 security groups
- 22 subnets
- 16 VLANs
- Overall precheck result: PASS
- No failed discovery items in that run

These are historical test-run counts, not live inventory. Re-run discovery in an authorized environment before using any counts in operational decisions.

## Known implementation notes

- A final human-readable report initially encountered a Jinja loop-closing issue; a later approach used a registered report result and printed its `stdout_lines`.
- A prior static-inventory proof of concept was used. A dynamic-inventory/customer-input design was discussed, but should not be presented as completed without source verification.
- Ensure missing or empty CLI results are handled explicitly rather than allowing undefined variables to break the play.
