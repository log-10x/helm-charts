# cron-10x

Runs the [10x Compiler](https://doc.log10x.com/compile/) on a schedule as a Kubernetes CronJob. Each run pulls your sources, scans them for log statements, builds a symbol library and pushes it to a config repository.

## Install

```console
helm repo add log10x https://log-10x.github.io/helm-charts
helm repo update

helm install my-compiler log10x/cron-10x \
  --set-file tenx.licenseJwt=./license.jwt \
  -f my-compiler.yaml
```

Download the licence from [console.log10x.com](https://console.log10x.com). Prefer `--set-file` over `--set` so the JWT never lands in shell history. A licence token is required: the install fails unless `tenx.licenseJwt` or `tenx.licenseSecret` is set.

Example values files are in [`examples/`](examples): `minimal.yaml`, `gitops.yaml`, `airgapped.yaml`.

## The image

The chart runs `log10x/compiler-10x`, tag defaulting to the chart `appVersion`.

The image includes `git`, `helm` and a docker-compatible CLI (podman) for the [pull stage](https://doc.log10x.com/compile/pull/). Image pulls work with no host docker socket and no privileged container.

## The licence

The engine reads the licence from `TENX_LICENSE_FILE` or `TENX_LICENSE_KEY`. `tenx.licenseDelivery` picks between them:

- `file` (the default) mounts the Secret at `/etc/tenx/license/<licenseSecretKey>`. The token stays out of the process environment, and rotating the Secret rotates the file.
- `env` sets `TENX_LICENSE_KEY` from the Secret.

`log10xApiKey`, `apiKeySecret.*` and `log10xLicense` are older names for the licence value.

## Values

| Key | Default | Description |
|-----|---------|-------------|
| `image.repository` | `log10x/compiler-10x` | Compiler image |
| `image.tag` | `""` | Defaults to `.Chart.AppVersion` |
| `configFetcherImage.tag` | `1.0.0` | Git config fetcher init container |
| `tenx.licenseJwt` | `""` | Licence JWT; the chart creates the Secret |
| `tenx.licenseSecret` | `""` | Existing Secret holding the JWT; takes precedence |
| `tenx.licenseSecretKey` | `license-jwt` | Key inside the Secret |
| `tenx.licenseDelivery` | `file` | `file` or `env` |
| `tenx.airgapped` | `false` | Sets `TENX_AIRGAPPED`, no calls to the vendor gateway |
| `gitToken` | `""` | Token for private config and symbol repositories |
| `jobs` | one `compiler-job` | List of scheduled compiles |
| `podSecurityContext` | `runAsNonRoot: true` | Applied to every job that does not override it |
| `containerSecurityContext` | drops all capabilities | Applied to every job that does not override it |
| `serviceAccount.create` | `true` | |

### Per job

| Key | Default | Description |
|-----|---------|-------------|
| `name` | | Required. Becomes part of the CronJob name |
| `schedule` | | Required, cron syntax |
| `args` | | Required, normally `["@apps/compiler"]` |
| `timeZone` | unset | IANA zone, needs Kubernetes 1.27 or later |
| `suspend` | unset | Pause the schedule without uninstalling |
| `concurrencyPolicy` | `Forbid` | One compile runs at a time |
| `activeDeadlineSeconds` | `3600` in the shipped job | Ends a run after this many seconds |
| `backoffLimit` | `0` in the shipped job | The next tick is the retry |
| `startingDeadlineSeconds` | unset | |
| `restartPolicy` | `Never` | `Never` or `OnFailure` only |
| `runtimeName` | | Sets `TENX_RUNTIME_NAME` |
| `config.git` / `config.volume` | disabled | Config tree from a repository or a PVC |
| `symbols.git` / `symbols.volume` | disabled | Symbol files from a repository or a PVC |
| `extraEnv`, `initContainers`, `volumes`, `volumeMounts`, `configFiles` | empty | |
| `resources` | `{}` | A compile is CPU-bound while scanning and holds the symbol set in memory while linking |
| `nodeSelector`, `tolerations`, `affinity` | empty | Pod fields |

## Verify

Nothing runs until the schedule fires. To force a run:

```console
kubectl create job --from=cronjob/my-compiler-cron-10x-compiler-job compile-now
kubectl logs -l job-name=compile-now --tail=100
```

A successful run ends with a JSON report naming the `Scan` and `Link` phases and `"success": true`.
