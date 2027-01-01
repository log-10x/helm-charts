# Log10x Retriever Helm Chart

Keep logs in your own S3 or Azure Blob storage, query them on demand, and stream the results to your log platform. This chart deploys the Log10x Retriever on Kubernetes.

## Prerequisites

- Kubernetes 1.19+
- Helm 3.0+
- AWS SQS queues (recommended: use [terraform-aws-tenx-retriever-infra](https://registry.terraform.io/modules/log-10x/tenx-retriever-infra/aws))
- Log10x API key (optional)
- AWS credentials configured (via IRSA or service account annotations)

On Azure, substitute Azure Storage Queues and Blob containers and see
[Azure Blob Storage](#azure-blob-storage).

## Quick Start

### Basic Installation (Single All-in-One Cluster)

```bash
helm repo add log10x https://log-10x.github.io/helm-charts
helm install my-retriever log10x/retriever-10x \
  --version 1.0.29 \
  --set log10xApiKey="your-api-key" \
  --set indexQueueUrl="https://sqs.us-west-2.amazonaws.com/.../index-queue" \
  --set queryQueueUrl="https://sqs.us-west-2.amazonaws.com/.../query-queue" \
  --set subQueryQueueUrl="https://sqs.us-west-2.amazonaws.com/.../subquery-queue" \
  --set streamQueueUrl="https://sqs.us-west-2.amazonaws.com/.../stream-queue"
```

### Production Installation (Multiple Clusters)

Create a `values.yaml`:

```yaml
log10xApiKey: "your-api-key"

# Global queue URLs
indexQueueUrl: "https://sqs.us-west-2.amazonaws.com/.../index-queue"
queryQueueUrl: "https://sqs.us-west-2.amazonaws.com/.../query-queue"
subQueryQueueUrl: "https://sqs.us-west-2.amazonaws.com/.../subquery-queue"
streamQueueUrl: "https://sqs.us-west-2.amazonaws.com/.../stream-queue"

# S3 bucket configuration
inputBucket: "my-bucket"
indexBucket: "my-bucket/indexed/"

# Service account for AWS IRSA
serviceAccount:
  create: true
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT:role/tenx-retriever-role

clusters:
  # Dedicated indexing cluster
  - name: indexer
    roles: ["index"]
    replicaCount: 2
    maxParallelRequests: 5
    resources:
      requests:
        cpu: 2000m
        memory: 4Gi
    autoscaling:
      enabled: true
      minReplicas: 2
      maxReplicas: 10

  # Query processing cluster
  - name: query-handler
    roles: ["query"]
    replicaCount: 5
    maxParallelRequests: 20
    resources:
      requests:
        cpu: 1000m
        memory: 2Gi

  # Stream execution cluster with fluent-bit sidecar
  - name: stream-worker
    roles: ["stream"]
    replicaCount: 10
    maxParallelRequests: 15
    resources:
      requests:
        cpu: 1000m
        memory: 2Gi

# Fluent-bit configuration for stream workers
fluentBit:
  output:
    type: s3  # Options: stdout, s3, cloudwatch, elasticsearch, splunk, datadog, azure
    config:
      s3:
        bucket: my-logs-bucket
        region: us-west-2
```

Install:

```bash
helm install my-retriever log10x/retriever-10x --version 1.0.29 -f values.yaml
```

## Roles

The chart deploys one or more clusters. Each cluster handles one or more roles:

- **Index**: processes indexing requests from the queue
- **Query**: processes query requests and generates sub-queries
- **Stream**: executes stream tasks and forwards the results to your destination

Stream workers include a fluent-bit sidecar. It forwards to S3, CloudWatch, Elasticsearch, Splunk, Datadog or Azure Monitor.

## Key Configuration

### Global Settings

| Parameter | Description | Required |
|-----------|-------------|----------|
| `log10xApiKey` | Log10x API key. With this and `apiKeySecret.existingSecret` empty, the chart creates no Secret and sets no `TENX_API_KEY`. | No |
| `indexQueueUrl` | SQS queue URL for index operations | For index role |
| `queryQueueUrl` | SQS queue URL for query operations | For query role |
| `subQueryQueueUrl` | SQS queue URL for sub-query operations | For query role |
| `streamQueueUrl` | SQS queue URL for stream operations | For stream role |
| `inputBucket` | S3 bucket for input data | Recommended |
| `indexBucket` | S3 bucket path for indexed results | Recommended |
| `queryLogGroup` | CloudWatch Logs group for query events (AWS only; leave it unset on Azure) | Recommended |

### Cluster Settings

| Parameter | Description | Default |
|-----------|-------------|---------|
| `clusters[].name` | Cluster name | Required |
| `clusters[].roles` | Array: `["index"]`, `["query"]`, `["stream"]`, or combinations | Required |
| `clusters[].replicaCount` | Number of pod replicas | `1` |
| `clusters[].maxParallelRequests` | Max concurrent tasks per pod | `10` |
| `clusters[].extraEnv` | Additional environment variables for this cluster | `[]` |
| `clusters[].extraVolumes` | Additional volumes to mount (PVC, ConfigMap, Secret, etc.) | `[]` |
| `clusters[].extraVolumeMounts` | Mount paths for extraVolumes | `[]` |
| `clusters[].resources` | CPU/Memory requests and limits | `{}` |
| `clusters[].autoscaling.enabled` | Enable HPA | `false` |

### Fluent-bit Configuration (Stream Workers Only)

| Parameter | Description | Default |
|-----------|-------------|---------|
| `fluentBit.output.type` | Output destination: `stdout`, `s3`, `cloudwatch`, `elasticsearch`, `splunk`, `datadog`, `azure` | `stdout` |
| `fluentBit.output.config.s3.bucket` | S3 bucket name (for S3 output) | `""` |
| `fluentBit.output.config.cloudwatch.logGroupName` | CloudWatch log group (for CloudWatch output) | `""` |
| `fluentBit.output.config.elasticsearch.host` | Elasticsearch host (for ES output) | `""` |
| `fluentBit.output.config.splunk.host` | Splunk HEC endpoint (for Splunk output) | `""` |
| `fluentBit.output.config.datadog.apiKey` | Datadog API key (for Datadog output) | `""` |
| `fluentBit.output.config.azure.streamName` | Azure Monitor: BARE table name, e.g. `Tenx_CL` (the `azure_logs_ingestion` plugin derives the `Custom-<table>` DCR stream) | `""` |
| `fluentBit.output.config.azure.dceUrl` / `.dcrId` | Azure Monitor Data Collection Endpoint URL / immutable DCR id | `""` |
| `fluentBit.output.config.azure.tenantId` / `.clientId` / `.clientSecret` | Entra app credentials (clientSecret via secret → `AZURE_CLIENT_SECRET`) | `""` |
| `fluentBit.bufferStorageSize` | Max buffer disk space | `1Gi` |

**Authentication:**
- **S3/CloudWatch**: Uses IRSA (configure via `serviceAccount.annotations`)
- **Elasticsearch/Splunk/Datadog/Azure**: Uses Kubernetes secrets (provide credentials via `--set-string`; Azure uses `config.azure.clientSecret`)

Example with CloudWatch:

```yaml
fluentBit:
  output:
    type: cloudwatch
    config:
      cloudwatch:
        region: us-west-2
        logGroupName: /aws/eks/my-retriever-logs
        logStreamPrefix: stream-
```

### Scheduled Queries

Each scheduled query is a Kubernetes CronJob that sends a query to the query queue.

**Configuration:**

```yaml
# Enable scheduled queries (default: true)
scheduledQueries:
  enabled: true  # Set to false to disable all scheduled queries
  jobs:
    - name: hourly-errors
      schedule: "0 * * * *"  # Every hour at minute 0 (UTC)
      queries:
        - name: "error-logs"
          from: 'now("-1h")'
          to: 'now()'
          search: 'severity_level=="ERROR"'
          # Optional fields (10x config provides defaults):
          # processingTime: 'parseDuration("5m")'
          # resultSize: 'parseBytes("100MB")'

    - name: daily-summary
      schedule: "0 0 * * *"  # Daily at midnight UTC
      suspend: false  # Can be set to true to temporarily disable this specific job
      queries:
        - name: "daily-errors"
          from: 'now("-24h")'
          to: 'now()'
          search: 'severity_level=="ERROR"'
        - name: "daily-warnings"
          from: 'now("-24h")'
          to: 'now()'
          search: 'severity_level=="WARN"'
```

**Disabling scheduled queries:**

```yaml
# Option 1: Disable all scheduled queries with enabled flag
scheduledQueries:
  enabled: false

# Option 2: Enable but provide no jobs
scheduledQueries:
  enabled: true
  jobs: []
```

**Expression Syntax:**

Queries use Log10x YAML-style configuration expressions that are parsed by the query server:

- **Time**: `now()` - current time, `now("-1h")` - 1 hour ago, `now("-24h")` - 24 hours ago, `now("-7d")` - 7 days ago
- **Duration**: `parseDuration("5m")` - 5 minutes, supports: `ms`, `s`, `m`, `h`
- **Bytes**: `parseBytes("100MB")` - size in bytes, supports: `B`, `KB`, `MB`, `GB`

**Notes:**

- Cron schedules run in UTC.
- A job can hold several queries. They are sent one after another.
- **IAM permissions**: CronJobs use the retriever pods' service account, so its IAM role needs both `sqs:ReceiveMessage` and `sqs:SendMessage`. The Log10x Terraform module grants both.
- Each query needs `from` and `to`. Your pipeline configuration supplies defaults for the other fields.

**Monitoring scheduled queries:**

```bash
# List all CronJobs
kubectl get cronjobs -l component=scheduled-query

# View recent job executions
kubectl get jobs -l component=scheduled-query

# Check logs for a specific job
kubectl logs job/<job-name>

# Manually trigger a scheduled query (replace <job-name> with the name from scheduledQueries.jobs[].name)
kubectl create job --from=cronjob/<release>-retriever-10x-<job-name> manual-run
```

## Azure Blob Storage

Set `storage.provider: azure` to use Azure Blob Storage and Azure Storage Queues in place of S3 and SQS. Containers and queues come from `storage.azure`, and the S3 and SQS keys are ignored.

### Provisioning Script

`scripts/azure/provision-retriever.sh` creates everything the chart needs on Azure, including an AKS cluster, and writes the values file.

Run it from the chart folder, after `helm pull log10x/retriever-10x --version 1.0.29 --untar`.

```bash
bash scripts/azure/provision-retriever.sh \
  --resource-group tenx-retriever --location eastus --account tenxlogs \
  --create-aks tenx-aks --namespace tenx --release retriever \
  --values-out ./values/azure-values.yaml
```

The script creates:

- The resource group, the storage account, and the input and index containers
- The four Storage Queues and the Event Grid subscription that feeds the index queue
- An AKS cluster with the OIDC issuer and workload identity enabled
- The managed identity, its role assignments and its federated credential

Run it again at any time. `--destroy` deletes the resource group. `--dry-run` validates the arguments, creates the `--values-out` directory and prints what would be provisioned.

Settings you can change:

- **Image tag.** `--image-tag` defaults to `1.1.183`, the chart's `appVersion`. The values file pins it as `image.tag`.
- **Node size.** `--node-size` or `AKS_NODE_SIZE`, default `Standard_D2s_v7`. If your subscription refuses it, the script prints the command that lists the sizes you can use.
- **Operator roles.** The script grants the signed in operator `Storage Blob Data Contributor` and `Storage Queue Data Contributor` on the account, alongside the managed identity the pods use.

To skip the operator grant, pass `--no-operator-roles`, and pass `--account-key` on every data plane command instead.

### Workload Identity (AKS)

You need:

- The workload identity webhook on the cluster
- A user-assigned managed identity with `Storage Blob Data Contributor` and `Storage Queue Data Contributor` on the account
- A federated credential bound to the service account

```yaml
log10xApiKey: "your-api-key"

storage:
  provider: azure
  azure:
    account: tenxlogs
    indexContainer: "tenxlogs/index/"
    inputContainer: "rawlogs"
    queues:
      index: index-queue
      query: query-queue
      subquery: subquery-queue
      stream: stream-queue
    auth:
      method: workloadIdentity
      clientId: "<managed identity client id>"
      tenantId: "<entra tenant id>"
```

The chart adds the `azure.workload.identity/use: "true"` pod label and the `azure.workload.identity/client-id` service account annotation. The webhook injects `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` and `AZURE_FEDERATED_TOKEN_FILE`.

Any `eks.amazonaws.com/*` annotation on the service account is dropped.

### Account Key

```yaml
log10xApiKey: "your-api-key"

storage:
  provider: azure
  azure:
    account: tenxlogs
    indexContainer: "tenxlogs/index/"
    inputContainer: "rawlogs"
    queues:
      index: index-queue
      query: query-queue
      subquery: subquery-queue
      stream: stream-queue
    auth:
      method: accountKey
      accountKey: ""  # provide via --set-string storage.azure.auth.accountKey=<key>
```

Install with the key kept out of the values file:

```bash
helm install my-retriever log10x/retriever-10x --version 1.0.29 \
  -f azure-values.yaml \
  --set-string storage.azure.auth.accountKey="$AZURE_STORAGE_KEY"
```

### Azure Parameters

| Parameter | Description | Required |
|-----------|-------------|----------|
| `storage.provider` | `aws` or `azure` | No, defaults to `aws` |
| `storage.azure.account` | Storage account name | Yes |
| `storage.azure.indexContainer` | `account/container/path` or `container/path` for indexed results | Yes |
| `storage.azure.inputContainer` | Container holding source logs | Recommended |
| `storage.azure.queues.index` | Storage Queue for index operations | For index role |
| `storage.azure.queues.query` | Storage Queue for query operations | For query role and scheduled queries |
| `storage.azure.queues.subquery` | Storage Queue for sub-query operations | For query role |
| `storage.azure.queues.stream` | Storage Queue for stream operations | For stream role |
| `storage.azure.auth.method` | `workloadIdentity`, `servicePrincipal`, `accountKey`, `sasToken`, `connectionString` | Yes |
| `storage.azure.auth.clientId` / `.tenantId` | Managed identity or Entra application ids | For workloadIdentity and servicePrincipal |
| `storage.azure.auth.secret.existingSecret` | Hold the credential in a secret you manage | No |
| `storage.azure.auth.secret.secretKey` | Key within that secret | No, defaults to `azure-credential` |
| `storage.azure.invoke` | Fan-out transport: `queue` or `http` (`TENX_OBJECT_STORAGE_INVOKE`) | No, defaults to `queue` |
| `storage.azure.accessorClass` | Quarkus cloud accessor class (`tenx.quarkus.cloud.accessor.class`) | No |
| `storage.azure.endpoint` / `.queueEndpoint` / `.pathStyle` | Endpoint overrides for Azurite or sovereign clouds | No |

Exactly one credential may be set, and it must match `auth.method`.
`workloadIdentity` takes none.

Scheduled queries use `mcr.microsoft.com/azure-cli` and `az storage message put`
against `storage.azure.queues.query`. Override the image with
`scheduledQueries.azureImage`.

## AWS IAM Configuration

Configure IRSA for AWS service access:

```yaml
serviceAccount:
  create: true
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT:role/tenx-retriever-role
```

**Required IAM permissions:**
- SQS: `ReceiveMessage`, `DeleteMessage`, `SendMessage`, `GetQueueAttributes`
- S3 source bucket: `GetObject`
- S3 results bucket: `GetObject`, `PutObject`, `DeleteObject`, `ListBucket`
- CloudWatch Logs (if using): `CreateLogGroup`, `CreateLogStream`, `PutLogEvents`

For detailed IAM policy examples, see the [terraform-aws-tenx-retriever-infra](https://registry.terraform.io/modules/log-10x/tenx-retriever-infra/aws) module.

## Advanced Configuration

### Java Options

When overriding `JAVA_OPTS_APPEND`, keep these options beside your own:

```yaml
clusters:
  - name: indexer
    roles: ["index"]
    extraEnv:
      - name: JAVA_OPTS_APPEND
        value: "-Dquarkus.http.host=0.0.0.0 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -Djdk.httpclient.allowRestrictedHeaders=host -Dfile.encoding=UTF-8"
```

### Network Policy

A NetworkPolicy is on by default and allows no callers to reach the Retriever pods. It takes effect on clusters whose network plugin enforces NetworkPolicy. Health probes and `kubectl port-forward` keep working.

To allow a caller, add it to `networkPolicy.ingress`. This example allows the pods that run the Log10x MCP server in the `tools` namespace:

```yaml
networkPolicy:
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: tools
          podSelector:
            matchLabels:
              app: log10x-mcp
      ports:
        - protocol: TCP
          port: 8080
```

To allow every pod in a namespace, such as an ingress controller's, leave out `podSelector`. For a load balancer that sends traffic straight to pod IPs, use an `ipBlock` with its subnet.

Scraping the fluent-bit metrics port, 2020, from inside the cluster needs its own rule. This example allows the `monitoring` namespace on that port only:

```yaml
networkPolicy:
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
      ports:
        - protocol: TCP
          port: 2020
```

### Ingress

The ingress is off by default. To enable it, configure authentication on it, then set `defaultIngress.enabled` and `defaultIngress.authenticatesCallers` to `true`. The install fails while an ingress is enabled without `authenticatesCallers`.

To call the index and query endpoints over HTTP, see the [ingress guide](https://github.com/log-10x/helm-charts/blob/main/charts/retriever/docs/ingress-minikube-guide.md).

### Custom Configuration with ConfigMaps

You can mount additional configuration files using extraVolumes:

```yaml
clusters:
  - name: indexer
    extraVolumes:
      - name: custom-config
        configMap:
          name: my-custom-config
    extraVolumeMounts:
      - name: custom-config
        mountPath: /etc/custom-config
        readOnly: true
```

## Monitoring

Check deployment status:

```bash
# View all deployments
kubectl get deployments -l app=retriever-10x

# View logs
kubectl logs -l cluster=stream-worker --tail=100 -f

# Check fluent-bit sidecar logs
kubectl logs -l cluster=stream-worker -c fluent-bit --tail=50

# Check pod health
kubectl get pods -l app=retriever-10x
```

## Documentation

Installation guides and architecture are in the [Log10x documentation](https://doc.log10x.com).

## License

This chart is licensed under the [MIT License](https://github.com/log-10x/helm-charts/blob/main/LICENSE).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).
