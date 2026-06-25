# CI/CD

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/Installing_OpenShift_on_Azure`](https://github.com/rseshi1/Installing_OpenShift_on_Azure)  
**Default branch:** `main`  
**Generated:** 2026-06-25 01:19 UTC

## Pipeline overview

```mermaid
flowchart LR
    A[Commit / PR] --> B[Checkout]
    B --> Test[Run tests]
    Test --> Deploy[Deploy / apply]
    Deploy --> Pages[Publish DeepWiki]
```

## Workflows

_No GitHub Actions workflows detected. This DeepWiki adds `.github/workflows/publish-deepwiki.yml` to publish this documentation._

## Other CI systems

- `openshift-ansible/roles/nickhammond.logrotate/.travis.yml`

## DeepWiki publishing

This repository includes `.github/workflows/publish-deepwiki.yml`, which builds
the MkDocs site and deploys it to **GitHub Pages** on push to `main`.
