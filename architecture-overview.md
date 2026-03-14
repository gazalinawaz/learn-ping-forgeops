# ForgeRock Identity Platform on AKS - Complete Architecture
## Production Deployment with Istio, Calico, Azure Key Vault, and Venafi

## 📋 Document Index

This is the master overview document. For detailed information, refer to the following documents:

1. **[Secret Management Architecture](./secret-management-architecture.md)**
   - Secret taxonomy and storage strategy
   - Azure Key Vault integration
   - CSI Driver and Secret Agent configuration
   - Secret rotation mechanisms

2. **[Venafi Certificate Lifecycle](./venafi-certificate-lifecycle.md)**
   - Venafi TPP integration
   - cert-manager configuration
   - Automated certificate renewal
   - Zero-downtime certificate rotation

3. **[Istio + Calico Architecture](./istio-calico-architecture.md)**
   - Istio service mesh components
   - mTLS configuration
   - Calico network policies
   - Traffic management and observability

---

## 🎯 Executive Summary

This architecture provides a production-grade deployment of ForgeRock Identity Platform on Azure Kubernetes Service (AKS) with enterprise security and operational excellence:

### **Key Components**

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         ARCHITECTURE LAYERS                                      │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  1. INFRASTRUCTURE LAYER (Azure)                                                │
│     ├─ AKS Cluster (Kubernetes 1.28+)                                            │
│     ├─ Azure Virtual Network (10.0.0.0/16)                                       │
│     ├─ Azure Load Balancer (Public IP)                                           │
│     ├─ Azure Key Vault (Secret storage)                                          │
│     ├─ Azure Container Registry (Image storage)                                  │
│     ├─ Azure Disk (Premium SSD for DS)                                           │
│     └─ Azure Monitor (Logging and metrics)                                       │
│                                                                                  │
│  2. SERVICE MESH LAYER (Istio)                                                  │
│     ├─ Istio Control Plane (istiod)                                              │
│     ├─ Istio Ingress Gateway (replaces NGINX)                                    │
│     ├─ Envoy Sidecars (injected into all pods)                                   │
│     ├─ mTLS (automatic mutual TLS)                                               │
│     └─ Traffic Management (routing, retries, circuit breaking)                   │
│                                                                                  │
│  3. NETWORK SECURITY LAYER (Calico)                                             │
│     ├─ Network Policies (Layer 3/4 filtering)                                    │
│     ├─ Pod-to-pod restrictions                                                   │
│     ├─ Default deny-all policies                                                 │
│     └─ Egress control                                                            │
│                                                                                  │
│  4. APPLICATION LAYER (ForgeRock)                                               │
│     ├─ Access Manager (AM) - Authentication                                      │
│     ├─ Identity Manager (IDM) - User management                                  │
│     ├─ Directory Services (DS) - LDAP directory                                  │
│     ├─ Identity Gateway (IG) - Reverse proxy                                     │
│     └─ UI Components (Admin, End User, Login)                                    │
│                                                                                  │
│  5. SECRET MANAGEMENT LAYER                                                     │
│     ├─ Azure Key Vault (Source of truth)                                         │
│     ├─ Secrets Store CSI Driver (Mount secrets)                                  │
│     ├─ ForgeRock Secret Agent (Generate complex secrets)                         │
│     └─ Venafi + cert-manager (Certificate lifecycle)                             │
│                                                                                  │
│  6. OBSERVABILITY LAYER                                                         │
│     ├─ Prometheus (Metrics)                                                      │
│     ├─ Grafana (Dashboards)                                                      │
│     ├─ Jaeger (Distributed tracing)                                              │
│     └─ Azure Monitor (Logs and alerts)                                           │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🏗️ High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              INTERNET                                            │
└────────────────────────────────┬────────────────────────────────────────────────┘
                                 │
                                 ↓
┌─────────────────────────────────────────────────────────────────────────────────┐
│  AZURE INFRASTRUCTURE                                                            │
│                                                                                  │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────────────────────┐  │
│  │ Azure DNS      │  │ Azure LB       │  │ Azure Front Door (Optional)      │  │
│  │ • A Records    │  │ • Public IP    │  │ • WAF, DDoS Protection           │  │
│  └────────────────┘  └────────────────┘  └──────────────────────────────────┘  │
│                                 ↓                                                │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │  Virtual Network (10.0.0.0/16)                                           │  │
│  │                                                                           │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │  │
│  │  │  Subnet: aks-subnet (10.0.1.0/24)                                  │  │  │
│  │  │  • NSG: Allow 80, 443 from Internet                                │  │  │
│  │  │  • Azure CNI (pods get VNet IPs)                                   │  │  │
│  │  └────────────────────────────────────────────────────────────────────┘  │  │
│  │                                                                           │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │  │
│  │  │  Subnet: private-endpoints (10.0.3.0/24)                           │  │  │
│  │  │  • Private Endpoint → Key Vault                                    │  │  │
│  │  │  • Private Endpoint → ACR                                          │  │  │
│  │  └────────────────────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
                                 ↓
┌─────────────────────────────────────────────────────────────────────────────────┐
│  AKS CLUSTER                                                                     │
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │  ISTIO SERVICE MESH                                                      │  │
│  │                                                                           │  │
│  │  Namespace: istio-system                                                 │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │  │
│  │  │  istiod (Control Plane)                                            │  │  │
│  │  │  • Service discovery                                               │  │  │
│  │  │  • Certificate authority (Citadel)                                 │  │  │
│  │  │  • Configuration distribution                                      │  │  │
│  │  └────────────────────────────────────────────────────────────────────┘  │  │
│  │                                                                           │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │  │
│  │  │  Istio Ingress Gateway (3 replicas)                                │  │  │
│  │  │  • External IP: 20.x.x.x                                           │  │  │
│  │  │  • TLS termination (Venafi cert)                                   │  │  │
│  │  │  • Routes to ForgeRock services                                    │  │  │
│  │  └────────────────────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                 ↓                                                │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │  FORGEROCK APPLICATIONS                                                  │  │
│  │                                                                           │  │
│  │  Namespace: forgerock-prod (istio-injection=enabled)                     │  │
│  │                                                                           │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                   │  │
│  │  │ AM (3 pods)  │  │ IDM (2 pods) │  │ IG (2 pods)  │                   │  │
│  │  │ + Envoy      │  │ + Envoy      │  │ + Envoy      │                   │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                   │  │
│  │                                                                           │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                   │  │
│  │  │ Admin UI     │  │ End User UI  │  │ Login UI     │                   │  │
│  │  │ + Envoy      │  │ + Envoy      │  │ + Envoy      │                   │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                   │  │
│  │                                                                           │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │  │
│  │  │  DS StatefulSets                                                   │  │  │
│  │  │  ┌──────────────┐  ┌──────────────┐                                │  │  │
│  │  │  │ DS-IDRepo    │  │ DS-CTS       │                                │  │  │
│  │  │  │ (3 replicas) │  │ (3 replicas) │                                │  │  │
│  │  │  │ + Envoy      │  │ + Envoy      │                                │  │  │
│  │  │  │ + PVC 500GB  │  │ + PVC 200GB  │                                │  │  │
│  │  │  └──────────────┘  └──────────────┘                                │  │  │
│  │  └────────────────────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │  CALICO NETWORK POLICIES                                                 │  │
│  │  • Default deny all                                                      │  │
│  │  • Allow Istio Gateway → Apps                                            │  │
│  │  • Allow AM → DS, IDM                                                    │  │
│  │  • Allow IDM → DS                                                        │  │
│  │  • Allow DS replication                                                  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
                                 ↓
┌─────────────────────────────────────────────────────────────────────────────────┐
│  AZURE SERVICES                                                                  │
│                                                                                  │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────────────────────┐  │
│  │ Key Vault      │  │ ACR            │  │ Azure Monitor                    │  │
│  │ • Secrets      │  │ • Images       │  │ • Container Insights             │  │
│  │ • Certificates │  │ • Helm charts  │  │ • Log Analytics                  │  │
│  │ • Venafi sync  │  │                │  │ • Alerts                         │  │
│  └────────────────┘  └────────────────┘  └──────────────────────────────────┘  │
│                                                                                  │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────────────────────┐  │
│  │ Azure Disk     │  │ Azure Backup   │  │ Venafi TPP (External)            │  │
│  │ • Premium SSD  │  │ • Snapshots    │  │ • Certificate Authority          │  │
│  │ • CSI Driver   │  │ • Retention    │  │ • Policy enforcement             │  │
│  └────────────────┘  └────────────────┘  └──────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔐 Secret Management Summary

### **Where Secrets Are Stored**

| Secret Type | Primary Storage | Access Method | Rotation |
|-------------|-----------------|---------------|----------|
| **Passwords** | Azure Key Vault | CSI Driver | Manual, 90 days |
| **Encryption Keys** | Azure Key Vault | CSI Driver | Blue-green, 6 months |
| **TLS Certificates** | K8s Secrets (cert-manager) | Volume mount | Automated, 30 days before expiry |
| **Keystores** | K8s Secrets (Secret Agent) | Volume mount | Generated once |
| **Truststores** | K8s Secrets (Secret Agent) | Volume mount | When CA changes |

### **Secret Flow**

```
1. Secrets created in Azure Key Vault (manual or Secret Agent)
2. CSI Driver mounts secrets into pods as files
3. Applications read secrets from mounted files
4. Secrets synced on pod restart (not real-time)
5. Rotation: Update in Key Vault → Restart pods
```

---

## 🔒 Certificate Management Summary

### **Venafi Integration**

```
1. cert-manager requests certificate from Venafi TPP
2. Venafi validates request against policy
3. Venafi forwards to CA (DigiCert/Entrust/Internal)
4. CA issues certificate
5. cert-manager creates Kubernetes Secret
6. Istio Gateway hot-reloads certificate (zero downtime)
7. Certificate auto-renewed 30 days before expiry
```

### **Certificates in Use**

| Certificate | Issuer | Validity | Used By | Renewal |
|-------------|--------|----------|---------|---------|
| **identity-platform-tls** | Venafi → DigiCert | 90 days | Istio Ingress Gateway | Automated |
| **ds-ssl-keypair** | Venafi → Internal CA | 365 days | DS LDAPS | Automated |
| **platform-ca** | Secret Agent | 10 years | Truststore | Manual |

---

## 🌐 Istio + Calico Summary

### **Istio Service Mesh**

**Benefits:**
- **mTLS**: Automatic mutual TLS between all services
- **Traffic Management**: Routing, retries, circuit breaking, load balancing
- **Observability**: Metrics, logs, distributed tracing
- **Security**: Identity-based authorization, SPIFFE

**Components:**
- **istiod**: Control plane (service discovery, config, CA)
- **Ingress Gateway**: Replaces NGINX, TLS termination
- **Envoy Sidecars**: Injected into every pod, handles mTLS

### **Calico Network Policies**

**Benefits:**
- **Layer 3/4 Security**: IP and port-based filtering
- **Default Deny**: Explicit allow-list approach
- **Pod Isolation**: Restrict pod-to-pod communication
- **Egress Control**: Control outbound traffic

**Policies:**
- Allow Istio Gateway → ForgeRock apps
- Allow AM → DS, IDM
- Allow IDM → DS
- Allow DS replication
- Deny all other traffic

### **Defense in Depth**

```
Layer 7 (Istio):     HTTP routing, mTLS, retries, circuit breaking
Layer 4 (Calico):    IP/port filtering, pod isolation
Layer 3 (Azure NSG): Subnet-level filtering
Application:         ForgeRock authentication and authorization
```

---

## 📊 Traffic Flow Example

### **User Login Flow**

```
1. User → Azure LB (HTTPS)
2. Azure LB → Istio Ingress Gateway (TLS termination with Venafi cert)
3. Istio Gateway → Login UI pod (mTLS via Envoy sidecar)
   └─ Calico: Check source=Istio Gateway, allow
4. Login UI → AM pod (mTLS via Envoy sidecars)
   └─ Calico: Check source=Login UI, allow
5. AM → DS pod (mTLS via Envoy sidecars, wraps LDAP)
   └─ Calico: Check source=AM, allow
6. DS validates credentials
7. Response flows back through same path (all mTLS encrypted)
8. User logged in

Security applied:
• TLS encryption (Venafi certificate)
• mTLS between all services (Istio)
• Network policies (Calico)
• Application authentication (ForgeRock)
```

---

## 🚀 Deployment Workflow

### **Initial Deployment**

```bash
# 1. Create AKS cluster with Azure CNI and Calico
az aks create \
  --resource-group forgerock-prod \
  --name forgerock-aks \
  --network-plugin azure \
  --network-policy calico \
  --enable-managed-identity \
  --node-count 3 \
  --node-vm-size Standard_D8s_v3

# 2. Install Istio
istioctl install -f istio-production-profile.yaml

# 3. Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# 4. Install Secrets Store CSI Driver
helm repo add secrets-store-csi-driver https://kubernetes-sigs.github.io/secrets-store-csi-driver/charts
helm install csi-secrets-store secrets-store-csi-driver/secrets-store-csi-driver --namespace kube-system

# 5. Install Azure Key Vault Provider
kubectl apply -f https://raw.githubusercontent.com/Azure/secrets-store-csi-driver-provider-azure/master/deployment/provider-azure-installer.yaml

# 6. Create Azure Key Vault and populate secrets
az keyvault create --name kv-forgerock-prod --resource-group forgerock-prod
az keyvault secret set --vault-name kv-forgerock-prod --name ds-dirmanager-password --value "$(openssl rand -base64 32)"
# ... more secrets

# 7. Configure Venafi issuer
kubectl apply -f venafi-issuer.yaml

# 8. Deploy ForgeRock Secret Agent
kubectl apply -f secret-agent-config.yaml

# 9. Deploy ForgeRock Identity Platform
helm install identity-platform ./charts/identity-platform \
  --namespace forgerock-prod \
  --create-namespace \
  -f production-values.yaml

# 10. Apply Calico network policies
kubectl apply -f calico-policies.yaml

# 11. Verify deployment
kubectl get pods -n forgerock-prod
kubectl get certificate -n forgerock-prod
kubectl get gateway,virtualservice -n forgerock-prod
```

---

## 🔍 Monitoring and Observability

### **Metrics (Prometheus)**

- Istio request metrics (rate, latency, errors)
- Pod CPU/memory usage
- Certificate expiry
- Network policy violations

### **Logging (Azure Monitor)**

- Application logs (AM, IDM, DS)
- Istio access logs (JSON format)
- Audit logs (Key Vault access, cert issuance)

### **Tracing (Jaeger)**

- Distributed traces across services
- Request flow visualization
- Latency analysis

### **Alerts**

- Certificate expiring in 15 days
- Pod restart count > 5
- High error rate (5xx > 1%)
- Key Vault access denied

---

## 🛡️ Security Best Practices

1. **Secrets**
   - Store in Azure Key Vault, never in Git
   - Use Managed Identity for authentication
   - Enable soft delete and purge protection
   - Rotate passwords every 90 days

2. **Certificates**
   - Use Venafi for all certificates
   - Automate renewal with cert-manager
   - Monitor expiry with Prometheus alerts
   - Test renewal in staging first

3. **Network**
   - Default deny-all Calico policies
   - Explicit allow-list for required traffic
   - Use Istio mTLS in STRICT mode
   - Egress control via Istio Egress Gateway

4. **Access Control**
   - RBAC for Kubernetes API
   - Azure AD integration
   - Least privilege for service accounts
   - Audit all access

5. **Compliance**
   - Enable audit logging
   - Regular security scans
   - Vulnerability patching
   - Compliance reporting

---

## 📈 Scalability

### **Horizontal Pod Autoscaling (HPA)**

```yaml
# AM HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: am
  namespace: forgerock-prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: am
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### **Cluster Autoscaling**

```bash
az aks update \
  --resource-group forgerock-prod \
  --name forgerock-aks \
  --enable-cluster-autoscaler \
  --min-count 3 \
  --max-count 10
```

---

## 🔄 Disaster Recovery

### **Backup Strategy**

1. **Azure Key Vault**: Geo-replicated, soft delete enabled
2. **Kubernetes Secrets**: Backed up with Velero
3. **DS Data**: Daily snapshots to Azure Blob Storage
4. **Configuration**: Stored in Git (GitOps)

### **Recovery Time Objective (RTO)**

- **Key Vault**: < 1 hour (restore from backup)
- **AKS Cluster**: < 2 hours (recreate from IaC)
- **DS Data**: < 4 hours (restore from snapshot)
- **Full Platform**: < 6 hours

---

## 📚 Additional Resources

- **ForgeRock Documentation**: https://backstage.forgerock.com/docs/
- **Istio Documentation**: https://istio.io/latest/docs/
- **Calico Documentation**: https://docs.tigera.io/calico/latest/about/
- **Azure Key Vault**: https://learn.microsoft.com/en-us/azure/key-vault/
- **Venafi**: https://docs.venafi.com/

---

## 🎓 Key Takeaways

1. **Azure Key Vault** is the source of truth for all secrets
2. **Venafi + cert-manager** provides automated certificate lifecycle
3. **Istio** provides mTLS, traffic management, and observability
4. **Calico** provides Layer 3/4 network security
5. **Zero downtime** certificate rotation with Istio
6. **Defense in depth** with multiple security layers
7. **Automated** secret and certificate rotation
8. **Observable** with metrics, logs, and tracing
9. **Scalable** with HPA and cluster autoscaling
10. **Resilient** with HA, backups, and DR

---

## 📞 Support

For questions or issues, contact:
- **Platform Team**: platform-team@company.com
- **Security Team**: security-team@company.com
- **ForgeRock Support**: https://backstage.forgerock.com/support
