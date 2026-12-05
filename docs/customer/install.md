# Install, upgrade and uninstall

This page covers the Helm chart `oci://ghcr.io/zyvorai/charts/zeus-os`, version 0.3.0, the only chart version published so far.

## Prerequisites

| You need | Notes |
|----------|-------|
| A Kubernetes cluster with **amd64** nodes | The published image `ghcr.io/zyvorai/zeus-os-web:0.3.0` is built for `linux/amd64` only. There is no arm64 image. |
| [KubeVirt](https://kubevirt.io), in phase `Deployed` | Zeus OS operates KubeVirt; it does not install it. Tested on a single-node k3s cluster with KubeVirt v1.10.0. |
| [CDI](https://github.com/kubevirt/containerized-data-importer) | For importing and uploading disk images. Tested with CDI v1.67.0. |
| A StorageClass | For VM disks, and for the Zeus OS data volume (see below). |
| `helm` 3.8 or later and `kubectl` | 3.8 is the first Helm release with OCI chart support on by default. Upgrades as written below need 3.14 or later. |
| Permission to create cluster-wide roles | The chart installs a ClusterRole and a ClusterRoleBinding. |
| Network access to `ghcr.io` | Or mirror the chart and image first: [Air-gapped install](../AIR_GAPPED_INSTALL.md). |

Commands to install KubeVirt, CDI, the optional snapshot support, `kubectl` and `helm`: [Install the dependencies](https://github.com/zyvorai/zeus-os#install-the-dependencies).

The pod requests 100m CPU and 128Mi of memory and is limited to 500m and 256Mi.

Optional: a CSI VolumeSnapshotClass (VM snapshots that include disks), Velero (backups), Prometheus (history), Cilium, and an OIDC, SAML or LDAP provider.

Check the cluster before installing:

```bash
kubectl get nodes -L kubernetes.io/arch
kubectl get kubevirt -A
kubectl get crd datavolumes.cdi.kubevirt.io
kubectl get storageclass
```

## What you can download today

| Item | Available |
|------|-----------|
| Helm chart `oci://ghcr.io/zyvorai/charts/zeus-os` 0.3.0 | Yes, public |
| Container image `ghcr.io/zyvorai/zeus-os-web` 0.3.0 (web dashboard and API) | Yes, public, amd64 |
| Linux binary bundle, Mac app DMG | Not attached to a release in this repository at present. Ask [sales@zyvor.dev](mailto:sales@zyvor.dev). |
| Terminal UI (`zeus-os`) and CLI (`zeus-os-cli`) | **Not published.** The image and the 0.3.0 binary bundle contain only the web server, `zeus-os-web`. Ask [sales@zyvor.dev](mailto:sales@zyvor.dev). Everything else on this page works without them. |

There are no signatures or SBOM files for the chart or image yet.

## Install

Generate the admin password (needs `openssl`) and install:

```bash
ZEUS_ADMIN_PASSWORD="$(openssl rand -hex 16)"
helm install zeus-os oci://ghcr.io/zyvorai/charts/zeus-os --version 0.3.0 \
  --namespace zeus-os --create-namespace \
  --set config.dataVolumeType=pvc \
  --set-string config.localAuth.adminPassword="$ZEUS_ADMIN_PASSWORD"
echo "admin password: $ZEUS_ADMIN_PASSWORD"   # store it in your password manager
```

`config.dataVolumeType=pvc` keeps users, sessions, tokens and history on a PersistentVolumeClaim (`zeus-os-data`, 5Gi, default StorageClass; set `config.dataVolumeStorageClass` to choose another). Keep it: with the 0.3.0 chart's default (`hostPath`) the server cannot write to its data directory on a fresh node, fails with `Permission denied` while creating the user store, and does not start.

Verify and open the dashboard:

```bash
kubectl -n zeus-os rollout status deployment/zeus-os
kubectl -n zeus-os port-forward svc/zeus-os 5050
# open https://localhost:5050 and sign in as admin with the password you generated
```

The certificate is self-signed unless you supply one, so the browser warns. For other ways to expose the service and for your own certificate see [Admin basics](admin-basics.md).

## Upgrade

No chart newer than 0.3.0 has been published. When one is:

1. Back up Zeus OS state (the data volume above).
2. Note the values you set: `helm -n zeus-os get values zeus-os`.
3. Upgrade, keeping them and taking the new version's defaults for everything else (needs Helm 3.14 or later):

```bash
helm upgrade zeus-os oci://ghcr.io/zyvorai/charts/zeus-os --version NEW_VERSION \
  --namespace zeus-os --reset-then-reuse-values
kubectl -n zeus-os rollout status deployment/zeus-os
```

Do not use `--reuse-values`: it also keeps old defaults you never set. Upgrading from 0.3.0 that way leaves the cluster-wide Secret read permission (`rbac.helmReleases`, on by default in 0.3.0) in place.

What has been checked: re-running this upgrade on 0.3.0 kept the generated TLS certificate. An upgrade between two different versions has not been tested, because only one exists.

With 0.3.0, the server sets the `admin` password back to `config.localAuth.adminPassword` when it starts. If you change that password in the dashboard, update the Helm value too.

## Uninstall

```bash
helm uninstall zeus-os --namespace zeus-os
```

This removes the server and its cluster roles. Your virtual machines, disks and VM snapshots stay; KubeVirt and CDI are not touched.

Helm deliberately keeps these, so that a reinstall finds its state:

- the PersistentVolumeClaim `zeus-os-data`
- the Secret `zeus-os-mfa-secrets`

To remove Zeus OS data for good (this cannot be undone):

```bash
kubectl -n zeus-os delete pvc zeus-os-data
kubectl -n zeus-os delete secret zeus-os-mfa-secrets
```

If you installed with the `hostPath` data volume, also delete `/var/lib/zeus-os-data` on the node. Some features store their settings as ConfigMaps in a `zeus-os-system` namespace; check it with `kubectl -n zeus-os-system get configmap`. Delete a namespace only after confirming that it holds no virtual machines or disks you want to keep.
