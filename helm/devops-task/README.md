# devops-task Helm chart

Packages the manifests from `k8s/` (Namespace, ConfigMap, Deployment, Service,
Ingress, HPA) as a Helm chart with separate values for staging and production.
The Secret is still created out-of-band (`k8s/create-secret.sh`), never as
a chart template, so no sensitive value is ever rendered from `values.yaml`.

## Install

```bash
# staging
helm install devops-task . -f values-staging.yaml

# production
helm install devops-task . -f values-production.yaml --namespace devops-task --create-namespace
```

## Upgrade / rollback

```bash
helm upgrade devops-task . -f values-staging.yaml
helm rollback devops-task 1
```

## Validate without a cluster

```bash
helm lint .
helm template devops-task . -f values-staging.yaml
```

## What differs between environments

| | staging | production |
|---|---|---|
| replicas | 2 | 3 |
| HPA max | 3 | 8 |
| log level | INFO | WARNING |
| CPU request/limit | 50m / 250m | 100m / 500m |
| Memory request/limit | 64Mi / 128Mi | 128Mi / 256Mi |
| Ingress host | staging.devops-task.local.com | devops-task.local.com |
