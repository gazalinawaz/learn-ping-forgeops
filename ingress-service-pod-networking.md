# Understanding Ingress → Service → Pod Networking in AKS

## 🎯 Overview: The Three-Layer Routing Model

```
┌─────────────────────────────────────────────────────────────┐
│  LAYER 1: INGRESS (Routing & TLS Termination)              │
│  • Routes traffic based on hostname and path                │
│  • Terminates TLS/SSL                                       │
│  • Implemented by: NGINX Ingress Controller                 │
└────────────────────────┬────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  LAYER 2: SERVICE (Load Balancing)                          │
│  • Provides stable endpoint (ClusterIP)                     │
│  • Load balances across pod replicas                        │
│  • Service discovery via DNS                                │
└────────────────────────┬────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  LAYER 3: POD (Application Container)                       │
│  • Actual application running                               │
│  • Has unique IP address                                    │
│  • Can scale horizontally                                   │
└─────────────────────────────────────────────────────────────┘
```

## 📋 Example: AM (Access Manager) Traffic Flow

### Step-by-Step Breakdown

```
USER REQUEST:
  https://identity-platform.yourdomain.com/am/json/authenticate

┌─────────────────────────────────────────────────────────────┐
│ STEP 1: INGRESS RESOURCE (Routing Rule)                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  apiVersion: networking.k8s.io/v1                           │
│  kind: Ingress                                              │
│  metadata:                                                  │
│    name: am-ingress                                         │
│    namespace: identity-platform                             │
│    annotations:                                             │
│      nginx.ingress.kubernetes.io/ssl-redirect: "true"       │
│      nginx.ingress.kubernetes.io/affinity: cookie           │
│  spec:                                                      │
│    ingressClassName: nginx                                  │
│    tls:                                                     │
│      - secretName: identity-platform-tls                    │
│        hosts:                                               │
│          - identity-platform.yourdomain.com                 │
│    rules:                                                   │
│      - host: identity-platform.yourdomain.com               │
│        http:                                                │
│          paths:                                             │
│            - path: /am                                      │
│              pathType: Prefix                               │
│              backend:                                       │
│                service:                                     │
│                  name: am-service    ← ROUTES TO SERVICE    │
│                  port:                                      │
│                    number: 80                               │
│                                                              │
│  What happens:                                              │
│  1. NGINX reads this Ingress resource                       │
│  2. Matches: host + path (/am)                              │
│  3. Terminates TLS using certificate from secret            │
│  4. Forwards HTTP request to: am-service:80                 │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│ STEP 2: SERVICE (Load Balancer)                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  apiVersion: v1                                             │
│  kind: Service                                              │
│  metadata:                                                  │
│    name: am-service                                         │
│    namespace: identity-platform                             │
│  spec:                                                      │
│    type: ClusterIP                                          │
│    clusterIP: 10.1.1.10  ← STABLE VIRTUAL IP               │
│    selector:                                                │
│      app: am               ← MATCHES PODS WITH THIS LABEL   │
│    ports:                                                   │
│      - protocol: TCP                                        │
│        port: 80            ← SERVICE PORT (what ingress calls)│
│        targetPort: 8080    ← POD PORT (where app listens)  │
│                                                              │
│  What happens:                                              │
│  1. Service receives request on port 80                     │
│  2. Looks up pods matching selector: app=am                 │
│  3. Gets list of pod IPs (endpoints):                       │
│     • 10.0.1.50 (am-xxx)                                    │
│     • 10.0.1.51 (am-yyy)                                    │
│  4. Load balances (round-robin) to one pod                  │
│  5. Forwards to pod IP:8080                                 │
│                                                              │
│  Service DNS:                                               │
│  • am-service.identity-platform.svc.cluster.local          │
│  • Resolves to: 10.1.1.10                                   │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│ STEP 3: POD (Application Container)                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  apiVersion: v1                                             │
│  kind: Pod                                                  │
│  metadata:                                                  │
│    name: am-xxx                                             │
│    namespace: identity-platform                             │
│    labels:                                                  │
│      app: am               ← MATCHED BY SERVICE SELECTOR    │
│  spec:                                                      │
│    containers:                                              │
│      - name: am                                             │
│        image: us-docker.pkg.dev/.../am:7.5.0                │
│        ports:                                               │
│          - containerPort: 8080  ← APP LISTENS HERE          │
│        env:                                                 │
│          - name: CATALINA_OPTS                              │
│            value: "-Xmx2g"                                  │
│                                                              │
│  Pod Details:                                               │
│  • Pod IP: 10.0.1.50 (from VNet via Azure CNI)              │
│  • Container: Tomcat running on port 8080                   │
│  • Application: ForgeRock AM                                │
│                                                              │
│  What happens:                                              │
│  1. Pod receives request on 10.0.1.50:8080                  │
│  2. Tomcat processes the request                            │
│  3. AM application handles authentication                   │
│  4. Returns response back through the chain                 │
└─────────────────────────────────────────────────────────────┘
```

## 🔍 Deep Dive: How Services Find Pods

### Endpoints Object (Auto-Created)

```
When you create a Service, Kubernetes automatically creates an Endpoints object:

┌─────────────────────────────────────────────────────────────┐
│  kubectl get endpoints am-service -n identity-platform       │
└─────────────────────────────────────────────────────────────┘

apiVersion: v1
kind: Endpoints
metadata:
  name: am-service
  namespace: identity-platform
subsets:
  - addresses:
      - ip: 10.0.1.50        ← Pod 1 IP
        nodeName: aks-apppool-xxxxx-vmss000000
        targetRef:
          kind: Pod
          name: am-xxx
      - ip: 10.0.1.51        ← Pod 2 IP
        nodeName: aks-apppool-xxxxx-vmss000001
        targetRef:
          kind: Pod
          name: am-yyy
    ports:
      - port: 8080           ← Target port on pods
        protocol: TCP

The Service uses this Endpoints list to know which pods to route to!
```

### How Load Balancing Works

```
┌─────────────────────────────────────────────────────────────┐
│              Service: am-service (10.1.1.10:80)              │
│                                                              │
│  Endpoints: [10.0.1.50:8080, 10.0.1.51:8080]                │
│                                                              │
│  Load Balancing Algorithm: Round-Robin (default)            │
│                                                              │
│  Request 1 → 10.0.1.50:8080 (am-xxx)                        │
│  Request 2 → 10.0.1.51:8080 (am-yyy)                        │
│  Request 3 → 10.0.1.50:8080 (am-xxx)                        │
│  Request 4 → 10.0.1.51:8080 (am-yyy)                        │
│                                                              │
│  Implementation: iptables or IPVS rules on each node        │
└─────────────────────────────────────────────────────────────┘

Behind the scenes (iptables):
  -A KUBE-SERVICES -d 10.1.1.10/32 -p tcp -m tcp --dport 80 \
     -j KUBE-SVC-AM

  -A KUBE-SVC-AM -m statistic --mode random --probability 0.5 \
     -j KUBE-SEP-AM-1

  -A KUBE-SVC-AM -j KUBE-SEP-AM-2

  -A KUBE-SEP-AM-1 -p tcp -m tcp \
     -j DNAT --to-destination 10.0.1.50:8080

  -A KUBE-SEP-AM-2 -p tcp -m tcp \
     -j DNAT --to-destination 10.0.1.51:8080
```

## 🌐 Complete Network Path with IP Addresses

```
┌─────────────────────────────────────────────────────────────┐
│  1. User Browser                                            │
│     https://identity-platform.yourdomain.com/am/authenticate│
└────────────────────────┬────────────────────────────────────┘
                         │
                         ↓ DNS resolves to 20.x.x.x
┌─────────────────────────────────────────────────────────────┐
│  2. Azure Load Balancer                                     │
│     Public IP: 20.x.x.x                                     │
│     Port: 443                                               │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ↓ Routes to backend pool
┌─────────────────────────────────────────────────────────────┐
│  3. NGINX Ingress Controller Pod                            │
│     Pod IP: 10.0.1.10                                       │
│     Port: 443 (receives), 80 (forwards)                     │
│                                                              │
│     Actions:                                                │
│     • Terminates TLS                                        │
│     • Reads Ingress rules                                   │
│     • Matches: host + path /am                              │
│     • Decides: Forward to am-service:80                     │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ↓ HTTP to am-service
┌─────────────────────────────────────────────────────────────┐
│  4. Service: am-service                                     │
│     ClusterIP: 10.1.1.10                                    │
│     Port: 80                                                │
│                                                              │
│     Actions:                                                │
│     • Receives: 10.1.1.10:80                                │
│     • Looks up endpoints                                    │
│     • Selects pod: 10.0.1.50 (round-robin)                  │
│     • Forwards to: 10.0.1.50:8080                           │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ↓ TCP to pod IP
┌─────────────────────────────────────────────────────────────┐
│  5. Pod: am-xxx                                             │
│     Pod IP: 10.0.1.50                                       │
│     Container Port: 8080                                    │
│                                                              │
│     Actions:                                                │
│     • Receives: 10.0.1.50:8080                              │
│     • Tomcat processes request                              │
│     • AM application handles authentication                 │
│     • Returns response                                      │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ↓ Response travels back
┌─────────────────────────────────────────────────────────────┐
│  Response Path (reverse):                                   │
│  Pod → Service → NGINX → Azure LB → User Browser            │
└─────────────────────────────────────────────────────────────┘
```

## 🔄 What Happens When Pods Scale

### Scenario: HPA Scales AM from 2 to 3 replicas

```
BEFORE SCALING:
┌─────────────────────────────────────────────────────────────┐
│  Service: am-service (10.1.1.10)                            │
│  Endpoints: [10.0.1.50, 10.0.1.51]                          │
│                                                              │
│  Pods:                                                      │
│  ├─ am-xxx (10.0.1.50)                                      │
│  └─ am-yyy (10.0.1.51)                                      │
└─────────────────────────────────────────────────────────────┘

HPA TRIGGERS SCALE UP (CPU > 70%):
┌─────────────────────────────────────────────────────────────┐
│  Deployment Controller creates new pod                      │
└─────────────────────────────────────────────────────────────┘

AFTER SCALING:
┌─────────────────────────────────────────────────────────────┐
│  Service: am-service (10.1.1.10)                            │
│  Endpoints: [10.0.1.50, 10.0.1.51, 10.0.1.52] ← UPDATED!    │
│                                                              │
│  Pods:                                                      │
│  ├─ am-xxx (10.0.1.50)                                      │
│  ├─ am-yyy (10.0.1.51)                                      │
│  └─ am-zzz (10.0.1.52) ← NEW POD                            │
│                                                              │
│  Load balancing now distributes across 3 pods:              │
│  Request 1 → 10.0.1.50                                      │
│  Request 2 → 10.0.1.51                                      │
│  Request 3 → 10.0.1.52                                      │
│  Request 4 → 10.0.1.50                                      │
└─────────────────────────────────────────────────────────────┘

KEY POINT: Ingress doesn't change! It still points to am-service:80
The Service automatically picks up the new pod via label selector.
```

## 🎭 Different Service Types

### 1. ClusterIP (Most Common - Used by AM, IDM, UIs)

```
┌─────────────────────────────────────────────────────────────┐
│  Service Type: ClusterIP                                    │
│  ClusterIP: 10.1.1.10 (internal only)                       │
│                                                              │
│  Accessible from:                                           │
│  ✓ Other pods in the cluster                                │
│  ✓ Ingress controller                                       │
│  ✗ Outside the cluster                                      │
│                                                              │
│  Use case: Internal services (AM, IDM, UIs)                 │
└─────────────────────────────────────────────────────────────┘
```

### 2. Headless Service (Used by DS StatefulSets)

```
┌─────────────────────────────────────────────────────────────┐
│  Service Type: Headless (ClusterIP: None)                   │
│  No ClusterIP assigned!                                     │
│                                                              │
│  DNS returns pod IPs directly:                              │
│  ds-idrepo-service.identity-platform.svc.cluster.local      │
│    → 10.0.1.110, 10.0.1.111, 10.0.1.112                     │
│                                                              │
│  Individual pod DNS:                                        │
│  ds-idrepo-0.ds-idrepo-service.identity-platform.svc...     │
│    → 10.0.1.110                                             │
│                                                              │
│  Use case: StatefulSets where you need to address           │
│            specific pods (database replication)             │
└─────────────────────────────────────────────────────────────┘
```

### 3. LoadBalancer (Used by NGINX Ingress)

```
┌─────────────────────────────────────────────────────────────┐
│  Service Type: LoadBalancer                                 │
│  ClusterIP: 10.1.2.10 (internal)                            │
│  External IP: 20.x.x.x (from Azure LB)                      │
│                                                              │
│  Accessible from:                                           │
│  ✓ Internet (via external IP)                               │
│  ✓ Other pods (via ClusterIP)                               │
│                                                              │
│  Use case: NGINX Ingress Controller                         │
│            (needs to receive external traffic)              │
└─────────────────────────────────────────────────────────────┘
```

## 🔍 Troubleshooting: How to Inspect Each Layer

### Check Ingress

```bash
# List all ingresses
kubectl get ingress -n identity-platform

# Describe specific ingress
kubectl describe ingress am-ingress -n identity-platform

# Check if ingress has an address
kubectl get ingress am-ingress -n identity-platform -o yaml | grep address

# View NGINX Ingress Controller logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
```

### Check Service

```bash
# List all services
kubectl get svc -n identity-platform

# Describe service (shows endpoints)
kubectl describe svc am-service -n identity-platform

# Get service details
kubectl get svc am-service -n identity-platform -o yaml

# Check endpoints (should match pod IPs)
kubectl get endpoints am-service -n identity-platform
```

### Check Pods

```bash
# List all pods
kubectl get pods -n identity-platform -o wide

# Check pod labels (must match service selector)
kubectl get pods -n identity-platform --show-labels

# Describe pod
kubectl describe pod am-xxx -n identity-platform

# Check pod IP
kubectl get pod am-xxx -n identity-platform -o jsonpath='{.status.podIP}'

# Test connectivity to pod directly
kubectl exec -it am-xxx -n identity-platform -- curl localhost:8080/am/json/health
```

### Test the Complete Flow

```bash
# 1. Test from outside cluster (via Ingress)
curl https://identity-platform.yourdomain.com/am/json/health

# 2. Test from inside cluster (via Service)
kubectl run test-pod --rm -it --image=curlimages/curl -- \
  curl http://am-service.identity-platform.svc.cluster.local/am/json/health

# 3. Test pod directly (via Pod IP)
kubectl run test-pod --rm -it --image=curlimages/curl -- \
  curl http://10.0.1.50:8080/am/json/health
```

## 📊 Summary Table

| Layer | Resource | IP Address | Port | Purpose |
|-------|----------|------------|------|---------|
| **External** | Azure LB | 20.x.x.x | 443 | Public endpoint |
| **Ingress** | NGINX Pod | 10.0.1.10 | 443→80 | Routing & TLS |
| **Service** | am-service | 10.1.1.10 | 80→8080 | Load balancing |
| **Pod** | am-xxx | 10.0.1.50 | 8080 | Application |
| **Pod** | am-yyy | 10.0.1.51 | 8080 | Application |

## 🎯 Key Takeaways

1. **Ingress** = Traffic router (hostname + path → service)
2. **Service** = Stable endpoint + load balancer (service → pods)
3. **Pod** = Actual application (ephemeral, can be replaced)

**Why this separation?**
- Pods can die and be recreated with new IPs
- Service provides stable IP that doesn't change
- Ingress provides stable hostname that doesn't change
- Each layer can scale independently

**Traffic always flows:** Ingress → Service → Pod (never direct to pod from ingress!)
