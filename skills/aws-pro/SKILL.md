---
name: aws-pro
description: Professional AWS work: IAM least privilege, VPC and networking, compute choices, storage, cost control, and safe infrastructure as code. Use when designing, reviewing, or debugging AWS infrastructure.
category: github-and-devops
---

# AWS Pro

## Overview

AWS rewards boring, explicit infrastructure: least-privilege IAM,
private subnets by default, everything in code, and cost alarms before
the first bill surprises anyone. Professional AWS work is mostly
discipline around blast radius: what can this credential do, what can
reach this resource, and what happens when this region or AZ fails.

## When to use

- Designing or reviewing AWS architecture for an app or service.
- Debugging IAM denials, VPC reachability, or unexpected bills.
- Choosing compute (Lambda, ECS/Fargate, EC2, App Runner) and storage.
- Writing or reviewing Terraform, CDK, or CloudFormation.

## Core concepts

- IAM: roles over long-lived keys, least privilege scoped to specific
  resource ARNs, permission boundaries for anything that creates
  resources. `Action: *` or `Resource: *` in a policy is a finding,
  not a shortcut. Deny statements and SCPs are guardrails, not design.
- Networking: public subnets only for load balancers and NAT; app and
  data tiers private. Security groups reference other security groups,
  not broad CIDRs. Every open `0.0.0.0/0` needs a written reason.
- Compute choice is an operations choice: Lambda for event-driven and
  spiky work, Fargate for steady containers without servers, EC2 only
  when you truly need the machine. Managed beats self-run by default.
- Data: S3 with Block Public Access on, versioning and lifecycle rules
  set, encryption by default. RDS/Aurora with automated backups and a
  tested restore; a backup never restored is a hope, not a backup.
- Everything in infrastructure as code, state in a locked remote
  backend, changes through plan/review/apply in CI. Console clicks
  are incidents waiting to be forgotten.

## Workflow

1. Draw the data flow and trust boundaries first: who calls what,
   where secrets live (Secrets Manager/SSM), and what must never be
   public.
2. Pick managed services, then size for the real load with headroom;
   set budgets and billing alarms in the same change that creates
   resources.
3. Write the IaC, read the plan like a diff, and apply from CI with a
   role assumed via OIDC, never stored access keys.
4. Tag everything (owner, environment, cost centre) so the bill and
   the cleanup both have names attached.
5. Verify from outside: can the internet reach only what it should,
   do logs and metrics show the golden signals, does the alarm fire
   on a test failure.
6. Run a restore drill and a credential-rotation drill before calling
   it production.

## Pitfalls

- NAT gateways and cross-AZ traffic quietly dominating the bill;
  VPC endpoints for S3/DynamoDB are free and remove both.
- Lambda timeouts and retries duplicating side effects; make handlers
  idempotent and give queues a dead-letter queue with an alarm.
- Security group rules added "temporarily" for debugging and never
  removed; expire them in the same PR that adds them.
- Single-AZ data tier behind a multi-AZ app tier; the failure mode is
  the whole system, not the tier you scaled.
- Secrets in environment variables committed to repos or baked into
  images; fetch at runtime from Secrets Manager with rotation on.
- Deleting resources by hand that IaC owns, causing drift the next
  apply "fixes" by recreating something in production.

## Testing and quality

- Policy-check IaC in CI (Checkov, tfsec, cfn-lint) and fail on public
  buckets, open security groups, and wildcard IAM.
- Test IAM policies with the policy simulator or Access Analyzer
  before shipping, especially deny logic.
- Review Cost Explorer monthly per tag; unused EBS volumes, idle load
  balancers, and old snapshots are the usual waste.
