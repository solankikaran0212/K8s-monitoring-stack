# k8s-monitoring-stack

A tiny Flask service running on Kubernetes with Prometheus scraping its
`/metrics` endpoint and a Grafana dashboard on top. Built this on `kind`
locally, but the manifests are plain k8s so they apply the same on EKS.

Point of this project was to get comfortable with the full loop -
liveness/readiness probes, resource limits, autoscaling, and *actually
watching a metric move in Grafana* - rather than just deploying something
and calling it "monitored."

## Stack

Docker, Kubernetes, Helm, Prometheus, Grafana, Flask

## Repo layout

```
02-k8s-monitoring-stack/
├── app/           # Flask app instrumented with prometheus_client
├── k8s/           # Deployment, Service, Ingress, HPA
└── monitoring/    # kube-prometheus-stack Helm values + a Grafana dashboard
```

## Running it locally (kind)

```bash
kind create cluster --name demo

# build + load the image straight into kind (no registry needed for local dev)
docker build -t demo-app:local ./app
kind load docker-image demo-app:local --name demo

kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml

kubectl port-forward svc/demo-app 8080:80
curl http://localhost:8080/health
```

## Adding monitoring

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  -f monitoring/prometheus-values.yaml \
  --namespace monitoring --create-namespace

kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
# default login: admin / changeme (see prometheus-values.yaml, override before real use)
```

Import `monitoring/grafana-dashboard.json` in Grafana to get request rate,
p95 latency, pod CPU, and restart count in one place.

## Things worth pointing out in an interview

- `/health` and `/ready` are split on purpose - liveness restarts the pod,
  readiness just pulls it out of the Service rotation. Conflating them is a
  classic way to cause a restart loop under load.
- HPA is set to scale on CPU only for now; the next iteration would add a
  custom metric off `app_request_latency_seconds` so it scales on actual
  user-facing slowness, not just CPU.
- Resource requests/limits are deliberately small (50m/200m CPU) since this
  runs on a laptop-sized `kind` cluster.

## What I'd add next

- ServiceMonitor CRD instead of the raw scrape-config hack in
  `prometheus-values.yaml` (works fine, just not the "proper" Prometheus
  Operator way of doing it)
- Alertmanager rule tied to the restart-count panel
