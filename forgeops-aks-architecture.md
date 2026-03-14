# ForgeRock Identity Platform on AKS - Architecture Flow

## 🌐 External Traffic Flow

```
Internet/Users
      ↓
[Azure Load Balancer] (Public IP)
      ↓
[NGINX Ingress Controller] (Pod in kube-system or ingress-nginx namespace)
      ↓
[Ingress Resources] (Routes traffic based on hostname/path)
      ↓
┌─────────────────────────────────────────────────────────────┐
│                    identity-platform namespace               │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Kubernetes Services (ClusterIP)          │  │
│  │  • am-service (port 80)                              │  │
│  │  • idm-service (port 80)                             │  │
│  │  • admin-ui-service (port 80)                        │  │
│  │  • end-user-ui-service (port 80)                     │  │
│  │  • login-ui-service (port 80)                        │  │
│  │  • ig-service (port 80)                              │  │
│  │  • ds-idrepo-service (port 1636, 1389, 8080)        │  │
│  │  • ds-cts-service (port 1636, 1389, 8080)           │  │
│  └──────────────────────────────────────────────────────┘  │
│                           ↓                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                Application Pods                       │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## 🏗️ Detailed Component Architecture

### 1. **Frontend Layer (Stateless - Deployments)**

```
┌─────────────────────────────────────────────────────────────┐
│                      Frontend UIs                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  [Admin UI Deployment]                                      │
│  ├─ Pod 1 (admin-ui-xxx)                                   │
│  ├─ Pod 2 (admin-ui-yyy) ← HPA can scale                   │
│  └─ Container: nginx + Vue.js app                          │
│      └─ Talks to → IDM Service                             │
│                                                              │
│  [End User UI Deployment]                                   │
│  ├─ Pod 1 (end-user-ui-xxx)                                │
│  └─ Container: nginx + Vue.js app                          │
│      └─ Talks to → IDM Service                             │
│                                                              │
│  [Login UI Deployment]                                      │
│  ├─ Pod 1 (login-ui-xxx)                                   │
│  └─ Container: nginx + Vue.js app                          │
│      └─ Talks to → AM Service                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 2. **Application Layer (Stateless - Deployments)**

```
┌─────────────────────────────────────────────────────────────┐
│                   Core Services Layer                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  [AM (Access Manager) Deployment]                           │
│  ├─ Pod 1 (am-xxx)                                         │
│  ├─ Pod 2 (am-yyy) ← HPA autoscaling                       │
│  └─ Container: Tomcat + AM application                     │
│      ├─ Volume: fbc (emptyDir)                             │
│      ├─ Volume: am-secrets (projected)                     │
│      ├─ ConfigMap: am-logback (logging config)             │
│      ├─ Probes: liveness, readiness, startup               │
│      └─ Talks to → DS-CTS, DS-IDRepo                       │
│                                                              │
│  [IDM (Identity Manager) Deployment]                        │
│  ├─ Pod 1 (idm-xxx)                                        │
│  ├─ Pod 2 (idm-yyy) ← HPA autoscaling                      │
│  └─ Container: Java + IDM application                      │
│      ├─ ConfigMap: idm-configmap (IDM config)              │
│      ├─ Volume: idm-secrets                                │
│      └─ Talks to → DS-IDRepo, AM                           │
│                                                              │
│  [IG (Identity Gateway) Deployment]                         │
│  ├─ Pod 1 (ig-xxx)                                         │
│  └─ Container: Java + IG application                       │
│      └─ Proxies/Routes to → AM, IDM                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 3. **Data Layer (Stateful - StatefulSets)**

```
┌─────────────────────────────────────────────────────────────┐
│              Directory Services (Persistent)                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  [DS-IDRepo StatefulSet] (User Identity Repository)         │
│  ├─ Pod: ds-idrepo-0 (stable hostname)                     │
│  │   ├─ Container: OpenDJ/DS                               │
│  │   ├─ PVC: data-ds-idrepo-0                              │
│  │   │   └─ Azure Disk (Premium_LRS)                       │
│  │   │       └─ StorageClass: fast                         │
│  │   ├─ ConfigMap: ds-lifecycle-scripts                    │
│  │   ├─ Secret: ds-passwords, ds-env-secrets               │
│  │   └─ Ports: 1636 (LDAPS), 1389 (LDAP), 8080 (HTTP)     │
│  │                                                          │
│  ├─ Pod: ds-idrepo-1 (replica - if scaled)                 │
│  │   └─ PVC: data-ds-idrepo-1                              │
│  │                                                          │
│  └─ Headless Service: ds-idrepo (for pod discovery)        │
│                                                              │
│  [DS-CTS StatefulSet] (Core Token Service - Sessions)       │
│  ├─ Pod: ds-cts-0                                          │
│  │   ├─ Container: OpenDJ/DS                               │
│  │   ├─ PVC: data-ds-cts-0                                 │
│  │   │   └─ Azure Disk (Premium_LRS)                       │
│  │   └─ Ports: 1636, 1389, 8080                           │
│  │                                                          │
│  └─ Headless Service: ds-cts                               │
│                                                              │
│  [Snapshot CronJobs] (Backup automation)                    │
│  ├─ ds-idrepo-snapshot-cronjob                             │
│  └─ ds-cts-snapshot-cronjob                                │
│      └─ Creates VolumeSnapshots using Azure CSI            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 4. **Configuration & Jobs Layer**

```
┌─────────────────────────────────────────────────────────────┐
│                  Jobs & Configuration                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  [Amster Job] (One-time configuration import)               │
│  ├─ Pod: amster-xxx (runs once, then completes)            │
│  └─ Container: Amster CLI                                  │
│      ├─ ConfigMap: amster-files (config scripts)           │
│      ├─ Imports configuration into AM                      │
│      └─ Status: Completed (or Failed)                      │
│                                                              │
│  [LDIF Importer Job] (Optional - import user data)          │
│  └─ Imports LDIF files into DS-IDRepo                      │
│                                                              │
│  [ConfigMaps] (Configuration data)                          │
│  ├─ platform-config-configmap                              │
│  ├─ am-logback-configmap                                   │
│  ├─ idm-configmap                                          │
│  ├─ ds-lifecycle-scripts-configmap                         │
│  └─ ds-snapshot-configmap                                  │
│                                                              │
│  [Secrets] (Sensitive data)                                 │
│  ├─ ds-passwords (directory manager passwords)             │
│  ├─ am-passwords (keystore passwords)                      │
│  ├─ am-env-secrets (encryption keys, shared secrets)       │
│  ├─ idm-env-secrets (IDM passwords)                        │
│  └─ ds-env-secrets (application passwords)                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## 🔄 Complete Request Flow Example

### User Login Flow:

```
1. User Browser
   ↓ (HTTPS: identity-platform.domain.com)
   
2. Azure Load Balancer (Public IP: x.x.x.x)
   ↓
   
3. NGINX Ingress Controller Pod
   ↓ (reads Ingress rules)
   
4. Ingress Resource (login-ui-ingress)
   ↓ (routes to service)
   
5. login-ui-service (ClusterIP)
   ↓ (load balances to pods)
   
6. Login UI Pod (login-ui-xxx)
   ↓ (serves login page)
   
7. User submits credentials
   ↓ (POST to AM)
   
8. am-service (ClusterIP)
   ↓
   
9. AM Pod (am-xxx)
   ├─ Validates credentials
   ├─ Queries → ds-idrepo-service
   │            ↓
   │         DS-IDRepo Pod (ds-idrepo-0)
   │            ├─ LDAP query on PVC storage
   │            └─ Returns user data
   │
   └─ Creates session → ds-cts-service
                        ↓
                     DS-CTS Pod (ds-cts-0)
                        └─ Stores session token in PVC
   
10. AM returns authentication token
    ↓
    
11. User redirected to End User UI
    ↓
    
12. end-user-ui-service → End User UI Pod
    ↓ (calls IDM for user profile)
    
13. idm-service → IDM Pod
    ↓ (queries directory)
    
14. DS-IDRepo returns user profile
    ↓
    
15. User sees dashboard
```

## 🔧 AKS-Specific Components

### Storage Architecture:

```
[Azure Disk CSI Driver]
        ↓
[StorageClass: fast]
  provisioner: disk.csi.azure.com
  parameters:
    storageaccounttype: Premium_LRS
    kind: Managed
        ↓
[PersistentVolumeClaim (PVC)]
  ├─ data-ds-idrepo-0 (e.g., 100Gi)
  └─ data-ds-cts-0 (e.g., 100Gi)
        ↓
[PersistentVolume (PV)] - Auto-provisioned
        ↓
[Azure Managed Disk] - Attached to Node
        ↓
[Pod Volume Mount] - /opt/opendj/data
```

### Snapshot Architecture:

```
[VolumeSnapshotClass: ds-snapshot-class]
  driver: disk.csi.azure.com
        ↓
[CronJob: ds-idrepo-snapshot-cronjob]
  schedule: "0 2 * * *" (2 AM daily)
        ↓
[VolumeSnapshot] - Point-in-time backup
        ↓
[Azure Disk Snapshot] - Stored in Azure
```

### Networking Architecture:

```
[AKS Cluster]
  ├─ Virtual Network (VNet)
  │   └─ Subnet: aks-subnet
  │
  ├─ Node Pool (VMs)
  │   ├─ Node 1 (runs pods)
  │   ├─ Node 2 (runs pods)
  │   └─ Node 3 (runs pods)
  │
  ├─ Pod Network (CNI)
  │   └─ Each pod gets IP from subnet
  │
  └─ Services
      ├─ ClusterIP (internal only)
      └─ LoadBalancer (for Ingress Controller)
          └─ Azure Load Balancer (Public IP)
```

## 📊 Resource Scaling

### Horizontal Pod Autoscaler (HPA):

```
[Metrics Server] (monitors pod CPU/memory)
        ↓
[HPA Resource: am-hpa]
  minReplicas: 1
  maxReplicas: 100
  targetCPUUtilizationPercentage: 80
        ↓
[Deployment: am]
  ├─ Current: 2 replicas
  ├─ CPU usage: 85% → Scale up!
  └─ New: 3 replicas
        ↓
[Kubernetes Scheduler]
        ↓
[New Pod: am-zzz] created on available node
```

## 🔐 Security Flow

```
[TLS/SSL Certificate]
  ├─ Option 1: cert-manager + Let's Encrypt
  │   └─ Auto-renews certificates
  │
  └─ Option 2: Manual certificate in Secret
      └─ Secret: identity-platform-tls
          ↓
[Ingress Resource]
  tls:
    - secretName: identity-platform-tls
      hosts:
        - identity-platform.domain.com
          ↓
[NGINX Ingress Controller]
  └─ Terminates TLS
      └─ Forwards HTTP to backend services
```

## 📝 Key Kubernetes Resources Summary

| Resource Type | Component | Purpose | Replicas |
|--------------|-----------|---------|----------|
| **Deployment** | AM | Authentication | 1+ (HPA) |
| **Deployment** | IDM | Identity Management | 1+ (HPA) |
| **Deployment** | Admin UI | Admin Console | 1+ (HPA) |
| **Deployment** | End User UI | User Portal | 1+ (HPA) |
| **Deployment** | Login UI | Login Pages | 1+ (HPA) |
| **Deployment** | IG | API Gateway | 1 |
| **StatefulSet** | DS-IDRepo | User Directory | 1-3 |
| **StatefulSet** | DS-CTS | Session Store | 1-3 |
| **Job** | Amster | Config Import | 1 (once) |
| **CronJob** | Snapshots | Backups | Scheduled |
| **Service** | All | Networking | - |
| **Ingress** | All | External Access | - |
| **ConfigMap** | Various | Configuration | - |
| **Secret** | Various | Credentials | - |
| **PVC** | DS | Persistent Storage | Per pod |
| **HPA** | Apps | Auto-scaling | - |

---

This architecture provides high availability, scalability, and resilience for the ForgeRock Identity Platform on AKS!
