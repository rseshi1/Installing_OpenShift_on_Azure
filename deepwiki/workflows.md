# Workflows

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/Installing_OpenShift_on_Azure`](https://github.com/rseshi1/Installing_OpenShift_on_Azure)  
**Default branch:** `main`  
**Generated:** 2026-06-25 01:19 UTC

## Key workflows

This page describes the principal end-to-end workflows of the project, derived
from detected entry points, scripts and automation.

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Repo as Repository
    participant CI as CI/CD
    participant Env as Target Environment
    Dev->>Repo: git push / pull request
    Repo-->>Dev: review & merge (no CI detected)
```

## Developer workflow

1. Clone the repository and review [`README`](https://github.com/rseshi1/Installing_OpenShift_on_Azure).
2. Install dependencies — see [Dependencies](dependencies.md).
3. Make changes in the relevant component (see [Code Structure](code-structure.md)).
4. Run tests — see [Testing](testing.md).
5. Open a pull request; CI runs — see [CI/CD](ci-cd.md).

## Automation workflows

_No GitHub Actions workflows detected in `.github/workflows/`._

## Operational scripts

- `bastionPrep.sh`
- `openshift-ansible/inventory/dynamic/gcp/hosts.sh`
- `openshift-ansible/roles/openshift_node/files/clean-up-crio-pods.sh`
- `openshift-ansible/roles/openshift_node/files/networkmanager/99-origin-dns.sh`
- `openshift-ansible/roles/lib_utils/src/test/generate-and-run-tests.sh`
- `openshift-ansible/roles/openshift_logging/files/generate-jks.sh`
- `openshift-ansible/roles/lib_openshift/src/test/generate-and-run-tests.sh`
- `openshift-ansible/roles/openshift_examples/examples-sync.sh`
- `openshift-ansible/roles/openshift_gcp/files/bootstrap-script.sh`
- `openshift-ansible/roles/openshift_gcp/templates/inventory.j2.sh`
- `openshift-ansible/roles/openshift_gcp/templates/provision_ssh.j2.sh`
- `openshift-ansible/roles/openshift_gcp/templates/remove.j2.sh`
- `openshift-ansible/roles/openshift_gcp/templates/provision.j2.sh`
- `openshift-ansible/roles/openshift_gcp/templates/dns.j2.sh`
