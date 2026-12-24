---
name: terraform-pro
description: Manage infrastructure with Terraform safely: modules, remote state and locking, plan review, and drift control. Use when writing, reviewing, or debugging Terraform/OpenTofu configurations.
category: github-and-devops
---

# Terraform Pro

## Overview

Terraform is a state machine for real infrastructure: the plan is the product,
and state is a database you must protect. Most incidents come from applying
an unreviewed plan, editing state by hand, or modules that hide destructive
changes behind innocent variable renames.

## When to use

- Writing or reviewing Terraform/OpenTofu for AWS, GCP, Azure, Cloudflare.
- Debugging plan diffs, state lock errors, or provider version upgrades.
- Designing modules, environments, and remote backends.
- Importing existing resources or refactoring with moved blocks.

## Core concepts

- **State is production data.** Remote backend with locking and versioning
  (S3 + DynamoDB, GCS, Terraform Cloud); never commit local state, never
  hand-edit it outside `terraform state` commands with a backup.
- **Plan before apply, always.** CI runs `terraform plan` on the PR and a
  human reads destroys/replacements before merge; apply the saved plan file.
- **Modules are APIs.** Small, versioned modules with typed variables,
  validation blocks, and outputs; breaking changes bump the version.
- **Pin everything.** `required_version` and provider versions with the
  lock file committed; upgrade providers deliberately, one at a time.
- **Moved and removed blocks** for refactors, so renaming a resource does
  not destroy and recreate it.
- **Secrets stay out.** Sensitive variables, no secrets in state-adjacent
  outputs, and remember state itself contains sensitive values.

## Practical workflow

1. One root module per environment/account boundary; shared code in modules.
2. `terraform fmt -check`, `validate`, and tflint in CI on every PR.
3. Plan in CI, post the plan summary on the PR, apply from CI on merge
   with the exact saved plan.
4. Import existing infra with `import` blocks, then remove them once the
   plan is clean.
5. Schedule drift detection: a nightly plan that alerts on non-empty diffs.

## Common pitfalls

- Applying from a laptop against shared state while CI also applies.
- `count` on a list that reorders, recreating every resource; use
  `for_each` with stable keys.
- Renaming resources/modules without `moved` blocks (destroy + recreate).
- Broad IAM in the apply role because scoping it felt slow.
- Ignoring replacement (`-/+`) lines in a long plan.

## Checklist

- [ ] Remote state with locking + versioning; lock file committed
- [ ] CI plans on PRs; apply uses the reviewed saved plan
- [ ] Provider and Terraform versions pinned
- [ ] `for_each` with stable keys; moved blocks for renames
- [ ] No secrets in code or outputs; state access restricted
