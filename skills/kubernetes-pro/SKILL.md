---
name: kubernetes-pro
description: Run production Kubernetes: workloads, services, ingress, config, and troubleshooting. Use when writing manifests, Helm charts, or debugging a cluster.
category: github-and-devops
---

# Kubernetes Pro

## Overview

Kubernetes is a reconciliation engine: you declare desired state, controllers
make reality match. Production skill is writing declarations that stay true
under failure: right resource limits, honest health probes, and rollouts that
can be undone. This skill covers the 90 percent of clusters that is workloads,
networking, and config.

## When to use

- Writing or reviewing manifests, Helm charts, or kustomize overlays.
- Debugging pods that crash, pending pods, or services that route nowhere.
- Setting up ingress, TLS, autoscaling, or config/secrets management.
- Planning rollouts, rollbacks, and resource budgets.

## Core concepts

- **Pods are cattle.** Never manage bare pods; use Deployments for stateless,
  StatefulSets for stable identity/storage, Jobs/CronJobs for batch. Anything
  you cannot delete and recreate safely is designed wrong.
- **Requests and limits are scheduling truth.** Requests reserve capacity;
  limits cap usage. Set both from measured usage, not guesses. No requests
  means the scheduler is blind and noisy neighbors win.
- **Probes must mean something.** Readiness gates traffic, liveness restarts.
  A liveness probe that checks a database will restart-loop your app during a
  database outage. Liveness checks the process; readiness checks dependencies.
- **Services select by label.** A Service with no endpoints almost always means
  label/selector mismatch or no ready pods. `kubectl get endpoints` is the
  first debug step, not the last.
- **Config and secrets are separate.** ConfigMaps for plain config, Secrets
  for credentials (base64 is encoding, not encryption: restrict RBAC and enable
  encryption at rest). Inject as env or files; restart pods to pick up changes
  unless the app watches for them.
- **Ingress is one door.** One ingress controller, TLS via cert-manager,
  host/path rules reviewed like code. Debug order: DNS, ingress, service,
  endpoints, pod.
- **Namespaces are blast-radius boundaries.** One namespace per app or team,
  resource quotas per namespace, network policies default-deny where feasible.

## Workflow

1. Manifests in git, applied by CI or GitOps (Argo CD/Flux), never by hand.
2. `kubectl diff` before apply; server-side dry-run for validation.
3. Rollout: watch `kubectl rollout status`, keep the previous ReplicaSet for
   instant `rollout undo`.
4. Debug ladder: `get pods` (status), `describe` (events), `logs --previous`
   (crashed container), `exec` last.

## Troubleshooting quick map

- `CrashLoopBackOff`: app exits; read previous logs, check config/secrets.
- `ImagePullBackOff`: wrong tag, private registry, missing pull secret.
- `Pending`: no node fits requests, taints, or unbound PVC.
- `OOMKilled`: memory limit below real usage; raise limit or fix the leak.
- Service timeouts: endpoints empty, readiness failing, or network policy.

## Pitfalls

- `latest` image tags make rollbacks and audits impossible; pin digests/tags.
- Running as root with a writable filesystem by default; set securityContext.
- One giant Helm values file per environment drifting apart; share a base.
- HPA on CPU alone for I/O-bound apps; scale on the real bottleneck metric.
- Editing live objects with kubectl and forgetting git now disagrees.

## Checklist

- [ ] Requests/limits set from measurements, probes honest
- [ ] Image tags pinned, rollout undo tested
- [ ] Secrets via Secret objects with tight RBAC, never in git plaintext
- [ ] Ingress TLS automated, DNS and endpoints verified
- [ ] Manifests in git and applied by automation
