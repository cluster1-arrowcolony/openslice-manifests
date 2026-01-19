# OpenSlice GitOps Manifests

This repository contains ColonyProcess manifests managed by osl-cli for ArgoCD/Kolony deployments.

## Structure

```
openslice/
└── <service-id>/
    └── colonyprocess.yaml
```

## Usage

Manifests are pushed via:
```bash
osl-cli gitops push --service-id <id>
```

ArgoCD watches this repo and syncs ColonyProcess CRs to the cluster.
