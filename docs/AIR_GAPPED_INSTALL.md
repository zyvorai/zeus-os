# Air-gapped install

For environments without outbound internet from the cluster.

Read the prerequisites in [Install, upgrade and uninstall](customer/install.md) first; KubeVirt and CDI must already run in the enclave.

## Carry the chart and image across

On a connected machine:

```bash
helm pull oci://ghcr.io/zyvorai/charts/zeus-os --version 0.3.0          # writes zeus-os-0.3.0.tgz
docker pull --platform linux/amd64 ghcr.io/zyvorai/zeus-os-web:0.3.0
docker save -o zeus-os-web-0.3.0.tar ghcr.io/zyvorai/zeus-os-web:0.3.0
```

Move both files into the enclave, then load the image and push it to your registry:

```bash
docker load -i zeus-os-web-0.3.0.tar
docker tag ghcr.io/zyvorai/zeus-os-web:0.3.0 REGISTRY/zeus-os-web:0.3.0
docker push REGISTRY/zeus-os-web:0.3.0
```

## Configure engines offline

Set explicit URLs — auto-discovery will not reach node IPs outside the enclave. Put what you need in `values-airgap.yaml`:

```yaml
config:
  transivaUrl: "https://engines.internal:5080"
  hyper2kvmUrl: "https://engines.internal:5070"
  guestkitUrl: "https://engines.internal:5092"
  packetwolfHost: "packetwolf.internal"
  packetwolfTls: true
```

## Deploy

```bash
helm install zeus-os ./zeus-os-0.3.0.tgz --namespace zeus-os --create-namespace \
  --set image.repository=REGISTRY/zeus-os-web \
  --set config.dataVolumeType=pvc \
  --set-string config.localAuth.adminPassword='YOUR_PASSWORD'
# add -f values-airgap.yaml if you configured engines
```

## Verification

```bash
kubectl -n zeus-os rollout status deployment/zeus-os
kubectl -n zeus-os port-forward svc/zeus-os 5050 &
curl -k https://localhost:5050/api/v1/health
```

PacketWolf and migration engines are optional; the dashboard degrades gracefully when engines are unreachable.
