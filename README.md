# Halloween Candy Rush - Helm Chart

Helm chart for deploying the Halloween Candy Rush game on Kubernetes.

## Overview

This Helm chart deploys the Halloween Candy Rush browser game on a Kubernetes cluster with:
- **2 replicas** for high availability
- **nginx-ingress** for external access
- **Horizontal Pod Autoscaling** (HPA) for automatic scaling
- **Health checks** for liveness and readiness
- **Resource limits** for optimal performance

## Prerequisites

1. **Kubernetes cluster** running (AWS EKS 1.33+ recommended)
2. **kubectl** configured to access your cluster
   ```bash
   aws eks --region us-east-1 update-kubeconfig --name hl-game-cluster --profile claude-aws
   ```

3. **Helm 3.x** installed
   ```bash
   # Check Helm version
   helm version

   # Install Helm if needed
   curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
   ```

4. **nginx-ingress controller** installed in the cluster
   - If you deployed EKS using `hl-eks-terraform`, this is already installed
   - Verify: `kubectl get svc -n ingress-nginx`

5. **Metrics Server** (for HPA) - usually pre-installed on EKS
   ```bash
   # Verify metrics-server
   kubectl get deployment metrics-server -n kube-system
   ```

## Quick Start

### 1. Clone Repository

```bash
git clone https://github.com/vsb2024/hl-helm-chart.git
cd hl-helm-chart
```

### 2. Install Chart

```bash
# Install with default values
helm install halloween-game ./hl-game-html

# Or install with custom release name
helm install candy-rush ./hl-game-html

# Install in specific namespace
helm install halloween-game ./hl-game-html --namespace games --create-namespace
```

### 3. Verify Deployment

```bash
# Check pods
kubectl get pods -l app.kubernetes.io/name=hl-game-html

# Check service
kubectl get svc -l app.kubernetes.io/name=hl-game-html

# Check ingress
kubectl get ingress
```

### 4. Get Load Balancer Hostname

```bash
# Get the ingress load balancer hostname
kubectl get ingress -o jsonpath='{.items[0].status.loadBalancer.ingress[0].hostname}'
```

This hostname is needed for Cloudflare DNS configuration.

## Configuration

### values.yaml

Key configuration options:

```yaml
# Number of replicas
replicaCount: 2

# Docker image
image:
  repository: infrapublic/halloween-candy-rush
  tag: "latest"

# Ingress configuration
ingress:
  enabled: true
  className: "nginx"
  hosts:
    - host: cball.media.pp.ua
      paths:
        - path: /
          pathType: Prefix

# Autoscaling
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 70

# Resource limits
resources:
  limits:
    cpu: 200m
    memory: 128Mi
  requests:
    cpu: 100m
    memory: 64Mi
```

### Custom Values

Create a custom values file:

```yaml
# custom-values.yaml
replicaCount: 3

ingress:
  hosts:
    - host: your-domain.com
      paths:
        - path: /
          pathType: Prefix

resources:
  limits:
    cpu: 500m
    memory: 256Mi
```

Install with custom values:

```bash
helm install halloween-game ./hl-game-html -f custom-values.yaml
```

## Installation Options

### Option 1: Default Installation

```bash
helm install halloween-game ./hl-game-html
```

### Option 2: Custom Namespace

```bash
helm install halloween-game ./hl-game-html \
  --namespace games \
  --create-namespace
```

### Option 3: Override Values via CLI

```bash
helm install halloween-game ./hl-game-html \
  --set replicaCount=3 \
  --set ingress.hosts[0].host=my-game.example.com \
  --set image.tag=v1.0.0
```

### Option 4: Dry Run (Test Before Install)

```bash
# See what will be deployed without actually deploying
helm install halloween-game ./hl-game-html --dry-run --debug
```

## Upgrading

### Upgrade Release

```bash
# Upgrade with new values
helm upgrade halloween-game ./hl-game-html

# Upgrade with custom values file
helm upgrade halloween-game ./hl-game-html -f custom-values.yaml

# Upgrade and change image tag
helm upgrade halloween-game ./hl-game-html --set image.tag=v1.1.0
```

### Rollback

```bash
# View release history
helm history halloween-game

# Rollback to previous version
helm rollback halloween-game

# Rollback to specific revision
helm rollback halloween-game 2
```

## Uninstalling

```bash
# Uninstall release
helm uninstall halloween-game

# Uninstall from specific namespace
helm uninstall halloween-game --namespace games
```

## Monitoring and Debugging

### Check Release Status

```bash
# List all releases
helm list

# Get release status
helm status halloween-game

# View rendered templates
helm get manifest halloween-game
```

### Check Pods

```bash
# Get pods
kubectl get pods -l app.kubernetes.io/name=hl-game-html

# Describe pod
kubectl describe pod <pod-name>

# View logs
kubectl logs -l app.kubernetes.io/name=hl-game-html

# Follow logs
kubectl logs -f <pod-name>
```

### Check Services and Ingress

```bash
# Check service
kubectl get svc -l app.kubernetes.io/name=hl-game-html
kubectl describe svc <service-name>

# Check ingress
kubectl get ingress
kubectl describe ingress <ingress-name>

# Check nginx-ingress controller
kubectl get svc -n ingress-nginx
```

### Check HPA (Horizontal Pod Autoscaler)

```bash
# Get HPA status
kubectl get hpa

# Describe HPA
kubectl describe hpa <hpa-name>

# Watch HPA in real-time
kubectl get hpa -w
```

### Test Health Endpoints

```bash
# Port forward to test locally
kubectl port-forward svc/<service-name> 8080:80

# Test health endpoint
curl http://localhost:8080/health

# Test game
open http://localhost:8080
```

## Architecture

```
┌─────────────────┐
│   Internet      │
└────────┬────────┘
         │
┌────────▼────────┐
│  Cloudflare     │  (DNS: cball.media.pp.ua)
│  SSL/TLS Proxy  │
└────────┬────────┘
         │
┌────────▼────────┐
│  Classic ELB    │  (AWS Load Balancer)
└────────┬────────┘
         │
┌────────▼────────┐
│ nginx-ingress   │  (Ingress Controller)
│   Controller    │
└────────┬────────┘
         │
┌────────▼────────┐
│   Service       │  (ClusterIP)
│ Type: ClusterIP │
└────────┬────────┘
         │
    ┌────┴────┐
┌───▼───┐ ┌───▼───┐
│ Pod 1 │ │ Pod 2 │  (Auto-scaling 2-5 pods)
└───────┘ └───────┘
```

## Cloudflare DNS Configuration

After installing the Helm chart:

1. **Get Load Balancer hostname:**
   ```bash
   kubectl get ingress -o jsonpath='{.items[0].status.loadBalancer.ingress[0].hostname}'
   ```

   Example: `a1b2c3d4e5f6.us-east-1.elb.amazonaws.com`

2. **Configure Cloudflare:**
   ```bash
   cd ../hl-cloudflare-terraform

   # Edit terraform.auto.tfvars
   # Update load_balancer_hostname with the value from step 1

   terraform apply
   ```

3. **Wait for DNS propagation** (usually instant with Cloudflare)

4. **Access your game:**
   ```
   https://cball.media.pp.ua
   ```

## Customization Examples

### Change Domain

```yaml
# values.yaml
ingress:
  hosts:
    - host: my-custom-domain.com
      paths:
        - path: /
          pathType: Prefix
```

### Disable Autoscaling

```yaml
# values.yaml
autoscaling:
  enabled: false

replicaCount: 2
```

### Increase Resources

```yaml
# values.yaml
resources:
  limits:
    cpu: 500m
    memory: 256Mi
  requests:
    cpu: 200m
    memory: 128Mi
```

### Use Specific Image Version

```yaml
# values.yaml
image:
  repository: infrapublic/halloween-candy-rush
  tag: "v1.0.0"
  pullPolicy: Always
```

### Add Environment Variables

Edit `templates/deployment.yaml` and add:

```yaml
containers:
  - name: {{ .Chart.Name }}
    env:
      - name: ENV_NAME
        value: "production"
```

## Troubleshooting

### Issue: Pods not starting

**Check:**
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

**Common causes:**
- Image pull errors (check Docker Hub)
- Resource limits too low
- Node capacity issues

### Issue: Ingress not working

**Check:**
```bash
kubectl get ingress
kubectl describe ingress <ingress-name>
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
```

**Common causes:**
- nginx-ingress controller not installed
- Wrong ingress class name
- Load balancer provisioning in progress

### Issue: DNS not resolving

**Check:**
```bash
nslookup cball.media.pp.ua
dig cball.media.pp.ua
```

**Solution:**
- Wait for DNS propagation
- Verify Cloudflare configuration
- Check Load Balancer is healthy

### Issue: 503 Service Unavailable

**Causes:**
- Pods not ready yet
- Health checks failing
- Service selector mismatch

**Check:**
```bash
kubectl get pods -l app.kubernetes.io/name=hl-game-html
kubectl get endpoints
```

### Issue: HPA not scaling

**Check:**
```bash
kubectl get hpa
kubectl describe hpa <hpa-name>
kubectl top pods
```

**Common causes:**
- Metrics server not installed
- Resource requests not defined
- Not enough load to trigger scaling

## Performance Tips

1. **Use CDN**: Cloudflare is already configured for caching
2. **Optimize images**: Docker image is already optimized (~7MB)
3. **Enable gzip**: Already enabled in nginx configuration
4. **Set appropriate replicas**: Start with 2, adjust based on traffic
5. **Monitor metrics**: Use `kubectl top pods` to watch resource usage

## Security

The Helm chart includes:
- ✅ Security headers in nginx configuration
- ✅ Non-root container (nginx:alpine)
- ✅ Resource limits to prevent resource exhaustion
- ✅ Health checks for automatic recovery
- ✅ Service account with minimal permissions
- ✅ Network policies (recommended to add)

## Production Checklist

Before going to production:

- [ ] Configure appropriate resource limits
- [ ] Set up monitoring (Prometheus/Grafana)
- [ ] Configure logging aggregation
- [ ] Set up alerts for pod failures
- [ ] Configure backup for persistent data (if any)
- [ ] Test rolling updates
- [ ] Test pod auto-scaling under load
- [ ] Configure network policies
- [ ] Set up SSL certificate (or use Cloudflare)
- [ ] Configure rate limiting in nginx-ingress
- [ ] Review security policies

## Related Repositories

- **Game Source**: https://github.com/vsb2024/hl-game-html
- **EKS Terraform**: https://github.com/vsb2024/hl-eks-terraform
- **Cloudflare Terraform**: https://github.com/vsb2024/hl-cloudflare-terraform
- **Helm Chart**: https://github.com/vsb2024/hl-helm-chart

## Support

For issues or questions:
- Open an issue on GitHub
- Check kubectl logs for debugging
- Review Helm chart documentation: https://helm.sh/docs/

## License

MIT License - Feel free to use and modify.

---

**Happy Halloween! 🎃👻🍬**

🤖 Generated with [Claude Code](https://claude.com/claude-code)
