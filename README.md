# Nginx Helm Chart for GKE

A production-ready Helm chart for deploying Nginx web server on Google Kubernetes Engine (GKE).

## Features

- **High Availability**: Configurable replica count with pod anti-affinity
- **Auto-scaling**: Horizontal Pod Autoscaler (HPA) support
- **Security**: Non-root container, read-only filesystem, security contexts
- **Monitoring**: Liveness and readiness probes
- **GKE Optimized**: LoadBalancer service, Workload Identity support
- **Flexible**: ConfigMap support for custom nginx configurations
- **Ingress**: Optional GCE ingress controller support

## Prerequisites

- Kubernetes 1.19+
- Helm 3.2.0+
- GKE cluster
- (Optional) kubectl installed and configured

## Installation

### Basic Installation

```bash
helm install nginx ./nginx-helm-chart
```

### Installation with Custom Values

```bash
helm install nginx ./nginx-helm-chart -f custom-values.yaml
```

### Installation in Specific Namespace

```bash
kubectl create namespace web
helm install nginx ./nginx-helm-chart -n web
```

## Configuration

### Key Configuration Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of nginx replicas | `3` |
| `image.repository` | Nginx image repository | `nginx` |
| `image.tag` | Nginx image tag | `1.25.3` |
| `service.type` | Kubernetes service type | `LoadBalancer` |
| `service.port` | Service port | `80` |
| `service.targetPort` | Container port | `8080` |
| `autoscaling.enabled` | Enable HPA | `true` |
| `autoscaling.minReplicas` | Minimum replicas | `3` |
| `autoscaling.maxReplicas` | Maximum replicas | `10` |
| `resources.requests.cpu` | CPU request | `100m` |
| `resources.requests.memory` | Memory request | `128Mi` |
| `resources.limits.cpu` | CPU limit | `200m` |
| `resources.limits.memory` | Memory limit | `256Mi` |

### Example Custom Values

Create a `custom-values.yaml` file:

```yaml
replicaCount: 5

image:
  tag: "1.25.3"

service:
  type: LoadBalancer
  annotations:
    cloud.google.com/load-balancer-type: "Internal"

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi

autoscaling:
  enabled: true
  minReplicas: 5
  maxReplicas: 20
  targetCPUUtilizationPercentage: 70
```

## Usage

### Verify Installation

```bash
# Check deployment status
helm status nginx

# Get deployment details
kubectl get deployment nginx

# Get pods
kubectl get pods -l app.kubernetes.io/name=nginx

# Get service
kubectl get svc nginx
```

### Access the Application

#### LoadBalancer Service (Default)

```bash
# Get the LoadBalancer IP
kubectl get svc nginx -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

# Access the service
curl http://<LOADBALANCER_IP>
```

#### Using Port-Forward

```bash
kubectl port-forward svc/nginx 8080:80
# Access at http://localhost:8080
```

### Enable Ingress

Update `values.yaml` or create a custom values file:

```yaml
ingress:
  enabled: true
  className: "gce"
  annotations:
    kubernetes.io/ingress.class: gce
    kubernetes.io/ingress.global-static-ip-name: "nginx-static-ip"
  hosts:
    - host: nginx.example.com
      paths:
        - path: /
          pathType: Prefix
```

### Custom Nginx Configuration

Enable and provide custom nginx configuration:

```yaml
configMap:
  enabled: true
  data:
    nginx.conf: |
      user nginx;
      worker_processes auto;
      error_log /var/log/nginx/error.log;
      pid /var/run/nginx.pid;

      events {
          worker_connections 1024;
      }

      http {
          include /etc/nginx/mime.types;
          default_type application/octet-stream;

          server {
              listen 8080;
              location / {
                  root /usr/share/nginx/html;
                  index index.html;
              }
          }
      }
```

## GKE-Specific Features

### Workload Identity

Enable Workload Identity for secure access to GCP services:

```yaml
gke:
  workloadIdentity:
    enabled: true
    serviceAccount: "your-gcp-sa@project.iam.gserviceaccount.com"

serviceAccount:
  create: true
  annotations:
    iam.gke.io/gcp-service-account: "your-gcp-sa@project.iam.gserviceaccount.com"
```

### Internal Load Balancer

Deploy with internal load balancer:

```yaml
service:
  type: LoadBalancer
  annotations:
    cloud.google.com/load-balancer-type: "Internal"
```

## Upgrading

```bash
# Upgrade to new version
helm upgrade nginx ./nginx-helm-chart

# Upgrade with new values
helm upgrade nginx ./nginx-helm-chart -f new-values.yaml
```

## Uninstallation

```bash
helm uninstall nginx

# Uninstall from specific namespace
helm uninstall nginx -n web
```

## Troubleshooting

### Check Pod Status

```bash
kubectl get pods -l app.kubernetes.io/name=nginx
kubectl describe pod <pod-name>
```

### View Logs

```bash
kubectl logs -l app.kubernetes.io/name=nginx
kubectl logs -f <pod-name>
```

### Check HPA Status

```bash
kubectl get hpa nginx
kubectl describe hpa nginx
```

### Service Not Accessible

1. Check if LoadBalancer IP is assigned:
   ```bash
   kubectl get svc nginx
   ```

2. Check firewall rules in GCP
3. Verify pod health:
   ```bash
   kubectl get pods -l app.kubernetes.io/name=nginx
   ```

## Security Considerations

- Runs as non-root user (UID 101)
- Read-only root filesystem
- Dropped all capabilities
- Security contexts enforced
- No privilege escalation allowed

## License

This Helm chart is provided as-is for deployment purposes.

## Support

For issues and questions, contact the DevOps team or open an issue in your repository.
