# Log10x Helm charts

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Release Status](https://github.com/log-10x/helm-charts/actions/workflows/release.yaml/badge.svg?branch=main)](https://github.com/log-10x/helm-charts/actions)

Helm charts for [Log10x](https://www.log10x.com/?utm_source=github&utm_medium=readme&utm_campaign=helm-charts&utm_content=hero), which shows what each log pattern costs and lowers the log bill from inside your own cluster.

## Install

```sh
helm repo add log10x https://log-10x.github.io/helm-charts
helm install my-log10x-reporter log10x/reporter-10x
```

This installs the Reporter, which runs beside your existing log forwarder and does not replace it.

## Charts

| Chart | What it does |
|-------|--------------|
| [`reporter-10x`](charts/reporter) | Shows what each log pattern costs. Runs as a DaemonSet beside your existing forwarder. |
| [`retriever-10x`](charts/retriever) | Queries logs kept in your own S3 or Azure Blob storage and streams the results to your log platform. |
| [`cron-10x`](charts/cron-10x) | Runs the 10x Compiler on a schedule to build a symbol library from your source code. Needs a licence token. |

Each chart's README lists its settings. The full guides are at [doc.log10x.com](https://doc.log10x.com).

## License

The charts are [MIT licensed](LICENSE).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).
