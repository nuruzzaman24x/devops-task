# Kubernetes monitoring (kube-prometheus-stack)

Prerequisites: Helm, cert-manager, ingress-nginx, MetalLB, a default StorageClass.

```bash
kubectl apply -f k8s-monitoring/clusterissuer.yaml        # skip if selfsigned-issuer already exists
kubectl create namespace devops-task-monitoring
kubectl -n devops-task-monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password="$(openssl rand -base64 18 | tr -d '/+=')"
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kps prometheus-community/kube-prometheus-stack --version 93.4.1 \
  -n devops-task-monitoring -f k8s-monitoring/values.yaml --wait --timeout 8m
kubectl apply -f k8s-monitoring/ingress-lb-service.yaml   # dedicated MetalLB address
kubectl apply -f k8s-monitoring/grafana-ingress.yaml      # https://grafana.devops-task.local.com
```

Read the Grafana password with:
`kubectl -n devops-task-monitoring get secret grafana-admin -o jsonpath="{.data.admin-password}" | base64 -d`

The Grafana password is never committed. Add the MetalLB address of the new Service to your hosts file for the domain.

## Additional UIs

Besides Grafana, two more UIs are exposed through the same ingress-nginx + cert-manager
TLS pattern:

- **Prometheus**: `https://prometheus.devops-task.local.com` — raw metrics query, targets, and alert rules.
- **Alertmanager**: `https://alertmanager.devops-task.local.com` — active alerts and silences.

All four UIs (Grafana, Jaeger, Prometheus, Alertmanager) share the same MetalLB address. Add one combined hosts file entry covering all of them:

`172.17.0.16 grafana.devops-task.local.com jaeger.devops-task.local.com alertmanager.devops-task.local.com prometheus.devops-task.local.com`

## Alertmanager → Discord routing

Alerts are routed to a Discord channel using Discord's Slack-compatible webhook
endpoint (webhook URL + `/slack` suffix), configured via an `AlertmanagerConfig`
custom resource (`k8s-monitoring/alertmanager-config.yaml`). The webhook URL is
stored as a Kubernetes Secret (`discord-webhook`), never committed to git.

```bash
kubectl -n devops-task-monitoring create secret generic discord-webhook \
  --from-literal=url="<your-discord-webhook-url>/slack"
kubectl apply -f k8s-monitoring/alertmanager-config.yaml
```

Tested end-to-end by posting a manual alert directly to the Alertmanager API:

```bash
kubectl -n devops-task-monitoring port-forward svc/kps-kube-prometheus-stack-alertmanager 9093:9093 &
curl -XPOST http://localhost:9093/api/v2/alerts -H "Content-Type: application/json" -d '[...]'
```

![Discord alert notification](../docs/screenshots/discord-alert.jpg)
