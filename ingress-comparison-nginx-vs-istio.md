# Ingress Options: NGINX vs Istio Gateway (with Calico)

## 🎯 Overview

ForgeRock recommends **NGINX Ingress**, but you're using **Istio + Calico**. This document explains the differences, trade-offs, and AKS integration options.

## 📊 Quick Comparison

| Aspect | NGINX Ingress | Istio Gateway + Calico |
|--------|---------------|------------------------|
| **Complexity** | Low | High |
| **Scope** | Ingress only | Ingress + Service Mesh |
| **mTLS** | Manual setup | Automatic |
| **Traffic Management** | Basic | Advanced (canary, A/B) |
| **Observability** | Limited | Excellent (tracing) |
| **Resource Overhead** | Low | High (sidecar per pod) |
| **ForgeRock Support** | Official | Community |
| **Best For** | Simple deployments | Enterprise microservices |

## 🔍 Detailed Component Breakdown

### **1. NGINX Ingress Controller**

**What it does:**
- Layer 7 HTTP/HTTPS reverse proxy
- Handles traffic coming INTO the cluster (north-south)
- Does NOT manage pod-to-pod traffic

**Architecture:**
```
Internet → Azure LB → NGINX Pods → Services → App Pods
```

**Key Features:**
- TLS termination
- Path-based routing
- Load balancing
- Session affinity
- Rate limiting

**Limitations:**
- No automatic mTLS between pods
- No circuit breaking
- Limited observability
- No canary deployments (requires workarounds)

### **2. Istio Service Mesh**

**What it does:**
- Complete service mesh platform
- Handles BOTH ingress (north-south) AND pod-to-pod (east-west) traffic
- Injects Envoy sidecar proxy into every pod

**Architecture:**
```
Internet → Azure LB → Istio Gateway → App Pod (with sidecar) → Other Pods (with sidecars)
```

**Key Features:**
- Automatic mTLS between ALL pods
- Circuit breaking, retries, timeouts
- Distributed tracing (Jaeger/Zipkin)
- Canary deployments, A/B testing
- Traffic splitting (90% v1, 10% v2)
- Service-to-service authorization

**Limitations:**
- Complex to set up and maintain
- Higher resource usage (~100-200MB per sidecar)
- Steeper learning curve
- Debugging can be challenging

### **3. Calico Network Policies**

**What it does:**
- Network security at Layer 3/4 (IP/Port level)
- Controls which pods can communicate
- Works independently of ingress choice

**Architecture:**
```
Runs on every node, enforces iptables rules
```

**Key Features:**
- IP-based filtering
- Port-based filtering
- Namespace isolation
- Default deny policies
- Fast and efficient

**Limitations:**
- No HTTP-level awareness
- No TLS termination
- No load balancing
- Cannot inspect application traffic

## 🔄 How They Work Together

### **NGINX + Calico (ForgeRock Default)**

```
External Traffic:
  User → NGINX (TLS, routing) → Service → Pod

Pod-to-Pod Traffic:
  AM Pod → DS Pod
  ├─ Calico checks: Is this allowed? (IP + Port)
  ├─ If yes: Allow
  └─ If no: Drop
  
  No encryption, no retries, no circuit breaking
```

**Use Case:** Simple deployments, getting started quickly

### **Istio + Calico (Your Architecture)**

```
External Traffic:
  User → Istio Gateway (TLS, advanced routing) → Pod with sidecar

Pod-to-Pod Traffic:
  AM Pod (with sidecar) → DS Pod (with sidecar)
  ├─ Calico checks: Is this allowed? (Layer 3/4)
  ├─ Istio sidecar: Encrypts with mTLS (Layer 7)
  ├─ Istio sidecar: Applies retries, timeouts
  ├─ Istio sidecar: Collects telemetry
  └─ Traffic flows encrypted and resilient
  
  Defense in depth: Calico (L3/4) + Istio (L7)
```

**Use Case:** Enterprise production, high security, complex microservices

## 🏗️ AKS Ingress Options

### **Option 1: NGINX Ingress Controller**

**Installation:**
```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.service.type=LoadBalancer
```

**AKS Integration:**
- Automatically creates Azure Load Balancer
- Public IP assigned
- Health probes configured
- Works out-of-box with ForgeRock charts

**Pros:**
✓ Simple, proven, widely adopted  
✓ Low resource overhead  
✓ Easy troubleshooting  
✓ Official ForgeRock support  

**Cons:**
✗ Ingress only (no service mesh)  
✗ No automatic mTLS  
✗ Limited observability  

### **Option 2: Azure Application Gateway Ingress Controller (AGIC)**

**Installation:**
```bash
az aks enable-addons \
  --resource-group rg-forgerock-prod \
  --name aks-forgerock-prod \
  --addons ingress-appgw \
  --appgw-name appgw-forgerock
```

**AKS Integration:**
- Azure-native managed service
- Built-in WAF (Web Application Firewall)
- No pods in cluster
- Auto-scaling

**Pros:**
✓ Fully managed by Azure  
✓ Built-in WAF  
✓ No cluster resources used  

**Cons:**
✗ Azure-specific (vendor lock-in)  
✗ Higher cost  
✗ May need ForgeRock chart modifications  

### **Option 3: Istio Ingress Gateway**

**Installation:**
```bash
istioctl install --set profile=production
kubectl label namespace identity-platform istio-injection=enabled
```

**AKS Integration:**
- Creates LoadBalancer service (Azure LB)
- Envoy proxy-based
- Part of service mesh

**Pros:**
✓ Full service mesh capabilities  
✓ Automatic mTLS everywhere  
✓ Advanced traffic management  
✓ Best observability  

**Cons:**
✗ Complex setup  
✗ High resource overhead  
✗ Requires chart modifications  

## 🎯 Why Istio + Calico Together?

**Defense in Depth Strategy:**

**Layer 1: Calico (Network - L3/4)**
- Fast IP/Port filtering
- Blocks at network level
- Example: "Only AM pod IPs can reach DS pod IPs on port 1636"

**Layer 2: Istio (Application - L7)**
- Identity-based policies
- mTLS authentication
- Example: "Only AM service account can call DS endpoints"

**Together:**
- Calico: First line of defense (fast, simple)
- Istio: Second line (intelligent, context-aware)
- Complementary, not redundant
- If attacker bypasses one, the other still blocks

## 📋 Recommendation

### **Use NGINX + Calico if:**
- Simple deployment needs
- Getting started with ForgeRock
- Limited Kubernetes expertise
- Cost-sensitive
- Don't need advanced features

### **Use Istio + Calico if:**
- Enterprise production environment
- High security requirements (mTLS everywhere)
- Complex microservices architecture
- Need canary deployments, A/B testing
- Compliance requirements (encryption, audit)
- Have Istio expertise on team

### **Your Current Choice (Istio + Calico) is RIGHT if:**
✅ You have multiple microservices beyond ForgeRock  
✅ Security is paramount (zero-trust networking)  
✅ You need observability (distributed tracing)  
✅ You plan canary/blue-green deployments  
✅ Team has service mesh experience  

## 🚀 Migration Path

**If starting fresh, consider:**

**Phase 1: NGINX + Calico (Months 1-3)**
- Deploy ForgeRock with NGINX
- Implement Calico network policies
- Establish baseline metrics
- Get comfortable with operations

**Phase 2: Add Istio (Months 4-6)**
- Install Istio in cluster
- Enable sidecar injection for dev namespace
- Test with non-critical workloads
- Train team on Istio

**Phase 3: Full Migration (Months 7-9)**
- Migrate production to Istio
- Keep NGINX as backup
- Implement advanced features (canary, etc.)
- Full observability stack

## 📊 Resource Impact

**NGINX:**
- Ingress controller: 2-3 pods (~500MB total)
- No per-pod overhead

**Istio:**
- Control plane: ~1GB
- Ingress gateway: 2-3 pods (~1GB total)
- Sidecar per pod: ~100-200MB each
- For 50 pods: ~5-10GB additional memory

**Calico:**
- Minimal overhead (~50MB per node)
- Works with both NGINX and Istio

## 🔧 Configuration Examples

### **NGINX Ingress Resource:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: am-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - secretName: identity-platform-tls
      hosts: [identity-platform.yourdomain.com]
  rules:
    - host: identity-platform.yourdomain.com
      http:
        paths:
          - path: /am
            pathType: Prefix
            backend:
              service:
                name: am-service
                port: {number: 80}
```

### **Istio Gateway + VirtualService:**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: forgerock-gateway
spec:
  selector: {istio: ingressgateway}
  servers:
    - port: {number: 443, name: https, protocol: HTTPS}
      tls: {mode: SIMPLE, credentialName: identity-platform-tls}
      hosts: [identity-platform.yourdomain.com]
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: am-vs
spec:
  hosts: [identity-platform.yourdomain.com]
  gateways: [forgerock-gateway]
  http:
    - match: [{uri: {prefix: /am}}]
      route:
        - destination: {host: am-service, port: {number: 80}}
          weight: 90  # Canary: 90% to stable
        - destination: {host: am-service-canary, port: {number: 80}}
          weight: 10  # 10% to new version
```

### **Calico Network Policy:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-am-to-ds
spec:
  podSelector: {matchLabels: {app: am}}
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector: {matchLabels: {app: ds-idrepo}}
      ports:
        - protocol: TCP
          port: 1636  # LDAPS
```

## 🎓 Summary

**NGINX Ingress:**
- Simpler, proven, ForgeRock-recommended
- Good for most deployments
- Lower overhead

**Istio + Calico:**
- Enterprise-grade, comprehensive
- Best security and observability
- Higher complexity and cost

**Your choice depends on:**
- Team expertise
- Security requirements
- Budget (resources)
- Deployment complexity
- Long-term architecture vision

Both are valid production choices!
