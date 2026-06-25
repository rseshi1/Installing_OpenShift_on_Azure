# Deployment

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/Installing_OpenShift_on_Azure`](https://github.com/rseshi1/Installing_OpenShift_on_Azure)  
**Default branch:** `main`  
**Generated:** 2026-06-25 01:19 UTC

## Deployment model

Workloads are deployed to **Kubernetes** by applying the manifests in this repository (`kubectl apply`).

```mermaid
graph TD
    Dev["Developer"] --> Repo["Git repository"]
    Repo --> K8s["Kubernetes cluster"]
```

## Build process

- No standard build tooling detected — see README for manual steps.

## Deployment artifacts

| Type | Files |
| --- | --- |
| Kubernetes manifests | `openshift-ansible/playbooks/openshift-master/private/files/shared_resource_viewer_role.yaml`, `openshift-ansible/roles/openshift_cluster_monitoring_operator/files/cluster-monitoring-operator.yaml`, `openshift-ansible/roles/openshift_monitor_availability/files/prometheus-k8s-role-binding.yaml`, `openshift-ansible/roles/openshift_monitor_availability/files/monitor-app-create.yaml`, `openshift-ansible/roles/openshift_monitor_availability/files/prometheus-k8s-role.yaml`, `openshift-ansible/roles/openshift_buildoverrides/vars/main.yml`, `openshift-ansible/roles/openshift_node_group/files/sync-images.yaml`, `openshift-ansible/roles/openshift_node_group/files/sync.yaml` |

## Promotion / environments

Environment promotion is inferred from CI/CD configuration. Review
[`.github/workflows`](https://github.com/rseshi1/Installing_OpenShift_on_Azure/tree/main/.github/workflows)
(none present) for the authoritative process.
