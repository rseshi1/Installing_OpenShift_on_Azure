# Infrastructure

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/Installing_OpenShift_on_Azure`](https://github.com/rseshi1/Installing_OpenShift_on_Azure)  
**Default branch:** `main`  
**Generated:** 2026-06-25 01:19 UTC

## Infrastructure-as-Code

_No Terraform detected._

## Kubernetes

- `openshift-ansible/playbooks/openshift-master/private/files/shared_resource_viewer_role.yaml`
- `openshift-ansible/roles/openshift_cluster_monitoring_operator/files/cluster-monitoring-operator.yaml`
- `openshift-ansible/roles/openshift_monitor_availability/files/prometheus-k8s-role-binding.yaml`
- `openshift-ansible/roles/openshift_monitor_availability/files/monitor-app-create.yaml`
- `openshift-ansible/roles/openshift_monitor_availability/files/prometheus-k8s-role.yaml`
- `openshift-ansible/roles/openshift_buildoverrides/vars/main.yml`
- `openshift-ansible/roles/openshift_node_group/files/sync-images.yaml`
- `openshift-ansible/roles/openshift_node_group/files/sync.yaml`
- `openshift-ansible/roles/openshift_node_group/files/sync-policy.yaml`
- `openshift-ansible/roles/openshift_logging_fluentd/files/logging_priority_class.yaml`
- `openshift-ansible/roles/etcd/files/etcd.yaml`
- `openshift-ansible/roles/openshift_service_catalog/tasks/generate_certs.yml`
- `openshift-ansible/roles/openshift_service_catalog/files/kubesystem_roles_bindings.yml`
- `openshift-ansible/roles/openshift_service_catalog/files/openshift_catalog_clusterroles.yml`
- `openshift-ansible/roles/openshift_service_catalog/files/kubeservicecatalog_roles_bindings.yml`
- `openshift-ansible/roles/openshift_metering/files/operator/metering-operator-service-account.yaml`
- `openshift-ansible/roles/openshift_metering/files/operator/metering-operator-role.yaml`
- `openshift-ansible/roles/openshift_metering/files/operator/metering-operator-rolebinding.yaml`
- `openshift-ansible/roles/openshift_metering/files/operator/metering.yaml`
- `openshift-ansible/roles/openshift_metering/files/operator/metering-operator-deployment.yaml`
- `openshift-ansible/roles/openshift_metering/files/crds/prestotable.crd.yaml`
- `openshift-ansible/roles/openshift_metering/files/crds/scheduledreport.crd.yaml`
- `openshift-ansible/roles/openshift_metering/files/crds/reportgenerationquery.crd.yaml`
- `openshift-ansible/roles/openshift_metering/files/crds/report.crd.yaml`
- `openshift-ansible/roles/openshift_metering/files/crds/storagelocation.crd.yaml`
- `openshift-ansible/roles/openshift_metering/files/crds/reportprometheusquery.crd.yaml`
- `openshift-ansible/roles/openshift_metering/files/crds/reportdatasource.crd.yaml`
- `openshift-ansible/roles/openshift_metering/files/crds/metering.crd.yaml`
- `openshift-ansible/roles/openshift_logging_eventrouter/files/eventrouter-template.yaml`
- `openshift-ansible/roles/openshift_storage_glusterfs/files/glusterfs-template.yml`
- `openshift-ansible/roles/openshift_storage_glusterfs/files/heketi-template.yml`
- `openshift-ansible/roles/openshift_storage_glusterfs/files/gluster-s3-pvcs-template.yml`
- `openshift-ansible/roles/openshift_storage_glusterfs/files/gluster-s3-template.yml`
- `openshift-ansible/roles/openshift_storage_glusterfs/files/deploy-heketi-template.yml`
- `openshift-ansible/roles/openshift_storage_glusterfs/files/glusterblock-provisioner.yml`
- `openshift-ansible/roles/openshift_cloud_provider/files/vsphere-svc.yml`
- `openshift-ansible/roles/openshift_cluster_autoscaler/files/clusterrole.yml`
- `openshift-ansible/roles/openshift_cluster_autoscaler/files/role.yml`
- `openshift-ansible/roles/cockpit-ui/files/registry-console.yaml`
- `openshift-ansible/roles/olm/files/rh-operators.catalogsource.yaml`

## Containers

_No container definitions detected._

## Configuration files

- `openshift-ansible/ansible.cfg`
- `openshift-ansible/inventory/dynamic/azure/ansible.cfg`
- `openshift-ansible/inventory/dynamic/gcp/ansible.cfg`
- `openshift-ansible/playbooks/aws/provisioning-inventory.example.ini`
- `openshift-ansible/roles/calico_node/files/calico.conf`
- `openshift-ansible/roles/container_runtime/templates/registries.conf`
- `openshift-ansible/roles/openshift_gcp/files/partition.conf`
- `openshift-ansible/roles/openshift_logging_fluentd/files/secure-forward.conf`
- `openshift-ansible/roles/openshift_logging_mux/files/fluent.conf`
- `openshift-ansible/roles/openshift_logging_mux/files/secure-forward.conf`
- `openshift-ansible/roles/openshift_node/tasks/files/override.conf`
- `openshift-ansible/roles/tuned/templates/openshift-control-plane/tuned.conf`
- `openshift-ansible/roles/tuned/templates/openshift-node/tuned.conf`
- `openshift-ansible/roles/tuned/templates/openshift/tuned.conf`
- `openshift-ansible/roles/tuned/templates/recommend.conf`

## Topology

```mermaid
graph TD
    Dev["Developer"] --> Repo["Git repository"]
    Repo --> K8s["Kubernetes cluster"]
```
