# AKS Architecture - Part 1: Azure Infrastructure

## 🌍 Complete Azure Infrastructure Layer

```
Internet Users
      ↓
┌─────────────────────────────────────────────────────────────┐
│                    Azure DNS (Optional)                      │
│  Zone: yourdomain.com                                       │
│  A Record: identity-platform → 20.x.x.x                     │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│              Azure Load Balancer (Standard SKU)              │
│  • Type: Public                                             │
│  • Public IP: 20.x.x.x                                      │
│  • Frontend: Port 80, 443                                   │
│  • Backend Pool: NGINX Ingress Controller pods              │
│  • Health Probes: HTTP/HTTPS                                │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│                  Virtual Network (VNet)                      │
│  Name: vnet-forgerock                                       │
│  Address Space: 10.0.0.0/16                                 │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Subnet 1: aks-subnet                                  │ │
│  │  CIDR: 10.0.1.0/24                                     │ │
│  │  Purpose: AKS nodes and pods                           │ │
│  │  NSG: Allow 443 inbound, allow internal traffic        │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Subnet 2: appgw-subnet (Optional)                     │ │
│  │  CIDR: 10.0.2.0/24                                     │ │
│  │  Purpose: Application Gateway / WAF                    │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Subnet 3: private-endpoints-subnet                    │ │
│  │  CIDR: 10.0.3.0/24                                     │ │
│  │  Purpose: Private endpoints to Azure services          │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 🖥️ AKS Cluster Components

```
┌─────────────────────────────────────────────────────────────┐
│           AKS Cluster: aks-forgerock-prod                    │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  CONTROL PLANE (Managed by Azure - Free)              │ │
│  │  • API Server                                          │ │
│  │  • etcd (cluster state)                                │ │
│  │  • Controller Manager                                  │ │
│  │  • Scheduler                                           │ │
│  │  • Cloud Controller Manager                            │ │
│  └────────────────────────────────────────────────────────┘ │
│                           ↓                                  │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  NODE POOL 1: systempool                              │ │
│  │  • VM Size: Standard_D4s_v3 (4 vCPU, 16 GB)           │ │
│  │  • Count: 3 nodes (for HA)                            │ │
│  │  • OS Disk: 128 GB Premium SSD                        │ │
│  │  • Purpose: System pods (CoreDNS, metrics, etc.)      │ │
│  │                                                        │ │
│  │  Nodes:                                               │ │
│  │  ├─ aks-systempool-xxxxx-vmss000000                   │ │
│  │  ├─ aks-systempool-xxxxx-vmss000001                   │ │
│  │  └─ aks-systempool-xxxxx-vmss000002                   │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  NODE POOL 2: apppool (User workloads)                │ │
│  │  • VM Size: Standard_D8s_v3 (8 vCPU, 32 GB)           │ │
│  │  • Count: 3-10 (autoscaling enabled)                  │ │
│  │  • OS Disk: 256 GB Premium SSD                        │ │
│  │  • Purpose: AM, IDM, UI applications                  │ │
│  │                                                        │ │
│  │  Nodes:                                               │ │
│  │  ├─ aks-apppool-xxxxx-vmss000000                      │ │
│  │  │   ├─ AM pods (2 replicas)                          │ │
│  │  │   └─ IDM pods (1 replica)                          │ │
│  │  ├─ aks-apppool-xxxxx-vmss000001                      │ │
│  │  │   ├─ UI pods (Admin, End User, Login)              │ │
│  │  │   └─ IG pods                                       │ │
│  │  └─ aks-apppool-xxxxx-vmss000002 (scaled up)          │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  NODE POOL 3: dspool (Stateful workloads)             │ │
│  │  • VM Size: Standard_E8s_v3 (8 vCPU, 64 GB)           │ │
│  │  • Count: 3 (fixed)                                   │ │
│  │  • OS Disk: 256 GB Premium SSD                        │ │
│  │  • Purpose: DS-IDRepo, DS-CTS databases               │ │
│  │  • Taints: workload=database:NoSchedule               │ │
│  │                                                        │ │
│  │  Nodes:                                               │ │
│  │  ├─ aks-dspool-xxxxx-vmss000000                       │ │
│  │  │   ├─ ds-idrepo-0 (200 GB disk attached)           │ │
│  │  │   └─ ds-cts-0 (100 GB disk attached)              │ │
│  │  ├─ aks-dspool-xxxxx-vmss000001                       │ │
│  │  │   └─ ds-idrepo-1 (if scaled)                      │ │
│  │  └─ aks-dspool-xxxxx-vmss000002 (standby)             │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 🔌 Azure Services Integration

```
┌─────────────────────────────────────────────────────────────┐
│              Azure Container Registry (ACR)                  │
│  Name: acrforgerockprod.azurecr.io                          │
│  SKU: Premium                                               │
│  Purpose: Store custom container images                     │
│  Integration: AKS pulls images via managed identity         │
└──────────────────────────┬──────────────────────────────────┘
                           ↓ (image pull)
                    AKS Cluster Nodes

┌─────────────────────────────────────────────────────────────┐
│                   Azure Key Vault                            │
│  Name: kv-forgerock-prod                                    │
│  Stores:                                                    │
│  • Secrets (passwords, API keys)                            │
│  • Certificates (TLS certs)                                 │
│  • Keys (encryption keys)                                   │
│  Integration: CSI Secret Store driver in AKS                │
└──────────────────────────┬──────────────────────────────────┘
                           ↓ (secret sync)
                    Kubernetes Secrets

┌─────────────────────────────────────────────────────────────┐
│              Azure Monitor / Log Analytics                   │
│  Workspace: law-forgerock-prod                              │
│  Collects:                                                  │
│  • Container logs (stdout/stderr)                           │
│  • Kubernetes events                                        │
│  • Node & pod metrics                                       │
│  • Application logs                                         │
│  Integration: Container Insights enabled on AKS             │
└──────────────────────────┬──────────────────────────────────┘
                           ↓ (logs & metrics)
                    Azure Portal / Dashboards

┌─────────────────────────────────────────────────────────────┐
│                   Azure Disk Storage                         │
│  Type: Premium SSD (Premium_LRS)                            │
│  Purpose: Persistent volumes for DS databases               │
│  Features:                                                  │
│  • Snapshots (backups)                                      │
│  • Volume expansion                                         │
│  • Encryption at rest                                       │
│  Integration: Azure Disk CSI Driver in AKS                  │
└──────────────────────────┬──────────────────────────────────┘
                           ↓ (attached to)
                    DS StatefulSet Pods
```

## 📊 Resource Group Structure

```
Resource Group: rg-forgerock-prod
├── Virtual Network: vnet-forgerock
│   ├── Subnet: aks-subnet
│   ├── Subnet: appgw-subnet
│   └── Subnet: private-endpoints-subnet
│
├── AKS Cluster: aks-forgerock-prod
│   ├── Node Pool: systempool (3 nodes)
│   ├── Node Pool: apppool (3-10 nodes)
│   └── Node Pool: dspool (3 nodes)
│
├── Load Balancer: kubernetes (auto-created)
│   └── Public IP: 20.x.x.x
│
├── Managed Disks (auto-created by AKS)
│   ├── Node OS disks (9 disks)
│   ├── data-ds-idrepo-0 (200 GB)
│   └── data-ds-cts-0 (100 GB)
│
├── Container Registry: acrforgerockprod
│
├── Key Vault: kv-forgerock-prod
│
├── Log Analytics Workspace: law-forgerock-prod
│
├── Network Security Groups
│   ├── aks-subnet-nsg
│   └── appgw-subnet-nsg
│
└── Managed Identity: aks-forgerock-prod-agentpool
    (Used by AKS for Azure resource access)
```

## 💰 Cost Estimation (Monthly - US East)

| Resource | Specification | Estimated Cost |
|----------|--------------|----------------|
| **AKS Control Plane** | Free tier | $0 |
| **System Node Pool** | 3x Standard_D4s_v3 | ~$420 |
| **App Node Pool** | 3-10x Standard_D8s_v3 | ~$840-$2,800 |
| **DS Node Pool** | 3x Standard_E8s_v3 | ~$1,260 |
| **Premium SSD Disks** | 300 GB total | ~$60 |
| **Load Balancer** | Standard SKU | ~$20 |
| **Log Analytics** | 50 GB/month | ~$100 |
| **ACR** | Premium tier | ~$40 |
| **Key Vault** | Standard tier | ~$5 |
| **Bandwidth** | Egress traffic | Variable |
| **Total (Min)** | 9 nodes + services | **~$2,745/month** |
| **Total (Max)** | 16 nodes + services | **~$4,705/month** |

*Note: Prices are approximate and vary by region. Use Azure Pricing Calculator for accurate estimates.*
