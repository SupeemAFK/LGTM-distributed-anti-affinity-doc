# LGTM Anti-Affinity Guide

This GitOps repository configures anti-affinity for the LGTM stack so replicas are spread across Kubernetes nodes where it matters for availability.

Anti-affinity is configured in:

- `argocd/helm-values/gitops/loki-values.yaml`
- `argocd/helm-values/gitops/mimir-distributed-values.yaml`
- `argocd/helm-values/gitops/tempo-distributed-values.yaml`
- `argocd/k8s/manifests/grafana/grafana-admin-instance.yaml`

## Goal

The goal is to avoid running multiple replicas of the same critical component on the same node.

If one node fails, Kubernetes should not lose all replicas of an important LGTM component at the same time.

## Hard vs Soft Anti-Affinity

There are two types used here.

### Hard Anti-Affinity

Hard anti-affinity means Kubernetes must place matching pods on different nodes.

If there are not enough schedulable nodes, pods can stay `Pending`.

Use hard anti-affinity for components that are critical, stateful, or part of a replication/ring path.

Good for:

- Protecting active data
- Protecting quorum/ring availability
- Preventing one node failure from taking down too many replicas

Tradeoff:

- Requires enough worker nodes
- Can block scheduling if the cluster is too small

### Soft Anti-Affinity

Soft anti-affinity means Kubernetes prefers to place matching pods on different nodes, but it can still co-locate them if needed.

Use soft anti-affinity for stateless, cache, gateway, query, and background components.

Good for:

- Better spreading when nodes are available
- Avoiding ArgoCD sync failures due to strict scheduling
- Keeping services schedulable during node pressure

Tradeoff:

- Does not guarantee separation

## Current Policy

### Loki

| Component | Policy | Reason |
|---|---|---|
| `write` | Hard | Critical ingestion path with local write-ahead/data behavior. Replicas should survive a node failure independently. |
| `backend` | Hard | Handles important backend work in simple scalable mode, including compaction and ring-related services. |
| `read` | Soft | Stateless query/read path. Spread is useful, but scheduling should not be blocked. |
| `gateway` | Soft | Stateless NGINX entrypoint. Prefer spread, but allow co-location. |
| `resultsCache` | Soft | Cache only. Co-location affects performance, not correctness. |
| `chunksCache` | Soft | Cache only. Co-location affects performance, not correctness. |

### Mimir

| Component | Policy | Reason |
|---|---|---|
| `ingester` | Hard | Critical write path. Holds active series before shipping blocks. Must be protected from single-node failure. |
| `store_gateway` | Hard | Critical block read path and sharding/ring participant. Replicas should be separated. |
| `alertmanager` | Hard | Disabled currently, but if enabled it stores alertmanager state and should be spread. |
| `distributor` | Soft | Stateless write entrypoint. Prefer spread, but allow scheduling. |
| `querier` | Soft | Stateless query worker. |
| `query_frontend` | Soft | Stateless query frontend. |
| `query_scheduler` | Soft | Query coordination path. Important, but should remain schedulable. |
| `ruler` | Soft | Important rule evaluation path, but less sensitive than ingester/store-gateway. |
| `ruler_querier` | Soft | Optional/stateless ruler query path. |
| `ruler_query_frontend` | Soft | Optional/stateless ruler query frontend. |
| `ruler_query_scheduler` | Soft | Optional/stateless ruler query scheduler. |
| `compactor` | Soft | Background block maintenance. Important, but not live ingestion. |
| `chunks-cache` | Soft | Cache only. |
| `index-cache` | Soft | Cache only. |
| `metadata-cache` | Soft | Cache only. |
| `results-cache` | Soft | Cache only. |
| `gateway` | Soft | Stateless NGINX entrypoint. |

### Tempo

| Component | Policy | Reason |
|---|---|---|
| `ingester` | Hard | Critical trace ingestion path. Holds live traces/WAL before flushing to object storage. |
| `metricsGenerator` | Hard | Generates metrics from traces and uses local WAL paths. Spread protects generated-metrics availability. |
| `distributor` | Soft | Stateless ingestion entrypoint. |
| `compactor` | Soft | Background block maintenance. |
| `querier` | Soft | Stateless query worker. |
| `queryFrontend` | Soft | Stateless query frontend. |
| `memcached` | Soft | Cache only. |
| `gateway` | Soft | Stateless NGINX entrypoint. |

Note: the `tempo-distributed` Helm chart expects `affinity` values as string blocks, so Tempo uses:

```yaml
affinity: |
  podAntiAffinity:
    ...
```

Loki and Mimir use normal YAML maps:

```yaml
affinity:
  podAntiAffinity:
    ...
```

### Grafana

| Component | Policy | Reason |
|---|---|---|
| `grafana` | Hard | Two Grafana replicas should not both run on one node. This protects UI, API, and alerting availability. |

## Node Requirements

Hard anti-affinity requires enough schedulable nodes.

Examples:

- Loki `write` has `replicas: 3`, so it needs 3 nodes.
- Loki `backend` has `replicas: 3`, so it needs 3 nodes.
- Mimir `ingester` has `replicas: 2`, so it needs 2 nodes.
- Mimir `store_gateway` has `replicas: 2`, so it needs 2 nodes.
- Tempo `ingester` has `replicas: 2`, so it needs 2 nodes.
- Tempo `metricsGenerator` has `replicas: 2`, so it needs 2 nodes.
- Grafana has `replicas: 2`, so it needs 2 nodes.

If the cluster has fewer schedulable nodes than the replica count of a hard anti-affinity component, some pods will stay `Pending`.

## What To Do After Changing Values

Commit and push the GitOps changes:

```bash
cd /home/supeem/works/anti-affinity/ocop-ha-peem/argocd
git status
git add helm-values/gitops/loki-values.yaml \
  helm-values/gitops/mimir-distributed-values.yaml \
  helm-values/gitops/tempo-distributed-values.yaml \
  k8s/manifests/grafana/grafana-admin-instance.yaml
git commit -m "Add LGTM pod anti-affinity"
git push
```

Then refresh and sync in ArgoCD:

```bash
argocd app refresh loki
argocd app refresh mimir
argocd app refresh tempo
argocd app refresh grafana

argocd app sync loki
argocd app sync mimir
argocd app sync tempo
argocd app sync grafana
```

## How To Check It Works

Check that the applications are healthy and synced:

```bash
argocd app get loki
argocd app get mimir
argocd app get tempo
argocd app get grafana
```

Check pod placement:

```bash
kubectl get pods -n ocop-ha-loki -o wide
kubectl get pods -n ocop-ha-mimir -o wide
kubectl get pods -n ocop-ha-tempo -o wide
kubectl get pods -n ocop-ha-grafana -o wide
```

For hard anti-affinity, the same component should be on different nodes.

Useful checks:

```bash
kubectl get pods -n ocop-ha-loki -o wide | egrep 'loki-write|loki-backend'
kubectl get pods -n ocop-ha-mimir -o wide | egrep 'mimir-ingester|mimir-store-gateway'
kubectl get pods -n ocop-ha-tempo -o wide | egrep 'tempo-ingester|tempo-metrics-generator'
kubectl get pods -n ocop-ha-grafana -o wide | grep grafana
```

Check that affinity is rendered into the live pod spec:

```bash
kubectl get pod -n ocop-ha-loki -l app.kubernetes.io/component=write -o yaml | grep -A25 affinity
kubectl get pod -n ocop-ha-mimir -l app.kubernetes.io/component=ingester -o yaml | grep -A25 affinity
kubectl get pod -n ocop-ha-tempo -l app.kubernetes.io/component=ingester -o yaml | grep -A25 affinity
kubectl get pod -n ocop-ha-grafana -l app.kubernetes.io/name=grafana -o yaml | grep -A25 affinity
```

## If Pods Are Pending

Describe the pending pod:

```bash
kubectl describe pod -n <namespace> <pod-name>
```

If the event says the pod did not match pod anti-affinity rules, then the cluster does not have enough schedulable nodes for the hard anti-affinity rule.

Fix options:

- Add more worker nodes.
- Reduce replicas for that component.
- Change that component from hard anti-affinity to soft anti-affinity.

Do not change stateful critical components to soft unless you accept lower availability during node failure.

## Best Practice Summary

Use hard anti-affinity for components that hold active data, participate in replicated rings, or are required for HA.

Use soft anti-affinity for stateless components, caches, gateways, query paths, and background workers.

This gives a good balance:

- Strong protection for critical LGTM data paths
- Better pod spreading across nodes
- Less risk of ArgoCD sync getting blocked by non-critical components
