# Log10x Reporter Helm chart

Adds cost visibility and pattern analysis to your current logging stack, with zero changes to applications or forwarders.

The [Log10x Reporter](https://doc.log10x.com/apps/reporter/) runs as a DaemonSet beside your log forwarder. It tails container logs and reports per-pattern analytics to the metrics backend you configure.

## Install

```sh
helm repo add log10x https://log-10x.github.io/helm-charts
helm install my-log10x-reporter log10x/reporter-10x
```

By default it collects logs from all namespaces. CPU requests total 150m per node, and the engine has a 768Mi memory limit.

To choose a metrics backend, follow the [deployment guide](https://doc.log10x.com/apps/reporter/deploy/).

For every option, see [values.yaml](values.yaml). The [examples](https://github.com/log-10x/helm-charts/tree/main/charts/reporter/examples) directory holds complete configurations.

## Configuration

### Secrets management

#### Log10x license

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).

To use your own [license](https://doc.log10x.com/manage/license/), set `log10xLicenseJwt`. The chart stores it in a Secret and mounts it as a file in the engine container:

```yaml
log10xLicenseJwt: "your-actual-license-jwt"

# License Secret configuration
licenseSecret:
  create: true                # Create a new Secret (default)
  existingSecret: ""          # Use an existing Secret instead
  secretKey: "license-jwt"    # Key name within the Secret
```

**Using an existing Secret:**

```yaml
log10xLicenseJwt: ""  # Leave empty when using existing Secret

licenseSecret:
  create: false
  existingSecret: "my-existing-secret"
  secretKey: "log10x-license"
```

Prefer `--set-file` over `--set` so the JWT stays out of your shell history:

```bash
helm install my-reporter log10x/reporter-10x --set-file log10xLicenseJwt=./license.jwt
```

#### Git access token

If your reporter pipeline needs to fetch configuration or symbols from private Git repositories, provide a token via the root-level `gitToken` field. This works with any Git provider (GitHub, GitLab, Bitbucket, self-hosted).

```yaml
gitToken: "your-git-access-token"

config:
  git:
    enabled: true
    url: "https://github.com/owner/config-repo.git"
    # branch: "main"  # Optional, uses default branch if omitted
  volume:
    enabled: false
    claimName: ""

symbols:
  git:
    enabled: true
    url: "https://github.com/owner/symbols-repo.git"
    # branch: "main"  # Optional
    # path: "compiled/symbols"  # Optional sub-path within the repo
  volume:
    enabled: false
    claimName: ""
```

Each of `config` and `symbols` supports two methods:
- **git**: An init container clones the repository before the main container starts.
- **volume**: Mounts an existing PersistentVolumeClaim (for air-gapped environments or config managed outside of Git).

The chart automatically:
- Creates a Kubernetes secret for the token (when `gitToken` is non-empty)
- Injects it via the `GIT_TOKEN` environment variable using a `secretKeyRef` (not visible in pod specs)
- Only mounts the token into pods that have git integration enabled

### Airgapped mode

For clusters that have no path to the Log10x SaaS (security policy, isolated network, etc.), enable airgapped mode:

```yaml
airgapped: true
```

The engine then verifies the license JWT locally and makes zero outbound calls to the Log10x gateway: no startup validation, no metrics reporting and no user-attribute enrichment. Your own outputs (Splunk, Datadog, Elastic and others) work as before.

`airgapped: true` is honored for every license type, including `demo` and `limited`.

### Log filtering

Control which container logs the DaemonSet collects:

```yaml
# Namespace allowlist (only these namespaces collected; empty = all)
includeNamespaces:
  - default
  - my-app

# Namespace blocklist (these namespaces excluded)
excludeNamespaces:
  - kube-system
  - kube-public

# Grep-based content filters (Fluent Bit grep filter)
includePatterns:
  - key: log
    regex: "ERROR|WARN"

excludePatterns:
  - key: kubernetes.namespace_name
    regex: "kube-system"
```

Patterns use [Fluent Bit's grep filter](https://docs.fluentbit.io/manual/pipeline/filters/grep). Provide one of `include`/`exclude` per pattern.

### Resource management

Engine memory grows with the distinct patterns in the node's logs, not with GB per day. The defaults set a 512m heap (`tenx.maxHeap`, passed as `-Xmx`) inside a 768Mi limit:

```yaml
fluentbit:
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 100m
      memory: 128Mi

tenx:
  maxHeap: "512m"
  resources:
    requests:
      cpu: 100m
      memory: 192Mi
    limits:
      cpu: 300m
      memory: 768Mi
```

Raise `maxHeap` and the limit together, keeping the limit 256Mi above the heap.

### DaemonSet placement

Standard pod-placement controls for restricting where the reporter runs:

```yaml
nodeSelector:
  workload: logging

tolerations:
  - key: dedicated
    operator: Equal
    value: logging
    effect: NoSchedule

affinity: {}

updateStrategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
```

### Service account

For mounting cloud credentials (e.g. IAM roles for service accounts on EKS):

```yaml
serviceAccount:
  create: true
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/log10x-reporter
  name: ""

rbac:
  create: true
```

### Environment variables

Pass extra env vars to either container independently:

```yaml
# Fluent Bit container
extraEnv:
  - name: FB_LOG_LEVEL
    value: "debug"

# 10x sidecar container
tenx:
  extraEnv:
    - name: TENX_DEBUG
      value: "true"
```

### Health probes

Fluent Bit is probed over its HTTP metrics endpoint (`livenessProbe` / `readinessProbe` at the root of `values.yaml`).

Kubernetes restarts the 10x container when the engine exits. Set `tenx.livenessProbe` to add a probe of your own.

## Under the hood

The chart deploys a [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) with two containers per pod, one pod per node.

**Resources created:**
- **DaemonSet**: One pod per node, two containers each (Fluent Bit + 10x sidecar)
- **Service**: ClusterIP exposing the Fluent Bit metrics endpoint (port 2020)
- **Secrets**: License and Git token, when you set them
- **ServiceAccount + RBAC**: For namespace and pod metadata access
- **ConfigMap**: Fluent Bit configuration

### Data flow

```
Container logs → Fluent Bit (tailer) → Unix socket (Forward protocol) → 10x sidecar → Log10x SaaS
```

1. **Fluent Bit** tails container logs, adds Kubernetes metadata, applies the filters and forwards to the sidecar.
2. **10x sidecar** finds the pattern of each event and sends the results to the metrics backend you configure.

The two containers talk over a Unix socket inside the pod, with no network port between them. The data path stays private to the pod with no listening tcp surface.

### Git config fetcher

When `config.git.enabled` or `symbols.git.enabled` is set, the chart adds an init container using the `git-config-fetcher` image (`log10x/git-config-fetcher`). This init container:

- Clones specified Git repositories before the main containers start
- Works with any Git provider (GitHub, GitLab, Bitbucket, self-hosted)
- Supports authentication via the `gitToken` secret
- Places config files in `/data/config/`
- Places symbols in `/data/config/data/shared/symbols/`
