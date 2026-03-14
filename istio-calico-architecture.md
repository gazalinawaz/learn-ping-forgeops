# Istio Service Mesh + Calico Network Policies
## ForgeRock Identity Platform on AKS

## 🎯 Overview

This document details the complete Istio service mesh and Calico network policy architecture for ForgeRock Identity Platform on AKS, including traffic management, mTLS, observability, and network security.

---

## 1. Complete Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    EXTERNAL TRAFFIC FLOW                                         │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  Internet Users                                                                 │
│       ↓                                                                         │
│  Azure Front Door (Optional)                                                    │
│  ├─ WAF (Web Application Firewall)                                              │
│  ├─ DDoS Protection                                                             │
│  └─ SSL Offload (optional, can be done at Istio)                                │
│       ↓                                                                         │
│  Azure Load Balancer (Layer 4)                                                  │
│  ├─ Public IP: 20.x.x.x                                                         │
│  ├─ Backend Pool: Istio Ingress Gateway pods                                    │
│  └─ Health Probe: Port 15021                                                    │
│       ↓                                                                         │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │  AKS Cluster - VNet: 10.0.0.0/16                                         │  │
│  │  Subnet: aks-subnet (10.0.1.0/24)                                        │  │
│  │                                                                           │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐ │  │
│  │  │  Namespace: istio-system                                           │ │  │
│  │  │                                                                     │ │  │
│  │  │  ┌──────────────────────────────────────────────────────────────┐ │ │  │
│  │  │  │  Istio Ingress Gateway (LoadBalancer Service)               │ │ │  │
│  │  │  │  External IP: 20.x.x.x (from Azure LB)                       │ │ │  │
│  │  │  │                                                               │ │ │  │
│  │  │  │  Pod: istio-ingressgateway-xxx-yyy (Replica 1 of 3)          │ │ │  │
│  │  │  │  ├─ Envoy Proxy Container                                    │ │ │  │
│  │  │  │  │  ├─ Port 80 → 8080 (HTTP)                                 │ │ │  │
│  │  │  │  │  ├─ Port 443 → 8443 (HTTPS with Venafi cert)              │ │ │  │
│  │  │  │  │  ├─ Port 15021 (Health check)                             │ │ │  │
│  │  │  │  │  └─ TLS Certificate: identity-platform-tls                │ │ │  │
│  │  │  │  └─ Calico Network Policy: Allow from Azure LB               │ │ │  │
│  │  │  └──────────────────────────────────────────────────────────────┘ │ │  │
│  │  └────────────────────────────────────────────────────────────────────┘ │  │
│  │       ↓ (Istio Gateway routes traffic based on host/path)               │  │
│  │  ┌────────────────────────────────────────────────────────────────────┐ │  │
│  │  │  Namespace: forgerock-prod                                         │ │  │
│  │  │  Label: istio-injection=enabled                                    │ │  │
│  │  │                                                                     │ │  │
│  │  │  ┌──────────────────────────────────────────────────────────────┐ │ │  │
│  │  │  │  Service: am (ClusterIP)                                     │ │ │  │
│  │  │  │  Port: 80 → 8080                                             │ │ │  │
│  │  │  │       ↓                                                       │ │ │  │
│  │  │  │  Pod: am-xxx-yyy (Replica 1 of 3)                            │ │ │  │
│  │  │  │  ┌─────────────────────────────────────────────────────────┐ │ │ │  │
│  │  │  │  │  Envoy Sidecar (injected by Istio)                      │ │ │  │  │
│  │  │  │  │  ├─ Inbound: Port 15006 (intercepts 8080)                │ │ │  │  │
│  │  │  │  │  │  • mTLS termination                                   │ │ │  │  │
│  │  │  │  │  │  • Certificate from Istio CA (Citadel)                │ │ │  │  │
│  │  │  │  │  │  • Validates client certificate                       │ │ │  │  │
│  │  │  │  │  │  • Forwards to localhost:8080                         │ │ │  │  │
│  │  │  │  │  ├─ Outbound: Port 15001 (intercepts all outbound)       │ │ │  │  │
│  │  │  │  │  │  • mTLS origination                                   │ │ │  │  │
│  │  │  │  │  │  • Service discovery via Pilot                        │ │ │  │  │
│  │  │  │  │  │  • Load balancing                                     │ │ │  │  │
│  │  │  │  │  ├─ Metrics: Port 15020 (Prometheus)                     │ │ │  │  │
│  │  │  │  │  └─ Admin: Port 15000 (Envoy admin)                      │ │ │  │  │
│  │  │  │  └─────────────────────────────────────────────────────────┘ │ │ │  │
│  │  │  │  ┌─────────────────────────────────────────────────────────┐ │ │ │  │
│  │  │  │  │  AM Container                                           │ │ │  │  │
│  │  │  │  │  ├─ Port 8080 (Application)                             │ │ │  │  │
│  │  │  │  │  ├─ Receives plain HTTP from Envoy sidecar              │ │ │  │  │
│  │  │  │  │  ├─ Sends requests to DS via Envoy sidecar              │ │ │  │  │
│  │  │  │  │  └─ Unaware of mTLS (handled by Envoy)                  │ │ │  │  │
│  │  │  │  └─────────────────────────────────────────────────────────┘ │ │ │  │
│  │  │  │  └─ Calico Network Policy: Allow from Istio Gateway         │ │ │  │  │
│  │  │  └──────────────────────────────────────────────────────────────┘ │ │  │
│  │  │       ↓ (AM calls DS via mTLS)                                     │ │  │
│  │  │  ┌──────────────────────────────────────────────────────────────┐ │ │  │
│  │  │  │  Service: ds-idrepo (Headless)                               │ │ │  │
│  │  │  │  Port: 1389 (LDAP), 1636 (LDAPS)                             │ │ │  │
│  │  │  │       ↓                                                       │ │ │  │
│  │  │  │  Pod: ds-idrepo-0 (StatefulSet)                              │ │ │  │
│  │  │  │  ├─ Envoy Sidecar (mTLS for LDAP traffic)                    │ │ │  │
│  │  │  │  ├─ DS Container (LDAP/LDAPS)                                │ │ │  │
│  │  │  │  └─ Calico Network Policy: Allow from AM, IDM               │ │ │  │
│  │  │  └──────────────────────────────────────────────────────────────┘ │ │  │
│  │  └────────────────────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Istio Service Mesh Components

### **2.1 Istio Control Plane (istiod)**

```yaml
# Istio installation using IstioOperator
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: forgerock-istio
  namespace: istio-system
spec:
  profile: production
  
  meshConfig:
    # Automatic mTLS
    enableAutoMtls: true
    
    # Access logging
    accessLogFile: /dev/stdout
    accessLogEncoding: JSON
    accessLogFormat: |
      {
        "start_time": "%START_TIME%",
        "method": "%REQ(:METHOD)%",
        "path": "%REQ(X-ENVOY-ORIGINAL-PATH?:PATH)%",
        "protocol": "%PROTOCOL%",
        "response_code": "%RESPONSE_CODE%",
        "response_flags": "%RESPONSE_FLAGS%",
        "bytes_received": "%BYTES_RECEIVED%",
        "bytes_sent": "%BYTES_SENT%",
        "duration": "%DURATION%",
        "upstream_service_time": "%RESP(X-ENVOY-UPSTREAM-SERVICE-TIME)%",
        "x_forwarded_for": "%REQ(X-FORWARDED-FOR)%",
        "user_agent": "%REQ(USER-AGENT)%",
        "request_id": "%REQ(X-REQUEST-ID)%",
        "authority": "%REQ(:AUTHORITY)%",
        "upstream_host": "%UPSTREAM_HOST%",
        "upstream_cluster": "%UPSTREAM_CLUSTER%"
      }
    
    # Distributed tracing
    enableTracing: true
    defaultConfig:
      tracing:
        sampling: 10.0  # 10% sampling (adjust for production)
        zipkin:
          address: jaeger-collector.observability.svc.cluster.local:9411
    
    # Outbound traffic policy
    outboundTrafficPolicy:
      mode: REGISTRY_ONLY  # Only allow traffic to registered services
    
    # Default mTLS mode
    defaultConfig:
      proxyMetadata:
        ISTIO_META_DNS_CAPTURE: "true"
        ISTIO_META_DNS_AUTO_ALLOCATE: "true"
  
  components:
    # Pilot (Service Discovery, Configuration)
    pilot:
      k8s:
        replicas: 2  # HA
        resources:
          requests:
            cpu: 500m
            memory: 2Gi
          limits:
            cpu: 1000m
            memory: 4Gi
        hpaSpec:
          minReplicas: 2
          maxReplicas: 5
          metrics:
            - type: Resource
              resource:
                name: cpu
                target:
                  type: Utilization
                  averageUtilization: 80
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: istiod
              topologyKey: kubernetes.io/hostname
    
    # Ingress Gateway
    ingressGateways:
      - name: istio-ingressgateway
        enabled: true
        k8s:
          replicas: 3  # HA
          resources:
            requests:
              cpu: 1000m
              memory: 1Gi
            limits:
              cpu: 2000m
              memory: 2Gi
          service:
            type: LoadBalancer
            loadBalancerIP: ""  # Azure assigns public IP
            annotations:
              service.beta.kubernetes.io/azure-load-balancer-health-probe-request-path: /healthz/ready
            ports:
              - name: status-port
                port: 15021
                targetPort: 15021
                protocol: TCP
              - name: http2
                port: 80
                targetPort: 8080
                protocol: TCP
              - name: https
                port: 443
                targetPort: 8443
                protocol: TCP
          hpaSpec:
            minReplicas: 3
            maxReplicas: 10
            metrics:
              - type: Resource
                resource:
                  name: cpu
                  target:
                    type: Utilization
                    averageUtilization: 80
          podAntiAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
              - labelSelector:
                  matchLabels:
                    app: istio-ingressgateway
                topologyKey: kubernetes.io/hostname
    
    # Egress Gateway (for controlled outbound traffic)
    egressGateways:
      - name: istio-egressgateway
        enabled: true
        k8s:
          replicas: 2
          resources:
            requests:
              cpu: 500m
              memory: 512Mi
            limits:
              cpu: 1000m
              memory: 1Gi
  
  values:
    global:
      # Proxy (sidecar) configuration
      proxy:
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 2000m
            memory: 1Gi
        logLevel: warning
        concurrency: 2
      
      # mTLS settings
      mtls:
        enabled: true
        auto: true
    
    # Telemetry
    telemetry:
      enabled: true
      v2:
        enabled: true
        prometheus:
          enabled: true
```

### **2.2 Istio Sidecar Injection**

```yaml
# Enable automatic sidecar injection for namespace
apiVersion: v1
kind: Namespace
metadata:
  name: forgerock-prod
  labels:
    istio-injection: enabled
```

**How Sidecar Injection Works:**

```
1. Pod creation request sent to Kubernetes API
2. Istio admission webhook intercepts request
3. Webhook checks namespace label: istio-injection=enabled
4. Webhook injects Envoy sidecar container into pod spec
5. Webhook injects init container (istio-init) for iptables rules
6. Modified pod spec sent to Kubernetes API
7. Pod created with Envoy sidecar

Pod structure after injection:
├─ Init Container: istio-init
│  └─ Sets up iptables rules to redirect traffic to Envoy
├─ Container: istio-proxy (Envoy sidecar)
│  ├─ Intercepts inbound traffic on port 15006
│  ├─ Intercepts outbound traffic on port 15001
│  └─ Exposes metrics on port 15020
└─ Container: am (application)
   └─ Listens on port 8080
```

---

## 3. Istio Traffic Management

### **3.1 Gateway Resource**

```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: forgerock-gateway
  namespace: forgerock-prod
spec:
  selector:
    istio: ingressgateway  # Selects Istio Ingress Gateway pods
  servers:
    # HTTPS server
    - port:
        number: 443
        name: https
        protocol: HTTPS
      tls:
        mode: SIMPLE
        credentialName: identity-platform-tls  # Venafi certificate
      hosts:
        - "am.identity.yourdomain.com"
        - "idm.identity.yourdomain.com"
        - "ig.identity.yourdomain.com"
        - "admin.identity.yourdomain.com"
        - "login.identity.yourdomain.com"
        - "enduser.identity.yourdomain.com"
    
    # HTTP server (redirect to HTTPS)
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - "*.identity.yourdomain.com"
      tls:
        httpsRedirect: true
```

### **3.2 VirtualService Resources**

```yaml
---
# AM VirtualService
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: am
  namespace: forgerock-prod
spec:
  hosts:
    - "am.identity.yourdomain.com"
  gateways:
    - forgerock-gateway
  http:
    - match:
        - uri:
            prefix: /
      route:
        - destination:
            host: am.forgerock-prod.svc.cluster.local
            port:
              number: 80
          weight: 100
      timeout: 30s
      retries:
        attempts: 3
        perTryTimeout: 10s
        retryOn: 5xx,reset,connect-failure,refused-stream

---
# IDM VirtualService
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: idm
  namespace: forgerock-prod
spec:
  hosts:
    - "idm.identity.yourdomain.com"
  gateways:
    - forgerock-gateway
  http:
    - match:
        - uri:
            prefix: /
      route:
        - destination:
            host: idm.forgerock-prod.svc.cluster.local
            port:
              number: 80
      timeout: 30s

---
# Admin UI VirtualService
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: admin-ui
  namespace: forgerock-prod
spec:
  hosts:
    - "admin.identity.yourdomain.com"
  gateways:
    - forgerock-gateway
  http:
    - match:
        - uri:
            prefix: /
      route:
        - destination:
            host: admin-ui.forgerock-prod.svc.cluster.local
            port:
              number: 80
```

### **3.3 DestinationRule (Traffic Policies)**

```yaml
---
# AM DestinationRule
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: am
  namespace: forgerock-prod
spec:
  host: am.forgerock-prod.svc.cluster.local
  trafficPolicy:
    # Load balancing
    loadBalancer:
      consistentHash:
        httpCookie:
          name: amlbcookie
          ttl: 3600s
    
    # Connection pool settings
    connectionPool:
      tcp:
        maxConnections: 1000
      http:
        http1MaxPendingRequests: 1000
        http2MaxRequests: 1000
        maxRequestsPerConnection: 2
    
    # Outlier detection (circuit breaker)
    outlierDetection:
      consecutiveErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
      minHealthPercent: 50
    
    # mTLS mode
    tls:
      mode: ISTIO_MUTUAL  # Use Istio mTLS

---
# DS DestinationRule
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: ds-idrepo
  namespace: forgerock-prod
spec:
  host: ds-idrepo.forgerock-prod.svc.cluster.local
  trafficPolicy:
    loadBalancer:
      simple: ROUND_ROBIN
    connectionPool:
      tcp:
        maxConnections: 500
    tls:
      mode: ISTIO_MUTUAL
```

---

## 4. Istio mTLS Configuration

### **4.1 PeerAuthentication (Enforce mTLS)**

```yaml
---
# Namespace-wide mTLS enforcement
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: forgerock-prod
spec:
  mtls:
    mode: STRICT  # Enforce mTLS for all services in namespace

---
# Service-specific mTLS (if needed)
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: ds-idrepo
  namespace: forgerock-prod
spec:
  selector:
    matchLabels:
      app: ds-idrepo
  mtls:
    mode: STRICT
  portLevelMtls:
    1389:  # LDAP port
      mode: PERMISSIVE  # Allow both mTLS and plain LDAP
    1636:  # LDAPS port
      mode: DISABLE  # LDAPS has its own TLS, disable Istio mTLS
```

### **4.2 How Istio mTLS Works**

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    ISTIO mTLS FLOW                                               │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  AM Pod → DS Pod Communication                                                  │
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────┐    │
│  │  AM Container                                                          │    │
│  │  ├─ Application code: ldapConnection.connect("ds-idrepo", 1389)        │    │
│  │  └─ Sends plain LDAP request to localhost:1389                         │    │
│  └────────────────────────────────────────────────────────────────────────┘    │
│       ↓ (iptables redirects to Envoy sidecar)                                  │
│  ┌────────────────────────────────────────────────────────────────────────┐    │
│  │  AM Envoy Sidecar (Outbound)                                           │    │
│  │  ├─ Receives plain LDAP on port 15001                                  │    │
│  │  ├─ Service discovery: Resolve ds-idrepo to pod IPs                    │    │
│  │  ├─ Load balancing: Select ds-idrepo-0 (10.0.1.50)                     │    │
│  │  ├─ mTLS origination:                                                  │    │
│  │  │  • Client certificate: From Istio CA (Citadel)                      │    │
│  │  │  • Server name: ds-idrepo.forgerock-prod.svc.cluster.local          │    │
│  │  │  • ALPN: istio                                                      │    │
│  │  └─ Send mTLS-encrypted LDAP to ds-idrepo-0:15006                      │    │
│  └────────────────────────────────────────────────────────────────────────┘    │
│       ↓ (mTLS over network)                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐    │
│  │  DS Envoy Sidecar (Inbound)                                            │    │
│  │  ├─ Receives mTLS on port 15006                                        │    │
│  │  ├─ mTLS termination:                                                  │    │
│  │  │  • Validate client certificate (from AM Envoy)                      │    │
│  │  │  • Check SPIFFE ID: spiffe://cluster.local/ns/forgerock-prod/sa/am  │    │
│  │  │  • Verify certificate chain (Istio CA)                              │    │
│  │  ├─ Authorization: Check AuthorizationPolicy (if any)                  │    │
│  │  └─ Forward plain LDAP to localhost:1389                               │    │
│  └────────────────────────────────────────────────────────────────────────┘    │
│       ↓                                                                         │
│  ┌────────────────────────────────────────────────────────────────────────┐    │
│  │  DS Container                                                          │    │
│  │  ├─ Receives plain LDAP on port 1389                                   │    │
│  │  ├─ Processes LDAP request                                             │    │
│  │  └─ Sends LDAP response                                                │    │
│  └────────────────────────────────────────────────────────────────────────┘    │
│       ↓ (Response flows back through Envoy sidecars with mTLS)                  │
│  AM Container receives plain LDAP response                                      │
│                                                                                  │
│  Benefits:                                                                      │
│  • Application unaware of mTLS (transparent)                                    │
│  • Automatic certificate rotation (Istio CA)                                    │
│  • Mutual authentication (both client and server verified)                      │
│  • Encrypted communication (TLS 1.3)                                            │
│  • Identity-based authorization (SPIFFE)                                        │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Calico Network Policies

### **5.1 Calico Architecture**

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    CALICO NETWORK POLICY ENFORCEMENT                             │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  LAYER: Linux Kernel (iptables/eBPF)                                            │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │  Each AKS Node                                                            │ │
│  │                                                                            │ │
│  │  ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │  │  Calico Felix (Agent)                                               │  │ │
│  │  │  ├─ Watches NetworkPolicy and GlobalNetworkPolicy CRDs              │  │ │
│  │  │  ├─ Translates policies to iptables/eBPF rules                      │  │ │
│  │  │  ├─ Enforces Layer 3/4 network security                             │  │ │
│  │  │  └─ Reports policy violations                                       │  │ │
│  │  └─────────────────────────────────────────────────────────────────────┘  │ │
│  │                                                                            │ │
│  │  ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │  │  iptables Rules (Generated by Calico)                               │  │ │
│  │  │                                                                      │  │ │
│  │  │  Chain: cali-fw-cali1234 (Pod: am-xxx-yyy)                          │  │ │
│  │  │  ├─ ACCEPT from 10.0.1.0/24 (istio-ingressgateway) port 8080        │  │ │
│  │  │  ├─ ACCEPT from 10.0.1.0/24 (idm pods) port 8080                    │  │ │
│  │  │  ├─ DROP all other inbound                                          │  │ │
│  │  │  ├─ ACCEPT to 10.0.1.0/24 (ds-idrepo) port 1389                     │  │ │
│  │  │  ├─ ACCEPT to 10.0.1.0/24 (idm) port 8080                           │  │ │
│  │  │  └─ DROP all other outbound (REGISTRY_ONLY mode)                    │  │ │
│  │  └─────────────────────────────────────────────────────────────────────┘  │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
│                                                                                  │
│  Calico vs Istio:                                                               │
│  ├─ Calico: Layer 3/4 (IP, Port) - Enforced at kernel level                    │
│  ├─ Istio: Layer 7 (HTTP, gRPC) - Enforced at Envoy proxy                      │
│  └─ Defense in depth: Both layers provide security                              │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### **5.2 Calico Network Policies**

```yaml
---
# Default deny all ingress and egress
apiVersion: projectcalico.org/v3
kind: GlobalNetworkPolicy
metadata:
  name: default-deny
spec:
  order: 1000
  selector: all()
  types:
    - Ingress
    - Egress

---
# Allow DNS (required for service discovery)
apiVersion: projectcalico.org/v3
kind: GlobalNetworkPolicy
metadata:
  name: allow-dns
spec:
  order: 100
  selector: all()
  types:
    - Egress
  egress:
    - action: Allow
      protocol: UDP
      destination:
        ports:
          - 53
        selector: k8s-app == "kube-dns"

---
# Allow Istio control plane communication
apiVersion: projectcalico.org/v3
kind: GlobalNetworkPolicy
metadata:
  name: allow-istio-control-plane
spec:
  order: 200
  selector: all()
  types:
    - Egress
  egress:
    - action: Allow
      protocol: TCP
      destination:
        ports:
          - 15012  # Istio XDS (Pilot)
        namespaceSelector: name == "istio-system"
        selector: app == "istiod"

---
# Allow traffic from Istio Ingress Gateway to ForgeRock apps
apiVersion: projectcalico.org/v3
kind: NetworkPolicy
metadata:
  name: allow-from-istio-gateway
  namespace: forgerock-prod
spec:
  order: 300
  selector: app in {"am", "idm", "ig", "admin-ui", "end-user-ui", "login-ui"}
  types:
    - Ingress
  ingress:
    - action: Allow
      protocol: TCP
      source:
        namespaceSelector: name == "istio-system"
        selector: app == "istio-ingressgateway"
      destination:
        ports:
          - 8080  # Application port

---
# Allow AM to DS communication
apiVersion: projectcalico.org/v3
kind: NetworkPolicy
metadata:
  name: allow-am-to-ds
  namespace: forgerock-prod
spec:
  order: 400
  selector: app == "am"
  types:
    - Egress
  egress:
    - action: Allow
      protocol: TCP
      destination:
        selector: app in {"ds-idrepo", "ds-cts"}
        ports:
          - 1389  # LDAP
          - 1636  # LDAPS
          - 4444  # Admin
          - 8989  # Replication

---
# Allow IDM to DS communication
apiVersion: projectcalico.org/v3
kind: NetworkPolicy
metadata:
  name: allow-idm-to-ds
  namespace: forgerock-prod
spec:
  order: 500
  selector: app == "idm"
  types:
    - Egress
  egress:
    - action: Allow
      protocol: TCP
      destination:
        selector: app == "ds-idrepo"
        ports:
          - 1389
          - 1636

---
# Allow AM to IDM communication
apiVersion: projectcalico.org/v3
kind: NetworkPolicy
metadata:
  name: allow-am-to-idm
  namespace: forgerock-prod
spec:
  order: 600
  selector: app == "am"
  types:
    - Egress
  egress:
    - action: Allow
      protocol: TCP
      destination:
        selector: app == "idm"
        ports:
          - 8080

---
# Allow DS replication (between DS pods)
apiVersion: projectcalico.org/v3
kind: NetworkPolicy
metadata:
  name: allow-ds-replication
  namespace: forgerock-prod
spec:
  order: 700
  selector: app in {"ds-idrepo", "ds-cts"}
  types:
    - Ingress
    - Egress
  ingress:
    - action: Allow
      protocol: TCP
      source:
        selector: app in {"ds-idrepo", "ds-cts"}
      destination:
        ports:
          - 8989  # Replication
          - 4444  # Admin
  egress:
    - action: Allow
      protocol: TCP
      destination:
        selector: app in {"ds-idrepo", "ds-cts"}
        ports:
          - 8989
          - 4444

---
# Allow egress to Azure Key Vault (via private endpoint)
apiVersion: projectcalico.org/v3
kind: NetworkPolicy
metadata:
  name: allow-to-keyvault
  namespace: forgerock-prod
spec:
  order: 800
  selector: all()
  types:
    - Egress
  egress:
    - action: Allow
      protocol: TCP
      destination:
        nets:
          - 10.0.3.0/24  # Private endpoint subnet
        ports:
          - 443

---
# Allow Prometheus scraping
apiVersion: projectcalico.org/v3
kind: NetworkPolicy
metadata:
  name: allow-prometheus-scraping
  namespace: forgerock-prod
spec:
  order: 900
  selector: all()
  types:
    - Ingress
  ingress:
    - action: Allow
      protocol: TCP
      source:
        namespaceSelector: name == "observability"
        selector: app == "prometheus"
      destination:
        ports:
          - 15020  # Envoy metrics
```

---

## 6. Complete Traffic Flow Example

### **User Login Flow with Istio + Calico**

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    COMPLETE USER LOGIN FLOW                                      │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  Step 1: User accesses login page                                              │
│  ├─ Browser: GET https://login.identity.yourdomain.com/                         │
│  └─ DNS resolves to Azure Load Balancer IP: 20.x.x.x                            │
│                                                                                  │
│  Step 2: Azure Load Balancer                                                    │
│  ├─ Receives HTTPS request on port 443                                          │
│  ├─ Health check: Istio Ingress Gateway port 15021 (healthy)                    │
│  ├─ Backend pool: 3 Istio Ingress Gateway pods                                  │
│  └─ Forward to: istio-ingressgateway-xxx-yyy (10.0.1.10:8443)                   │
│                                                                                  │
│  Step 3: Calico Network Policy (Ingress Gateway pod)                            │
│  ├─ Check: Source IP = Azure LB (allowed)                                       │
│  ├─ Check: Destination port = 8443 (allowed)                                    │
│  └─ Action: ACCEPT                                                              │
│                                                                                  │
│  Step 4: Istio Ingress Gateway (Envoy)                                          │
│  ├─ TLS termination using Venafi certificate                                    │
│  ├─ Match Gateway: forgerock-gateway                                            │
│  ├─ Match VirtualService: login-ui                                              │
│  │  • Host: login.identity.yourdomain.com                                       │
│  │  • Path: /                                                                   │
│  │  • Destination: login-ui.forgerock-prod.svc.cluster.local:80                 │
│  ├─ Service discovery: Resolve to pod IPs (10.0.1.30, 10.0.1.31)                │
│  ├─ Load balancing: Select login-ui-xxx (10.0.1.30)                             │
│  ├─ mTLS origination: Use Istio CA certificate                                  │
│  └─ Send to: login-ui-xxx:15006 (Envoy sidecar inbound port)                    │
│                                                                                  │
│  Step 5: Calico Network Policy (Login UI pod)                                   │
│  ├─ Check: Source = Istio Ingress Gateway (allowed by policy)                   │
│  ├─ Check: Destination port = 15006 (Envoy inbound)                             │
│  └─ Action: ACCEPT                                                              │
│                                                                                  │
│  Step 6: Login UI Envoy Sidecar (Inbound)                                       │
│  ├─ Receive mTLS connection on port 15006                                       │
│  ├─ mTLS termination: Validate Istio Ingress Gateway certificate                │
│  ├─ Authorization: Check AuthorizationPolicy (if any)                           │
│  ├─ Forward plain HTTP to: localhost:8080                                       │
│  └─ Record metrics: Request count, latency, etc.                                │
│                                                                                  │
│  Step 7: Login UI Container                                                     │
│  ├─ Receive HTTP GET / on port 8080                                             │
│  ├─ Render login page HTML                                                      │
│  └─ Return HTTP 200 with HTML                                                   │
│                                                                                  │
│  Step 8: Response flows back                                                    │
│  ├─ Login UI container → Login UI Envoy sidecar                                 │
│  ├─ Login UI Envoy → Istio Ingress Gateway (mTLS encrypted)                     │
│  ├─ Istio Ingress Gateway → Azure LB (TLS encrypted with Venafi cert)           │
│  └─ Azure LB → User browser                                                     │
│                                                                                  │
│  Step 9: User submits credentials                                               │
│  ├─ Browser: POST https://login.identity.yourdomain.com/login                   │
│  ├─ Body: username=user1&password=secret                                        │
│  └─ Flows through same path to Login UI                                         │
│                                                                                  │
│  Step 10: Login UI calls AM for authentication                                  │
│  ├─ Login UI container: HTTP POST to http://am:80/json/authenticate             │
│  └─ Goes to Login UI Envoy sidecar (outbound port 15001)                        │
│                                                                                  │
│  Step 11: Login UI Envoy Sidecar (Outbound)                                     │
│  ├─ Service discovery: Resolve am to pod IPs (10.0.1.40, 10.0.1.41, 10.0.1.42)  │
│  ├─ Load balancing: Select am-xxx (10.0.1.40)                                   │
│  ├─ mTLS origination: Use Istio CA certificate                                  │
│  └─ Send to: am-xxx:15006 (mTLS encrypted)                                      │
│                                                                                  │
│  Step 12: Calico Network Policy (AM pod)                                        │
│  ├─ Check: Source = Login UI pod (allowed by policy)                            │
│  ├─ Check: Destination port = 15006                                             │
│  └─ Action: ACCEPT                                                              │
│                                                                                  │
│  Step 13: AM Envoy Sidecar (Inbound)                                            │
│  ├─ mTLS termination: Validate Login UI Envoy certificate                       │
│  ├─ Check SPIFFE ID: spiffe://cluster.local/ns/forgerock-prod/sa/login-ui       │
│  └─ Forward plain HTTP to: localhost:8080                                       │
│                                                                                  │
│  Step 14: AM Container                                                          │
│  ├─ Receive authentication request                                              │
│  ├─ Need to validate credentials against DS                                     │
│  └─ LDAP bind to: ldap://ds-idrepo:1389                                         │
│                                                                                  │
│  Step 15: AM Envoy Sidecar (Outbound)                                           │
│  ├─ Intercept LDAP connection to ds-idrepo:1389                                 │
│  ├─ Service discovery: Resolve to DS pod IPs                                    │
│  ├─ Load balancing: Select ds-idrepo-0 (10.0.1.50)                              │
│  ├─ mTLS origination (wraps LDAP in mTLS)                                       │
│  └─ Send to: ds-idrepo-0:15006                                                  │
│                                                                                  │
│  Step 16: Calico Network Policy (DS pod)                                        │
│  ├─ Check: Source = AM pod (allowed by policy)                                  │
│  ├─ Check: Destination port = 15006                                             │
│  └─ Action: ACCEPT                                                              │
│                                                                                  │
│  Step 17: DS Envoy Sidecar (Inbound)                                            │
│  ├─ mTLS termination: Validate AM Envoy certificate                             │
│  ├─ Extract plain LDAP                                                          │
│  └─ Forward to: localhost:1389                                                  │
│                                                                                  │
│  Step 18: DS Container                                                          │
│  ├─ Receive LDAP bind request                                                   │
│  ├─ Validate credentials against directory                                      │
│  └─ Return LDAP bind success                                                    │
│                                                                                  │
│  Step 19: Response flows back                                                   │
│  ├─ DS → AM (mTLS encrypted)                                                    │
│  ├─ AM processes authentication                                                 │
│  ├─ AM → Login UI (mTLS encrypted)                                              │
│  ├─ Login UI → Istio Ingress Gateway (mTLS encrypted)                           │
│  ├─ Istio Ingress Gateway → User browser (TLS with Venafi cert)                 │
│  └─ User logged in, session created                                             │
│                                                                                  │
│  Security Layers Applied:                                                       │
│  ├─ Layer 7 (Istio): mTLS, identity-based auth, traffic management              │
│  ├─ Layer 4 (Calico): IP/port filtering, pod-to-pod restrictions                │
│  ├─ Layer 3 (Azure NSG): Subnet-level filtering                                 │
│  └─ Application: ForgeRock authentication logic                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Observability

### **7.1 Istio Metrics (Prometheus)**

```yaml
# ServiceMonitor for Istio metrics
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: istio-component-monitor
  namespace: istio-system
spec:
  selector:
    matchLabels:
      app: istiod
  endpoints:
    - port: http-monitoring
      interval: 15s

---
# ServiceMonitor for Envoy sidecars
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: envoy-stats
  namespace: forgerock-prod
spec:
  selector:
    matchLabels:
      security.istio.io/tlsMode: istio
  podMetricsEndpoints:
    - port: http-envoy-prom
      interval: 15s
```

**Key Metrics:**
- `istio_requests_total`: Total requests
- `istio_request_duration_milliseconds`: Request latency
- `istio_request_bytes`: Request size
- `istio_response_bytes`: Response size
- `istio_tcp_connections_opened_total`: TCP connections
- `pilot_xds_pushes`: Configuration pushes from Pilot

### **7.2 Distributed Tracing (Jaeger)**

```yaml
# Jaeger deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jaeger
  namespace: observability
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: jaeger
          image: jaegertracing/all-in-one:1.50
          env:
            - name: COLLECTOR_ZIPKIN_HOST_PORT
              value: ":9411"
          ports:
            - containerPort: 9411  # Zipkin collector
            - containerPort: 16686  # Jaeger UI
```

**Trace Example:**
```
Trace ID: 1a2b3c4d5e6f7g8h
Span 1: istio-ingressgateway → login-ui (50ms)
Span 2: login-ui → am (100ms)
Span 3: am → ds-idrepo (30ms)
Total: 180ms
```

---

## 8. Best Practices

1. **Use Istio for Layer 7, Calico for Layer 3/4**
   - Defense in depth
   - Istio: HTTP routing, retries, circuit breaking
   - Calico: IP/port filtering, deny-by-default

2. **Enable mTLS in STRICT mode**
   - All service-to-service traffic encrypted
   - Automatic certificate rotation

3. **Use consistent hash load balancing for stateful apps**
   - AM sessions stick to same pod
   - Use cookie-based hashing

4. **Configure circuit breakers**
   - Prevent cascading failures
   - Outlier detection for unhealthy pods

5. **Monitor Istio metrics**
   - Request rate, latency, errors
   - Alert on anomalies

6. **Use Istio Egress Gateway for external calls**
   - Controlled outbound traffic
   - Audit external API calls

7. **Test network policies in staging**
   - Verify connectivity before production
   - Use `kubectl exec` to test

8. **Keep Istio updated**
   - Security patches
   - New features

9. **Use namespace isolation**
   - Separate dev/staging/prod
   - Different mTLS policies per namespace

10. **Document traffic flows**
    - Know which services talk to which
    - Update policies when adding services
