# stateful-service Helm Chart

A minimal, reusable Helm chart for deploying stateful workloads on Kubernetes with an auto-managed EBS PVC (via `aws-ebs-gp3-0` StorageClass — compatible with Qovery-managed clusters on AWS).

## Why

Deploying a StatefulSet with a properly sized EBS volume shouldn't require a custom chart from scratch every time. This chart gives you a production-ready template in under 5 minutes.

## Features

- **StatefulSet** with `volumeClaimTemplates` — Kubernetes automatically provisions and binds one PVC per pod
- **Headless Service** — required for StatefulSet stable network identities
- **Configurable PVC size and StorageClass** via `values.yaml`
- **Zero boilerplate** — just override the image, port, and storage size

## Requirements

- Kubernetes 1.21+
- Helm 3.x
- A cluster with the `aws-ebs-gp3-0` StorageClass (standard on Qovery AWS clusters, override otherwise)

## Usage

### 1. Clone or copy the chart

```bash
git clone https://github.com/Guimove/stateful-service.git
cd stateful-service
```

### 2. Configure `values.yaml`

```yaml
image:
  repository: my-org/my-image
  tag: "1.2.3"

service:
  port: 8080

persistence:
  size: 50Gi           # your required PVC size
  mountPath: /data     # where the volume is mounted inside the container
  storageClass: aws-ebs-gp3-0  # default — change if needed

resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi

# Optional environment variables
env:
  - name: MY_VAR
    value: "my-value"
```

### 3. Install

```bash
helm install my-release . -f values.yaml
```

Or with inline overrides:

```bash
helm install my-release . \
  --set image.repository=my-org/my-image \
  --set image.tag=1.2.3 \
  --set persistence.size=100Gi
```

### 4. Upgrade

```bash
helm upgrade my-release . -f values.yaml
```

> **Note:** Resizing an existing PVC requires the StorageClass to support volume expansion (`allowVolumeExpansion: true`). `aws-ebs-gp3-0` on Qovery clusters supports it.

### 5. Uninstall

```bash
helm uninstall my-release
```

> PVCs are **not** deleted on uninstall (Kubernetes default). Delete them manually if needed:
> ```bash
> kubectl delete pvc data-my-release-0
> ```

## Values reference

| Key | Default | Description |
|-----|---------|-------------|
| `replicaCount` | `1` | Number of replicas |
| `image.repository` | `my-image` | Container image repository |
| `image.tag` | `latest` | Container image tag |
| `image.pullPolicy` | `IfNotPresent` | Image pull policy |
| `service.port` | `8080` | Port exposed by the container |
| `persistence.size` | `10Gi` | PVC storage size |
| `persistence.mountPath` | `/data` | Mount path inside the container |
| `persistence.storageClass` | `aws-ebs-gp3-0` | Kubernetes StorageClass to use |
| `resources.requests.cpu` | `100m` | CPU request |
| `resources.requests.memory` | `256Mi` | Memory request |
| `resources.limits.cpu` | `500m` | CPU limit |
| `resources.limits.memory` | `512Mi` | Memory limit |
| `env` | `[]` | Extra environment variables |

## Deploying via Qovery

1. Push this chart to a Git repository
2. In Qovery Console, create a new **Helm** service
3. Point it to your repo + branch
4. Set the values file path to `values.yaml`
5. Deploy — Qovery handles the rest (namespace, RBAC, lifecycle)

## StorageClass on other providers

| Provider | StorageClass |
|----------|-------------|
| AWS (Qovery) | `aws-ebs-gp3-0` |
| GCP | `standard` or `premium-rwo` |
| Azure | `managed-premium` |
| Generic | `standard` |

Override via `--set persistence.storageClass=<your-class>`.

## License

MIT
