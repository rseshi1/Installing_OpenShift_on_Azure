# Code Structure

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/Installing_OpenShift_on_Azure`](https://github.com/rseshi1/Installing_OpenShift_on_Azure)  
**Default branch:** `main`  
**Generated:** 2026-06-25 01:19 UTC

## Directory layout

```text
Installing_OpenShift_on_Azure/
  bastionPrep.sh
  openshift-ansible/
    ansible.cfg
    inventory/
      dynamic/
        aws/
          group_vars/
            all/
              .gitkeep
        azure/
          ansible.cfg
          group_vars/
            all/
              .gitkeep
          none
        gcp/
          README.md
          ansible.cfg
          group_vars/
            all/
              00_defaults.yml
          hosts.py
          hosts.pyc
          hosts.pyo
          hosts.sh
          none
        injected/
          README.md
    playbooks/
      README.md
      adhoc/
        README.md
        bootstrap-fedora.yml
        create_pv/
          create_pv.yaml
          pv-template.j2
        docker_loopback_to_lvm/
          docker-storage-setup
          docker_loopback_to_direct_lvm.yml
          ops-docker-loopback-to-direct-lvm.yml
        docker_storage_cleanup/
          docker_storage_cleanup.yml
        grow_docker_vg/
          filter_plugins/
            grow_docker_vg_filters.py
            grow_docker_vg_filters.pyc
            grow_docker_vg_filters.pyo
          grow_docker_vg.yml
        sdn_restart/
          oo-sdn-restart.yml
        setupnfs.yml
        uninstall.yml
        uninstall_docker.yml
        uninstall_openshift.yml
      aws/
        BUILD_AMI.md
        OWNERS
        PREREQUISITES.md
        README.md
        openshift-cluster/
          accept.yml
          build_ami.yml
          install.yml
          prerequisites.yml
          provision.yml
          provision_dns.yml
          provision_elb.yml
          provision_iam_role.yml
          provision_install.yml
          provision_instance.yml
          provision_nodes.yml
          provision_s3.yml
          provision_sec_group.yml
          provision_ssh_keypair.yml
          provision_vpc.yml
          seal_ami.yml
          uninstall.yml
          uninstall_elb.yml
          uninstall_masters.yml
          uninstall_nodes.yml
          uninstall_prerequisites.yml
          uninstall_s3.yml
          uninstall_sec_group.yml
          uninstall_ssh_keypair.yml
          uninstall_vpc.yml
        provisioning-inventory.example.ini
        provisioning_vars.yml.example
      azure/
        BRANCH.md
        OWNERS
        README.md
        openshift-cluster/
          build_base_image.yml
          build_node_image.yml
          deprovision.yml
          files/
            get-node-logs
          group_vars/
            all/
              yum_repos.yml
          launch.yml
          provisioning_vars.yml.example
          tag_image_as_valid.yml
          tasks/
            create_blob_from_vm.yml
            create_image_from_vm.yml
            provision_instance.yml
            remove_yum.yml
            yum_certs.yml
      byo/
        README.md
        calico/
          legacy_upgrade.yml
          upgrade_versions.yml
        openshift-cluster/
          upgrades/
            README.md
            docker/
              upgrade.yml
            v3_11/
  … (3072 more entries)
```

## File type distribution

| Extension | Files | Lines |
| --- | --- | --- |
| .yml | 912 | 37188 |
| .py | 259 | 96029 |
| .pyc | 259 | 0 |
| .pyo | 259 | 0 |
| .yaml | 259 | 38654 |
| .json | 219 | 116836 |
| .j2 | 147 | 0 |
| (none) | 106 | 0 |
| .md | 80 | 6682 |
| .sh | 14 | 1228 |
| .conf | 11 | 214 |
| .example | 4 | 0 |
| .cfg | 3 | 131 |
| .retry | 2 | 0 |
| .service | 2 | 0 |
| .txt | 2 | 2 |
| .ini | 1 | 26 |
| .png | 1 | 0 |
| .html | 1 | 396 |
| .timer | 1 | 0 |

## Entry points

_No conventional entry point (main/app/index/server) detected. This may be a library, a notebook collection, or a documentation repo._

## Largest files

| File | Size |
| --- | --- |
| `openshift-ansible/roles/olm/files/rh-operators.configmap.yaml` | 575 KB |
| `openshift-ansible/roles/openshift_certificate_expiry/examples/cert-expiry-report-html.png` | 185 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_adm_router.py` | 109 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_adm_registry.py` | 94 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_adm_router.pyc` | 94 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_adm_router.pyo` | 94 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_adm_registry.pyo` | 78 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_adm_registry.pyc` | 78 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_adm_policy_user.py` | 74 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_adm_policy_group.py` | 73 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_volume.py` | 71 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_env.py` | 66 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_adm_policy_user.pyo` | 65 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_adm_policy_user.pyc` | 65 KB |
| `openshift-ansible/roles/lib_openshift/library/oc_scale.py` | 65 KB |

## Core modules

- `bastionPrep.sh`
- `openshift-ansible/inventory/dynamic/gcp/hosts.py`
- `openshift-ansible/inventory/dynamic/gcp/hosts.sh`
- `openshift-ansible/playbooks/adhoc/grow_docker_vg/filter_plugins/grow_docker_vg_filters.py`
- `openshift-ansible/playbooks/openstack/inventory.py`
- `openshift-ansible/playbooks/openstack/resources.py`
- `openshift-ansible/playbooks/openstack/scaleup_inventory.py`
- `openshift-ansible/roles/installer_checkpoint/callback_plugins/installer_checkpoint.py`
- `openshift-ansible/roles/lib_openshift/action_plugins/conditional_set_fact.py`
- `openshift-ansible/roles/lib_openshift/library/oc_adm_ca_server_cert.py`
- `openshift-ansible/roles/lib_openshift/library/oc_adm_csr.py`
- `openshift-ansible/roles/lib_openshift/library/oc_adm_manage_node.py`
- `openshift-ansible/roles/lib_openshift/library/oc_adm_policy_group.py`
- `openshift-ansible/roles/lib_openshift/library/oc_adm_policy_user.py`
- `openshift-ansible/roles/lib_openshift/library/oc_adm_registry.py`
- `openshift-ansible/roles/lib_openshift/library/oc_adm_router.py`
- `openshift-ansible/roles/lib_openshift/library/oc_atomic_container.py`
- `openshift-ansible/roles/lib_openshift/library/oc_clusterrole.py`
- `openshift-ansible/roles/lib_openshift/library/oc_configmap.py`
- `openshift-ansible/roles/lib_openshift/library/oc_csr_approve.py`
- `openshift-ansible/roles/lib_openshift/library/oc_edit.py`
- `openshift-ansible/roles/lib_openshift/library/oc_env.py`
- `openshift-ansible/roles/lib_openshift/library/oc_group.py`
- `openshift-ansible/roles/lib_openshift/library/oc_image.py`
- `openshift-ansible/roles/lib_openshift/library/oc_label.py`
- `openshift-ansible/roles/lib_openshift/library/oc_obj.py`
- `openshift-ansible/roles/lib_openshift/library/oc_objectvalidator.py`
- `openshift-ansible/roles/lib_openshift/library/oc_process.py`
- `openshift-ansible/roles/lib_openshift/library/oc_project.py`
- `openshift-ansible/roles/lib_openshift/library/oc_pvc.py`
