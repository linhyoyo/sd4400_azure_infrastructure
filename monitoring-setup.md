# Prometheus and Grafana Setup for AKS

## Prerequisites

- kubectl configured to access your AKS cluster
- Helm 3.x installed

## 1. Install Prometheus using Helm

```bash
# Add Prometheus Helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Create namespace for monitoring
kubectl create namespace monitoring

# Install kube-prometheus-stack (includes Prometheus, Grafana, AlertManager)
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false \
  --set grafana.service.type=LoadBalancer
```

## 2. Wait for Pods to be Ready

```bash
kubectl wait --for=condition=available --timeout=300s deployment/prometheus-operator -n monitoring
kubectl wait --for=condition=available --timeout=300s deployment/prometheus-kube-prometheus-prometheus -n monitoring
kubectl wait --for=condition=available --timeout=300s deployment/prometheus-grafana -n monitoring
```

## 3. Access Grafana

```bash
# Get Grafana admin password
kubectl get secret --namespace monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo

# Get Grafana service (if using LoadBalancer)
kubectl get svc -n monitoring prometheus-grafana

# Or port-forward to access locally
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
```

Access Grafana at:
- LoadBalancer: http://<EXTERNAL-IP>
- Port-forward: http://localhost:3000
- Default username: `admin`
- Password: (from step above)

## 4. Access Prometheus

```bash
# Port-forward to access Prometheus
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090
```

Access Prometheus at: http://localhost:9090

## 5. Configure ServiceMonitor for Application

Create `service-monitor.yaml`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: msa-app
  namespace: msa-app
  labels:
    release: prometheus
spec:
  selector:
    matchLabels:
      app: backend
  endpoints:
  - port: http
    interval: 30s
    path: /metrics
```

Apply it:
```bash
kubectl apply -f service-monitor.yaml
```

## 6. Import Grafana Dashboards

Grafana comes with several pre-configured dashboards. You can also import additional ones:

1. Go to Grafana UI
2. Navigate to Dashboards > Import
3. Use dashboard ID: `6417` (Kubernetes Cluster Monitoring)
4. Or search for other Kubernetes dashboards in Grafana dashboard library

## 7. Enable Azure Monitor Integration (Optional)

For additional monitoring capabilities, you can integrate Azure Monitor:

```bash
# Enable Azure Monitor for containers
az aks enable-addons --resource-group <resource-group-name> --name <aks-cluster-name> --addons monitoring
```

## Cleanup

```bash
helm uninstall prometheus -n monitoring
kubectl delete namespace monitoring
```

