# GitHub Publication: Security and Secret-Handling Checklist

Use this checklist before pushing any Ansible, Python, Terraform, inventory, or log files to GitHub.

## Never commit

- IBM Cloud API keys or IAM access tokens
- Passwords, private SSH keys, certificates, or kubeconfig credentials
- `.env` files containing real values
- Customer account IDs, resource IDs, hostnames, IP addresses, or internal DNS names
- Raw discovery JSON containing customer infrastructure inventory
- Terraform state (`*.tfstate`, `*.tfstate.*`), plan files, crash logs, or saved credentials
- Ansible vault passwords or decrypted vault content
- Shell history, debug dumps, or terminal logs that expose secrets

## Credential pattern

Prefer an environment variable or a dedicated secret manager. For local development, use a private environment file that is excluded from Git.

Example placeholder only:

```bash
export IBM_CLOUD_API_KEY="REPLACE_WITH_SECRET_FROM_SECURE_STORE"
```

Ansible tasks should read the value from the environment or a protected secret mechanism. Do not hardcode the value in YAML.

Example pattern:

```yaml
- name: Confirm IBM Cloud API key is available
  ansible.builtin.assert:
    that:
      - lookup('ansible.builtin.env', 'IBM_CLOUD_API_KEY') | length > 0
    fail_msg: "Set IBM_CLOUD_API_KEY in the execution environment."
  no_log: true
```

This snippet checks that a value exists; it does not perform IBM Cloud authentication.

## Suggested `.gitignore`

```gitignore
# Secrets and local configuration
.env
.env.*
!.env.example
*.pem
*.key
*.p12
*.pfx
secrets/
vault-password-file

# Ansible
*.retry
*.log
inventory/host_vars/*secret*
inventory/group_vars/*secret*

# Terraform
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
terraform.tfvars
*.auto.tfvars
!terraform.tfvars.example

# Generated/customer-specific discovery data
ansible-output.json
discovery_output.json
discovery.json
customer_input.json
```

Adjust ignore rules if you intentionally maintain sanitized example fixtures. Never unignore real customer data.

## Scan before publishing

1. Search the repository for likely secret assignments:
   ```bash
   grep -RniE 'api[_-]?key|token|password|secret|BEGIN .*PRIVATE KEY' .
   ```
2. Inspect all YAML, JSON, Python, Terraform, shell scripts, logs, and screenshots.
3. Run a secret scanner such as Gitleaks:
   ```bash
   gitleaks detect --source . --redact
   ```
4. Review `git status` and `git diff --cached` before committing.
5. If a secret was ever committed, deleting it from the latest file is not enough. Revoke/rotate it and clean the Git history as appropriate.

## Safe examples

Use obviously fake placeholders such as:
- `REPLACE_WITH_IBM_CLOUD_API_KEY`
- `example-vsi-id`
- `192.0.2.10` (documentation-only IP range)
- `example.internal`

Do not use actual account, host, resource, or network values as examples.
