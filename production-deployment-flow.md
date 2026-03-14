# Production-Ready ForgeRock Deployment Flow

## 🎯 Overview

This document outlines the complete CI/CD pipeline and deployment architecture for ForgeRock Identity Platform in a production Azure environment.

## 📋 Complete Architecture Flow

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           PRODUCTION DEPLOYMENT FLOW                             │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│  STAGE 1: SOURCE & ARTIFACT MANAGEMENT                                          │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │  ForgeRock Official Images                                                 │ │
│  │  • us-docker.pkg.dev/forgeops-public/images/am:7.5.0                       │ │
│  │  • us-docker.pkg.dev/forgeops-public/images/idm:7.5.0                      │ │
│  │  • us-docker.pkg.dev/forgeops-public/images/ds:7.5.0                       │ │
│  │  • us-docker.pkg.dev/forgeops-public/images/ig:7.5.0                       │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
│                                      ↓                                          │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │  JFrog Artifactory (Enterprise Artifact Repository)                        │ │
│  │                                                                             │ │
│  │  ┌──────────────────────────────────────────────────────────────────────┐ │ │
│  │  │  Remote Repository (Proxy)                                           │ │ │
│  │  │  • Caches ForgeRock images                                           │ │ │
│  │  │  • Reduces external bandwidth                                        │ │ │
│  │  │  • Provides availability if upstream is down                         │ │ │
│  │  └──────────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                             │ │
│  │  ┌──────────────────────────────────────────────────────────────────────┐ │ │
│  │  │  Local Repository                                                    │ │ │
│  │  │  • Stores custom-built images                                        │ │ │
│  │  │  • Stores configuration artifacts                                    │ │ │
│  │  │  • Stores Helm charts                                                │ │ │
│  │  └──────────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                             │ │
│  │  ┌──────────────────────────────────────────────────────────────────────┐ │ │
│  │  │  Virtual Repository                                                  │ │ │
│  │  │  • Unified view of remote + local                                    │ │ │
│  │  │  • Single endpoint for pipeline                                      │ │ │
│  │  └──────────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                             │ │
│  │  ┌──────────────────────────────────────────────────────────────────────┐ │ │
│  │  │  Security Features                                                   │ │ │
│  │  │  • Xray: Vulnerability scanning                                      │ │ │
│  │  │  • Risk score calculation                                            │ │ │
│  │  │  • License compliance                                                │ │ │
│  │  │  • Policy enforcement (block high-risk images)                       │ │ │
│  │  └──────────────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│  STAGE 2: CI/CD PIPELINE (Azure DevOps / Jenkins / GitHub Actions)             │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │  Source Code Repository (Git)                                              │ │
│  │  • Custom configurations                                                   │ │
│  │  • Dockerfiles for customization                                           │ │
│  │  • Helm chart values                                                       │ │
│  │  • Infrastructure as Code (Terraform/Bicep)                                │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
│                                      ↓                                          │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │  CI Pipeline Stages                                                        │ │
│  │                                                                             │ │
│  │  1. Code Checkout                                                          │ │
│  │     └─ Pull from Git repository                                            │ │
│  │                                                                             │ │
│  │  2. Build Custom Images                                                    │ │
│  │     ├─ Pull base image from JFrog Artifactory                              │ │
│  │     ├─ Add custom configurations                                           │ │
│  │     ├─ Add custom scripts/plugins                                          │ │
│  │     └─ Build: docker build -t custom-am:7.5.0-prod .                       │ │
│  │                                                                             │ │
│  │  3. Security Scanning                                                      │ │
│  │     ├─ Trivy scan (vulnerabilities)                                        │ │
│  │     ├─ Hadolint (Dockerfile linting)                                       │ │
│  │     ├─ SAST (Static Application Security Testing)                          │ │
│  │     └─ Fail if critical vulnerabilities found                              │ │
│  │                                                                             │ │
│  │  4. Unit & Integration Tests                                               │ │
│  │     ├─ Run container locally                                               │ │
│  │     ├─ Health check tests                                                  │ │
│  │     └─ Configuration validation                                            │ │
│  │                                                                             │ │
│  │  5. Push to JFrog Artifactory (Local)                                      │ │
│  │     └─ Tag: jfrog.company.com/forgerock-local/am:7.5.0-prod-build123       │ │
│  │                                                                             │ │
│  │  6. Promote to Azure Container Registry                                    │ │
│  │     ├─ Pull from JFrog                                                     │ │
│  │     ├─ Re-tag for ACR                                                      │ │
│  │     └─ Push: acrforgerockprod.azurecr.io/am:7.5.0-prod                     │ │
│  │                                                                             │ │
│  │  7. Update Helm Chart                                                      │ │
│  │     ├─ Update image tags in values.yaml                                    │ │
│  │     ├─ Package Helm chart                                                  │ │
│  │     └─ Push to chart repository                                            │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
│                                      ↓                                          │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │  CD Pipeline Stages                                                        │ │
│  │                                                                             │ │
│  │  1. Deploy to DEV Environment                                              │ │
│  │     ├─ Namespace: forgerock-dev                                            │ │
│  │     ├─ Automated deployment                                                │ │
│  │     └─ Smoke tests                                                         │ │
│  │                                                                             │ │
│  │  2. Deploy to QA/Staging Environment                                       │ │
│  │     ├─ Namespace: forgerock-staging                                        │ │
│  │     ├─ Manual approval gate                                                │ │
│  │     ├─ Full integration tests                                              │ │
│  │     └─ Performance tests                                                   │ │
│  │                                                                             │ │
│  │  3. Deploy to PRODUCTION                                                   │ │
│  │     ├─ Namespace: forgerock-prod                                           │ │
│  │     ├─ Manual approval (Change Management)                                 │ │
│  │     ├─ Blue-Green or Canary deployment                                     │ │
│  │     ├─ Health checks                                                       │ │
│  │     └─ Rollback capability                                                 │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│  STAGE 3: AZURE CONTAINER REGISTRY (ACR)                                        │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │  ACR: acrforgerockprod.azurecr.io                                          │ │
│  │  SKU: Premium                                                              │ │
│  │                                                                             │ │
│  │  Repositories:                                                             │ │
│  │  ├─ am:7.5.0-prod                                                          │ │
│  │  ├─ idm:7.5.0-prod                                                         │ │
│  │  ├─ ds:7.5.0-prod                                                          │ │
│  │  ├─ ig:7.5.0-prod                                                          │ │
│  │  ├─ admin-ui:7.5.0-prod                                                    │ │
│  │  ├─ end-user-ui:7.5.0-prod                                                 │ │
│  │  └─ login-ui:7.5.0-prod                                                    │ │
│  │                                                                             │ │
│  │  Features:                                                                 │ │
│  │  • Geo-replication (multi-region)                                          │ │
│  │  • Microsoft Defender for Container scanning                               │ │
│  │  • Private endpoint (no public access)                                     │ │
│  │  • RBAC integration with Azure AD                                          │ │
│  │  • Retention policies (keep last 10 tags)                                  │ │
│  │  • Webhook triggers for deployments                                        │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│  STAGE 4: AKS DEPLOYMENT (PRODUCTION)                                           │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │  AKS Cluster: aks-forgerock-prod                                           │ │
│  │  Region: East US (Primary), West US (DR)                                   │ │
│  │  Kubernetes Version: 1.28.x                                                │ │
│  │                                                                             │ │
│  │  ┌──────────────────────────────────────────────────────────────────────┐ │ │
│  │  │  NAMESPACE STRATEGY (Environment-based)                              │ │ │
│  │  │                                                                       │ │ │
│  │  │  ┌────────────────────────────────────────────────────────────────┐ │ │ │
│  │  │  │  Namespace: forgerock-prod                                     │ │ │ │
│  │  │  │  Purpose: Production workloads                                 │ │ │ │
│  │  │  │                                                                 │ │ │ │
│  │  │  │  Deployments (Stateless):                                      │ │ │ │
│  │  │  │  ├─ am (2-10 replicas, HPA enabled)                            │ │ │ │
│  │  │  │  ├─ idm (2-5 replicas, HPA enabled)                            │ │ │ │
│  │  │  │  ├─ admin-ui (2-3 replicas)                                    │ │ │ │
│  │  │  │  ├─ end-user-ui (2-5 replicas)                                 │ │ │ │
│  │  │  │  ├─ login-ui (2-5 replicas)                                    │ │ │ │
│  │  │  │  └─ ig (2-3 replicas)                                          │ │ │ │
│  │  │  │                                                                 │ │ │ │
│  │  │  │  StatefulSets (Stateful):                                      │ │ │ │
│  │  │  │  ├─ ds-idrepo (3 replicas for HA)                              │ │ │ │
│  │  │  │  │  └─ PVC: 500 GB Premium SSD each                            │ │ │ │
│  │  │  │  └─ ds-cts (3 replicas for HA)                                 │ │ │ │
│  │  │  │     └─ PVC: 200 GB Premium SSD each                            │ │ │ │
│  │  │  │                                                                 │ │ │ │
│  │  │  │  Resource Quotas:                                              │ │ │ │
│  │  │  │  • CPU: 100 cores                                              │ │ │ │
│  │  │  │  • Memory: 400 GB                                              │ │ │ │
│  │  │  │  • Persistent Volumes: 50                                      │ │ │ │
│  │  │  └────────────────────────────────────────────────────────────────┘ │ │ │
│  │  │                                                                       │ │ │
│  │  │  ┌────────────────────────────────────────────────────────────────┐ │ │ │
│  │  │  │  Namespace: forgerock-staging                                  │ │ │ │
│  │  │  │  Purpose: Pre-production testing                               │ │ │ │
│  │  │  │  • Same structure as prod, smaller scale                       │ │ │ │
│  │  │  │  • 1-2 replicas per service                                    │ │ │ │
│  │  │  └────────────────────────────────────────────────────────────────┘ │ │ │
│  │  │                                                                       │ │ │
│  │  │  ┌────────────────────────────────────────────────────────────────┐ │ │ │
│  │  │  │  Namespace: forgerock-dev                                      │ │ │ │
│  │  │  │  Purpose: Development testing                                  │ │ │ │
│  │  │  │  • Minimal resources                                           │ │ │ │
│  │  │  │  • 1 replica per service                                       │ │ │ │
│  │  │  └────────────────────────────────────────────────────────────────┘ │ │ │
│  │  └──────────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                             │ │
│  │  ┌──────────────────────────────────────────────────────────────────────┐ │ │
│  │  │  SERVICE MESH: ISTIO                                                 │ │ │
│  │  │                                                                       │ │ │
│  │  │  ┌────────────────────────────────────────────────────────────────┐ │ │ │
│  │  │  │  Istio Ingress Gateway (External Traffic)                     │ │ │ │
│  │  │  │  • Replaces/Complements NGINX Ingress                         │ │ │ │
│  │  │  │  • TLS termination                                            │ │ │ │
│  │  │  │  • Advanced routing (A/B testing, canary)                     │ │ │ │
│  │  │  │  • Rate limiting                                              │ │ │ │
│  │  │  │  • WAF integration                                            │ │ │ │
│  │  │  │  • mTLS for external clients (optional)                       │ │ │ │
│  │  │  └────────────────────────────────────────────────────────────────┘ │ │ │
│  │  │                                                                       │ │ │
│  │  │  ┌────────────────────────────────────────────────────────────────┐ │ │ │
│  │  │  │  Istio Service Mesh (Internal Traffic)                        │ │ │ │
│  │  │  │  • Automatic mTLS between services                            │ │ │ │
│  │  │  │  • Traffic management (retries, timeouts)                     │ │ │ │
│  │  │  │  • Circuit breaking                                           │ │ │ │
│  │  │  │  • Observability (distributed tracing)                        │ │ │ │
│  │  │  │  • Service-to-service authorization                           │ │ │ │
│  │  │  │                                                                │ │ │ │
│  │  │  │  Example: AM → DS-IDRepo                                      │ │ │ │
│  │  │  │  • Encrypted with mTLS automatically                          │ │ │ │
│  │  │  │  • Retries: 3 attempts                                        │ │ │ │
│  │  │  │  • Timeout: 30s                                               │ │ │ │
│  │  │  │  • Circuit breaker: Open after 5 consecutive failures         │ │ │ │
│  │  │  └────────────────────────────────────────────────────────────────┘ │ │ │
│  │  │                                                                       │ │ │
│  │  │  ┌────────────────────────────────────────────────────────────────┐ │ │ │
│  │  │  │  Istio Egress Gateway (Outbound Traffic)                      │ │ │ │
│  │  │  │  • Controls traffic leaving the cluster                       │ │ │ │
│  │  │  │  • Logs all external API calls                               │ │ │ │
│  │  │  │  • Enforces egress policies                                   │ │ │ │
│  │  │  │  • TLS origination for external services                      │ │ │ │
│  │  │  └────────────────────────────────────────────────────────────────┘ │ │ │
│  │  └──────────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                             │ │
│  │  ┌──────────────────────────────────────────────────────────────────────┐ │ │
│  │  │  NETWORK POLICIES: CALICO                                            │ │ │
│  │  │                                                                       │ │ │
│  │  │  Layer 3/4 Network Security:                                         │ │ │
│  │  │  • Default deny all ingress/egress                                   │ │ │ │
│  │  │  • Explicit allow rules:                                             │ │ │
│  │  │    ├─ Allow: AM → DS-IDRepo (port 1636)                              │ │ │
│  │  │    ├─ Allow: AM → DS-CTS (port 1636)                                 │ │ │
│  │  │    ├─ Allow: IDM → DS-IDRepo (port 1636)                             │ │ │
│  │  │    ├─ Deny: UIs → DS (must go through AM/IDM)                        │ │ │
│  │  │    └─ Allow: All → DNS (port 53)                                     │ │ │
│  │  │                                                                       │ │ │
│  │  │  Namespace Isolation:                                                │ │ │
│  │  │  • forgerock-prod cannot talk to forgerock-dev                       │ │ │
│  │  │  • Cross-namespace traffic explicitly allowed only                   │ │ │
│  │  └──────────────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│  STAGE 5: EXTERNAL SERVICES & INTEGRATIONS                                      │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │  Azure Key Vault                                                           │ │
│  │  Name: kv-forgerock-prod                                                   │ │
│  │                                                                             │ │
│  │  Secrets stored:                                                            │ │
│  │  ├─ ds-passwords (directory manager, monitor)                              │ │
│  │  ├─ am-keystore-password                                                   │ │
│  │  ├─ am-encryption-keys                                                     │ │
│  │  ├─ idm-admin-password                                                     │ │
│  │  ├─ database-connection-strings                                            │ │
│  │  └─ tls-certificates                                                       │ │
│  │                                                                             │ │
│  │  Integration:                                                              │ │
│  │  • CSI Secret Store driver in AKS                                          │ │
│  │  • Secrets mounted as volumes in pods                                      │ │
│  │  • Automatic rotation supported                                            │ │
│  │  • Audit logging enabled                                                   │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │  Azure Storage (StorageClass)                                              │ │
│  │                                                                             │ │
│  │  StorageClass: fast-premium                                                │ │
│  │  • Provisioner: disk.csi.azure.com                                         │ │
│  │  • Type: Premium_LRS (Premium SSD)                                         │ │
│  │  • Reclaim Policy: Retain                                                  │ │
│  │  • Volume Binding: WaitForFirstConsumer                                    │ │
│  │  • Encryption: Azure SSE with customer-managed keys                        │ │
│  │                                                                             │ │
│  │  Persistent Volumes:                                                       │ │
│  │  ├─ ds-idrepo-0: 500 GB (IOPS: 2,300, Throughput: 150 MB/s)               │ │
│  │  ├─ ds-idrepo-1: 500 GB                                                    │ │
│  │  ├─ ds-idrepo-2: 500 GB                                                    │ │
│  │  ├─ ds-cts-0: 200 GB (IOPS: 1,100, Throughput: 125 MB/s)                  │ │
│  │  ├─ ds-cts-1: 200 GB                                                       │ │
│  │  └─ ds-cts-2: 200 GB                                                       │ │
│  │                                                                             │ │
│  │  Backup Strategy:                                                          │ │
│  │  • VolumeSnapshots (daily at 2 AM)                                         │ │
│  │  • Retention: 30 days                                                      │ │
│  │  • Cross-region replication                                                │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## 🏗️ Production Recommendations

### 1. **Namespace Strategy**

```yaml
# Recommended: Environment-based namespaces
Environments:
  - forgerock-prod      # Production workloads
  - forgerock-staging   # Pre-production testing
  - forgerock-dev       # Development testing

# NOT Recommended: Tenant-based namespaces (sample1, epic1)
# Reason: Harder to manage, inconsistent resource allocation
```

### 2. **Image Tagging Strategy**

```
Semantic Versioning + Build Info:
  Format: <version>-<environment>-<build>
  
  Examples:
  • acrforgerockprod.azurecr.io/am:7.5.0-prod-20260314.1
  • acrforgerockprod.azurecr.io/am:7.5.0-staging-20260314.1
  • acrforgerockprod.azurecr.io/am:7.5.0-dev-20260314.1

  Tags to maintain:
  • Specific build: 7.5.0-prod-20260314.1
  • Latest prod: 7.5.0-prod-latest
  • Rollback: 7.5.0-prod-previous
```

### 3. **High Availability Configuration**

```yaml
Production Requirements:
  
  Deployments (Stateless):
    am:
      replicas: 3 minimum
      podAntiAffinity: required (spread across nodes)
      podDisruptionBudget: minAvailable: 2
      
    idm:
      replicas: 2 minimum
      podAntiAffinity: preferred
      podDisruptionBudget: minAvailable: 1
  
  StatefulSets (Stateful):
    ds-idrepo:
      replicas: 3 (for quorum)
      podAntiAffinity: required (different availability zones)
      podDisruptionBudget: maxUnavailable: 1
      
    ds-cts:
      replicas: 3 (for quorum)
      podAntiAffinity: required
      podDisruptionBudget: maxUnavailable: 1
```

### 4. **Resource Allocation**

```yaml
Production Resource Requests/Limits:

am:
  resources:
    requests:
      cpu: 2000m
      memory: 4Gi
    limits:
      cpu: 4000m
      memory: 8Gi

idm:
  resources:
    requests:
      cpu: 1000m
      memory: 2Gi
    limits:
      cpu: 2000m
      memory: 4Gi

ds-idrepo:
  resources:
    requests:
      cpu: 4000m
      memory: 16Gi
    limits:
      cpu: 8000m
      memory: 32Gi

ds-cts:
  resources:
    requests:
      cpu: 2000m
      memory: 8Gi
    limits:
      cpu: 4000m
      memory: 16Gi
```

### 5. **Security Hardening**

```yaml
Security Measures:

1. Network Security:
   • Istio mTLS: Enabled for all services
   • Calico Network Policies: Default deny, explicit allow
   • Private AKS cluster (no public API endpoint)
   • Private ACR (no public access)

2. Pod Security:
   • Pod Security Standards: Restricted
   • Non-root containers: runAsUser: 11111
   • Read-only root filesystem where possible
   • Drop all capabilities, add only required

3. Secrets Management:
   • Azure Key Vault for all secrets
   • CSI Secret Store driver
   • No secrets in environment variables
   • Automatic rotation enabled

4. Image Security:
   • Signed images only (Notary/Cosign)
   • Vulnerability scanning in pipeline
   • No latest tags in production
   • Immutable tags in ACR

5. Access Control:
   • Azure AD integration for AKS
   • RBAC for namespace isolation
   • Service accounts with minimal permissions
   • Audit logging enabled
```

### 6. **Monitoring & Observability**

```yaml
Monitoring Stack:

1. Metrics:
   • Prometheus (metrics collection)
   • Grafana (visualization)
   • Azure Monitor (cloud-native)
   • Custom dashboards for ForgeRock components

2. Logging:
   • Fluent Bit (log forwarding)
   • Azure Log Analytics (storage & analysis)
   • Retention: 90 days
   • Log levels: INFO (prod), DEBUG (dev)

3. Tracing:
   • Istio distributed tracing
   • Jaeger/Zipkin integration
   • Trace all authentication flows

4. Alerting:
   • Azure Monitor Alerts
   • PagerDuty integration
   • Alert on:
     - Pod restarts > 3 in 5 minutes
     - CPU/Memory > 80%
     - Disk usage > 85%
     - Authentication failures > threshold
     - Service latency > 2s (p95)
```

### 7. **Deployment Strategy**

```yaml
Production Deployment:

Strategy: Blue-Green or Canary

Blue-Green:
  1. Deploy new version to "green" environment
  2. Run smoke tests
  3. Switch traffic from "blue" to "green"
  4. Monitor for 1 hour
  5. If issues: Switch back to "blue"
  6. If stable: Decommission "blue"

Canary:
  1. Deploy new version (10% traffic)
  2. Monitor metrics for 30 minutes
  3. Increase to 50% traffic
  4. Monitor for 30 minutes
  5. Increase to 100% traffic
  6. Monitor for 1 hour
  7. If issues at any stage: Rollback

Rollback Plan:
  • Keep previous version images
  • Helm rollback command ready
  • Database migration rollback scripts
  • RTO: 15 minutes
  • RPO: 0 (no data loss)
```

### 8. **Backup & Disaster Recovery**

```yaml
Backup Strategy:

1. Application Configuration:
   • Git repository (source of truth)
   • Helm chart values backed up
   • AM/IDM configuration exported daily

2. Persistent Data:
   • DS-IDRepo: VolumeSnapshot daily
   • DS-CTS: VolumeSnapshot daily
   • Retention: 30 days
   • Cross-region replication

3. Disaster Recovery:
   • Multi-region deployment (Active-Passive)
   • Primary: East US
   • DR: West US
   • RPO: 1 hour
   • RTO: 4 hours
   • Automated failover testing monthly
```

## 📋 Production Checklist

```
Pre-Production:
☐ Security scan passed (no critical vulnerabilities)
☐ Performance testing completed
☐ Load testing completed (expected peak + 50%)
☐ Disaster recovery tested
☐ Backup/restore tested
☐ Monitoring dashboards created
☐ Alerts configured and tested
☐ Runbooks documented
☐ On-call rotation established
☐ Change management approval obtained

Production Deployment:
☐ Maintenance window scheduled
☐ Stakeholders notified
☐ Rollback plan documented
☐ Database backups verified
☐ Health checks passing
☐ Canary deployment successful
☐ Metrics within normal range
☐ No errors in logs
☐ User acceptance testing passed
☐ Post-deployment verification complete

Post-Production:
☐ Monitor for 24 hours
☐ Review metrics and logs
☐ Update documentation
☐ Conduct retrospective
☐ Archive deployment artifacts
```

## 🎯 Key Differences: Current vs Production-Ready

| Aspect | Current (Diagram) | Production Recommendation |
|--------|------------------|---------------------------|
| **Namespaces** | sample1, epic1 (tenant-based) | forgerock-prod, forgerock-staging, forgerock-dev |
| **Replicas** | Not specified | AM: 3+, IDM: 2+, DS: 3 (HA) |
| **Service Mesh** | Istio mentioned | Istio with mTLS, circuit breaking, retries |
| **Network Policy** | Calico mentioned | Calico + Istio for defense in depth |
| **Storage** | StorageClass | Premium SSD, encrypted, cross-region backup |
| **Secrets** | KeyVault | KeyVault + CSI driver, auto-rotation |
| **Monitoring** | Not specified | Prometheus, Grafana, Azure Monitor, alerts |
| **Deployment** | Pipeline | Blue-Green/Canary with automated rollback |
| **DR** | Not specified | Multi-region Active-Passive, RTO: 4h |
