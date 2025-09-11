# DS Gateway Helm Chart

A Helm chart for deploying Apache APISIX as a data plane gateway for the HIRO microservices architecture. This chart is designed to work seamlessly with Fleet GitOps deployments.

## Overview

This chart deploys Apache APISIX in **data plane mode** (standalone) as an API gateway that routes traffic to various microservices in the HIRO ecosystem. It's specifically configured for Kubernetes environments and designed to be managed through Fleet GitOps workflows.

In this chart I am using real services and namespace related to NextGen needs but the approach can be applied to any values or services 

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Ingress       │    │   DS Gateway    │    │  Microservices  │
│  (External)     │────│   (APISIX)      │────│   (Catalog,     │
│                 │    │                 │    │    Search)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Key Components

- **Apache APISIX**: High-performance API gateway running in data plane mode
- **ConfigMaps**: Store APISIX configuration and route definitions
- **Service**: Exposes the gateway within the cluster
- **Ingress**: Provides external access to the gateway
- **Deployment**: Manages the APISIX pod lifecycle

## Repository Structure

```
ds-gateway/
├── Chart.yaml              # Helm chart metadata
├── values.yaml             # Default configuration values
├── templates/
│   ├── _helpers.tpl        # Helm template helpers
│   ├── configmap.yaml      # APISIX configuration ConfigMap
│   ├── deployment.yaml     # APISIX deployment
│   ├── service.yaml        # Kubernetes service
│   └── ingress.yaml        # Ingress for external access
└── README.md              # This file
```

## Configuration

### APISIX Configuration

The chart configures APISIX with the following key settings:

- **Data Plane Mode**: Runs without admin API for security
- **YAML Configuration**: Uses file-based configuration instead of etcd
- **Port 9080**: Default listening port for HTTP traffic
- **Health Checks**: Built-in health monitoring for upstream services

### Route Configuration

Routes are defined in `values.yaml` under `config.routesConfig`. The chart includes:

#### Default Routes

1. **Health Check Route** (`/health`)
   - Simple health endpoint using httpbin.org
   - Used for application health monitoring

2. **Test Routes** (`/anything/*`)
   - Development/testing routes using httpbin.org

#### Production Routes

1. **Catalog Service** (`/catalog/*`)
   - Routes to: `ds-catalog.hus.svc.cluster.local:8081`
   - Features: Health checks, rate limiting, request timeout
   - Path rewriting: `/catalog/xyz` → `/xyz`

2. **Search Service** (`/search/*`)
   - Routes to: `ds-search.hus.svc.cluster.local:8080`
   - Features: Health checks, rate limiting, request timeout
   - Path rewriting: `/search/xyz` → `/xyz`

### Route Features

Each production route includes:
- **Rate Limiting**: 500 requests/sec with burst of 200
- **Health Checks**: Active monitoring every 5 seconds
- **Timeouts**: 30-second request timeouts
- **Path Rewriting**: Automatic path transformation
- **Load Balancing**: Round-robin distribution

## Fleet GitOps Integration

This chart is designed to work with **Rancher Fleet** for GitOps deployments:

### Chart Repository (This Repo)
- Contains the reusable Helm chart
- Provides sensible defaults
- Maintains infrastructure logic

### GitOps Repository (Your Deployment Repo)
```yaml
# fleet.yaml
helm:
  repo: <your-chart-repository>
  chart: ds-gateway
  version: "0.1.0"
  valuesFiles:
    - values.yaml

# values.yaml (override chart defaults)
ingress:
  host: your-domain.com

config:
  routesConfig: |
    routes:
      # Your environment-specific routes
```

### Benefits of This Approach
- ✅ **Separation of Concerns**: Chart logic vs environment config
- ✅ **Reusability**: Same chart across environments
- ✅ **Version Control**: All changes tracked in Git
- ✅ **Fleet Native**: Uses Fleet's built-in value override mechanism

## Deployment

### Prerequisites
- Kubernetes cluster with Rancher Fleet installed
- Microservices (`ds-catalog`, `ds-search`) deployed in `hus` namespace, (the values here to fit with NextGen needs, you can update it.)
- Ingress controller configured

### Using Fleet

1. **Add this chart to your Fleet GitOps repository**
2. **Create environment-specific values.yaml**
3. **Configure fleet.yaml to reference this chart**
4. **Commit and push - Fleet handles the rest**

### Manual Deployment (Development)

```bash
# Install with default values
helm install ds-gateway . -n hus

# Install with custom values
helm install ds-gateway . -f custom-values.yaml -n hus

# Template for testing
helm template ds-gateway . --debug
```

## Configuration Values

### Key Values

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of APISIX replicas | `1` |
| `image.repository` | APISIX Docker image | `apache/apisix` |
| `image.tag` | Image tag | `3.9.1-debian` |
| `service.port` | Service port | `9080` |
| `ingress.enabled` | Enable ingress | `true` |
| `ingress.host` | Ingress hostname | `nextgen.hiro-develop.nl` |
| `namespace` | Target namespace | `hus` |

### Resource Limits

```yaml
resources:
  requests:
    memory: "512Mi"
    cpu: "500m"
  limits:
    memory: "1Gi"
    cpu: "1"
```

### Node Placement

The chart uses node selectors to ensure proper placement:
```yaml
nodeSelector:
  role: node-label
```

## Monitoring and Health Checks

### Application Health
- **Endpoint**: `/health`
- **Purpose**: External health monitoring
- **Backend**: Routes to httpbin.org for reliable health status

### Upstream Health Checks
Each microservice route includes:
- **Active Health Checks**: Every 5 seconds
- **Health Endpoint**: `/health-check` on each service
- **Failure Threshold**: 2 consecutive failures mark as unhealthy
- **Recovery**: 1 successful check marks as healthy

## Security Considerations

- **No Admin API**: APISIX runs in data plane mode without admin interface
- **Rate Limiting**: Applied to all production routes
- **Request Timeouts**: Prevent resource exhaustion
- **Internal Communication**: Services communicate within cluster network

## Troubleshooting

### Common Issues

1. **Routes not working**: Check ConfigMap generation and APISIX logs
2. **Health check failures**: Verify upstream service endpoints
3. **Rate limiting**: Adjust limits in route configuration
4. **Ingress issues**: Verify ingress controller and DNS configuration

### Debugging Commands

```bash
# Check APISIX logs
kubectl logs -l app.kubernetes.io/name=ds-gateway -n hus

# View generated configuration
kubectl get configmap ds-gateway-config -o yaml -n hus

# Test internal connectivity
kubectl exec -it <apisix-pod> -n hus -- curl localhost:9080/health
```

## Contributing

When modifying this chart:
1. Update `Chart.yaml` version for releases
2. Test with `helm template` and `helm lint`
3. Validate against target Kubernetes version
4. Update this README for configuration changes

## Version History

- **0.1.0**: Initial release with basic APISIX deployment and routing 