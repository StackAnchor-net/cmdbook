# Import and move

Bring existing infrastructure under management, move resources between addresses, and force recreations — the day-to-day surgery around `terraform state`.

## Import existing resources

### Generate configuration for resources matched by import blocks

```bash
terraform plan -generate-config-out=<file.tf>
```

!!! info "Terraform 1.5+"
    Writes generated HCL for each resource listed in an `import` block that has no configuration yet. Review the generated file before committing it.

### Import a resource using variables

```bash
terraform import -var-file=<file.tfvars> <address> <id>
```

### Import without prompting for variables

```bash
terraform import -input=false <address> <id>
```

### Import several resources in a loop

```bash
for id in <id-1> <id-2>; do terraform import <address> "$id"; done
```

### Back up the state before surgery

```bash
terraform state pull > <backup.tfstate>
```

## Move and rewrite state

### Move a resource to a new address, keeping a backup

```bash
terraform state mv -backup=<backup-path> <source-address> <destination-address>
```

### Rewrite the provider recorded for resources in the state

```bash
terraform state replace-provider <original-provider> <new-provider>
```

### ⚠ Overwrite the remote state with a local file

```bash
terraform state push <file.tfstate>
```

!!! warning "Destructive"
    Replaces the shared remote state wholesale. Anyone else's changes since your last `state pull` are lost, and the operation takes the state lock while it runs.

## Force a recreation

### Replace a resource on the next apply

```bash
terraform apply -replace=<address>
```

### Mark a resource as tainted (legacy)

```bash
terraform taint <address>
```

!!! info "Prefer -replace"
    `taint` is deprecated; `terraform apply -replace=<address>` does the same without mutating the state file first.

### Clear the taint from a resource (legacy)

```bash
terraform untaint <address>
```

Commands adapted from the [Terraform CLI: state](https://developer.hashicorp.com/terraform/cli/commands/state) and [import](https://developer.hashicorp.com/terraform/cli/commands/import) reference by HashiCorp.