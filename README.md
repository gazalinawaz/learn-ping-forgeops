# ForgeRock Identity Platform on AKS - Architecture Documentation

Comprehensive architecture documentation for deploying ForgeRock Identity Platform on Azure Kubernetes Service (AKS) with enterprise security and operational excellence.

## 📚 Documentation Index

### **Core Architecture**
- **[Architecture Overview](./architecture-overview.md)** - Master document with complete architecture, deployment workflow, and key takeaways

### **Infrastructure & Networking**
- **[AKS Infrastructure (Part 1)](./aks-architecture-part1-infrastructure.md)** - Azure infrastructure components, VNets, subnets, and resource groups
- **[AKS Networking (Part 2)](./aks-architecture-part2-networking.md)** - Network architecture, traffic flow, and security configurations
- **[Ingress → Service → Pod Networking](./ingress-service-pod-networking.md)** - Detailed explanation of Kubernetes networking flow
- **[Ingress Comparison: NGINX vs Istio](./ingress-comparison-nginx-vs-istio.md)** - Comparison of ingress options for AKS

### **Security & Secret Management**
- **[Secret Management Architecture](./secret-management-architecture.md)** - Complete guide to secret storage, rotation, and access with Azure Key Vault
- **[Venafi Certificate Lifecycle](./venafi-certificate-lifecycle.md)** - Automated certificate management with Venafi and cert-manager
- **[Istio + Calico Architecture](./istio-calico-architecture.md)** - Service mesh (mTLS, traffic management) and network policies

### **Deployment & Operations**
- **[Production Deployment Flow](./production-deployment-flow.md)** - CI/CD pipeline, deployment strategies, and production best practices
- **[Helm Templates Explained](./helm-templates-explained.md)** - Beginner's guide to understanding all ForgeRock Helm templates

### **Legacy/Alternative Architectures**
- **[Complete AKS Architecture](./complete-aks-architecture.md)** - Earlier comprehensive architecture document
- **[ForgeOps AKS Architecture](./forgeops-aks-architecture.md)** - Initial architecture exploration

---

## 🎯 Quick Start

### **For Beginners**
1. Start with [Helm Templates Explained](./helm-templates-explained.md) to understand Kubernetes resources
2. Read [Ingress → Service → Pod Networking](./ingress-service-pod-networking.md) to understand traffic flow
3. Review [Architecture Overview](./architecture-overview.md) for the complete picture

### **For Architects**
1. Review [Architecture Overview](./architecture-overview.md) for executive summary
2. Deep dive into [Secret Management Architecture](./secret-management-architecture.md)
3. Study [Istio + Calico Architecture](./istio-calico-architecture.md) for security layers
4. Understand [Venafi Certificate Lifecycle](./venafi-certificate-lifecycle.md) for certificate automation

### **For Operators**
1. Follow [Production Deployment Flow](./production-deployment-flow.md) for deployment procedures
2. Reference [Secret Management Architecture](./secret-management-architecture.md) for secret rotation
3. Use [Venafi Certificate Lifecycle](./venafi-certificate-lifecycle.md) for certificate troubleshooting

---

## 🏗️ Architecture Highlights

### **Infrastructure**
- Azure Kubernetes Service (AKS) with Azure CNI
- Azure Virtual Network with multiple subnets
- Azure Key Vault for secret storage
- Azure Container Registry for images
- Premium SSD for persistent storage

### **Service Mesh & Security**
- **Istio Service Mesh**: Automatic mTLS, traffic management, observability
- **Calico Network Policies**: Layer 3/4 security, pod isolation, default deny
- **Defense in Depth**: Multiple security layers (L3, L4, L7, Application)

### **Secret Management**
- **Azure Key Vault**: Source of truth for all secrets
- **Secrets Store CSI Driver**: Mount secrets into pods
- **ForgeRock Secret Agent**: Generate complex secrets (keystores, certificates)
- **Venafi + cert-manager**: Automated certificate lifecycle

### **ForgeRock Components**
- Access Manager (AM) - Authentication
- Identity Manager (IDM) - User management
- Directory Services (DS) - LDAP directory
- Identity Gateway (IG) - Reverse proxy
- UI Components (Admin, End User, Login)

---

## 🔐 Secret Storage Strategy

| Secret Type | Primary Storage | Access Method | Rotation |
|-------------|-----------------|---------------|----------|
| Passwords | Azure Key Vault | CSI Driver | Manual, 90 days |
| Encryption Keys | Azure Key Vault | CSI Driver | Blue-green, 6 months |
| TLS Certificates | K8s Secrets (cert-manager) | Volume mount | Automated, 30 days before expiry |
| Keystores | K8s Secrets (Secret Agent) | Volume mount | Generated once |
| Truststores | K8s Secrets (Secret Agent) | Volume mount | When CA changes |

---

## 🔒 Certificate Management

### **Automated with Venafi**
- cert-manager requests certificates from Venafi TPP
- Venafi validates against policy and forwards to CA (DigiCert/Internal)
- Certificates auto-renewed 30 days before expiry
- **Zero downtime**: Istio hot-reloads certificates

### **Certificates in Use**
- `identity-platform-tls`: Public ingress (90 days, DigiCert)
- `ds-ssl-keypair`: DS LDAPS (365 days, Internal CA)
- `platform-ca`: Platform root CA (10 years, Secret Agent)

---

## 🌐 Traffic Flow

```
User → Azure Load Balancer → Istio Ingress Gateway (TLS termination) →
Istio Gateway (routing) → ForgeRock Service (mTLS) → ForgeRock Pod (Envoy sidecar) →
Application Container

Security Layers:
• Layer 7 (Istio): mTLS, HTTP routing, retries, circuit breaking
• Layer 4 (Calico): IP/port filtering, pod isolation
• Layer 3 (Azure NSG): Subnet-level filtering
• Application: ForgeRock authentication and authorization
```

---

## 📊 Key Metrics

### **High Availability**
- AM: 3 replicas (auto-scale 3-10)
- IDM: 2 replicas (auto-scale 2-5)
- DS: 3 replicas (StatefulSet, multi-master replication)
- Istio Ingress Gateway: 3 replicas (auto-scale 3-10)

### **Storage**
- DS-IDRepo: 500GB Premium SSD per pod
- DS-CTS: 200GB Premium SSD per pod
- Daily snapshots to Azure Blob Storage

### **Performance**
- Target CPU: 70% (HPA threshold)
- Request timeout: 30s
- Retry attempts: 3
- Circuit breaker: 5 consecutive errors

---

## 🚀 Deployment Commands

```bash
# 1. Create AKS cluster
az aks create --resource-group forgerock-prod --name forgerock-aks \
  --network-plugin azure --network-policy calico

# 2. Install Istio
istioctl install -f istio-production-profile.yaml

# 3. Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# 4. Install Secrets Store CSI Driver
helm install csi-secrets-store secrets-store-csi-driver/secrets-store-csi-driver --namespace kube-system

# 5. Deploy ForgeRock
helm install identity-platform ./charts/identity-platform \
  --namespace forgerock-prod -f production-values.yaml

# 6. Apply Calico policies
kubectl apply -f calico-policies.yaml
```

---

## 🛡️ Security Best Practices

1. **Secrets**: Store in Azure Key Vault, rotate every 90 days
2. **Certificates**: Automate with Venafi, monitor expiry
3. **Network**: Default deny-all Calico policies, explicit allow-list
4. **mTLS**: Enforce STRICT mode in Istio
5. **Access**: Use Managed Identity for Azure services
6. **Audit**: Enable logging for all Key Vault and K8s API access

---

## 📞 Support & Resources

- **ForgeRock Documentation**: https://backstage.forgerock.com/docs/
- **Istio Documentation**: https://istio.io/latest/docs/
- **Calico Documentation**: https://docs.tigera.io/calico/latest/about/
- **Azure Key Vault**: https://learn.microsoft.com/en-us/azure/key-vault/
- **Venafi**: https://docs.venafi.com/

---

## 📝 License

This documentation is provided as-is for educational and reference purposes.

---

## 🤝 Contributing

This documentation was created to help teams understand and deploy ForgeRock Identity Platform on AKS with enterprise-grade security and operational excellence.

For questions or improvements, please open an issue or pull request.

---

**Last Updated**: March 2026  
**Version**: 1.0  
**ForgeRock Version**: 7.5  
**Kubernetes Version**: 1.28+
