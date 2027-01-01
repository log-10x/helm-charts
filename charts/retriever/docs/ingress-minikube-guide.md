# Ingress for the Retriever

The chart exposes the index and query endpoints over HTTP through a Kubernetes Ingress, as an alternative to sending messages to SQS.

| Endpoint | Use | Exposed on clusters with the role |
|----------|-----|-----------------------------------|
| `POST /retriever/index` | Index a file | `index` |
| `POST /retriever/query` | Run a query | `query` |
| `GET /metrics/load` | View cluster load | `index` or `query` |

`POST /pipeline` is an internal debugging endpoint. For security, it is not exposed through the ingress.

## Configure

An NGINX ingress controller must be running in the cluster. Add these keys to your Retriever values file.

```yaml
defaultIngress:
  enabled: true
  className: nginx
  host: "retriever.example.com"
  annotations:
    nginx.ingress.kubernetes.io/auth-type: basic
    nginx.ingress.kubernetes.io/auth-secret: retriever-basic-auth
  tls:
    enabled: true
    source: "secret"
    secretName: "retriever-tls-secret"

clusters:
  - name: indexer
    roles: ["index"]
    ingress:
      host: "indexer.example.com"   # overrides defaultIngress.host
  - name: query-handler
    roles: ["query"]
```

Create both Secrets in the release namespace first:

```bash
htpasswd -c auth user
kubectl create secret generic retriever-basic-auth --from-file=auth
kubectl create secret tls retriever-tls-secret --cert=tls.crt --key=tls.key
```

Configure authentication and TLS for production. Without them, the endpoints are publicly accessible over plain HTTP.

## Call the endpoints

```bash
curl -u user:password -X POST https://indexer.example.com/retriever/index \
  -H "Content-Type: application/json" \
  -d '{"readContainer": "your-bucket-name", "readObject": "path/to/logfile.log"}'

curl -u user:password -X POST https://retriever.example.com/retriever/query \
  -H "Content-Type: application/json" \
  -d '{"search": "(severity_level == \"ERROR\")", "from": "2024-01-01T00:00:00Z", "to": "2024-01-02T00:00:00Z"}'
```

If the install fails with `validate.nginx.ingress.kubernetes.io`, wait for the ingress controller to be ready and run it again.

See [values.yaml](../values.yaml) for the ALB, cert-manager and rate limit options.
