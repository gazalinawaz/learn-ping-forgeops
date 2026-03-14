# Complete AKS Architecture for ForgeRock Identity Platform

## 🌍 Full Azure Infrastructure Overview

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              AZURE CLOUD                                         │
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────┐ │
│  │                          Azure Subscription                                 │ │
│  │                                                                             │ │
│  │  ┌───────────────────────────────────────────────────────────────────────┐ │ │
│  │  │                      Resource Group: rg-forgerock-prod                 │ │ │
│  │  │                                                                        │ │ │
│  │  │  ┌──────────────────────────────────────────────────────────────────┐ │ │ │
│  │  │  │              Azure Virtual Network (VNet)                        │ │ │ │
│  │  │  │              Name: vnet-forgerock                                │ │ │ │
│  │  │  │              CIDR: 10.0.0.0/16                                   │ │ │ │
│  │  │  │                                                                  │ │ │ │
│  │  │  │  ┌────────────────────────────────────────────────────────────┐ │ │ │ │
│  │  │  │  │  Subnet: aks-subnet                                        │ │ │ │ │
│  │  │  │  │  CIDR: 10.0.1.0/24                                         │ │ │ │ │
│  │  │  │  │  ┌──────────────────────────────────────────────────────┐ │ │ │ │ │
│  │  │  │  │  │                                                      │ │ │ │ │ │
│  │  │  │  │  │        AKS CLUSTER: aks-forgerock-prod              │ │ │ │ │ │
│  │  │  │  │  │        Kubernetes Version: 1.28.x                    │ │ │ │ │ │
│  │  │  │  │  │                                                      │ │ │ │ │ │
│  │  │  │  │  └──────────────────────────────────────────────────────┘ │ │ │ │ │
│  │  │  │  └────────────────────────────────────────────────────────────┘ │ │ │ │
│  │  │  │                                                                  │ │ │ │
│  │  │  │  ┌────────────────────────────────────────────────────────────┐ │ │ │ │
│  │  │  │  │  Subnet: appgw-subnet (Optional)                          │ │ │ │ │
│  │  │  │  │  CIDR: 10.0.2.0/24                                         │ │ │ │ │
│  │  │  │  │  For: Application Gateway (WAF)                            │ │ │ │ │
│  │  │  │  └────────────────────────────────────────────────────────────┘ │ │ │ │
│  │  │  │                                                                  │ │ │ │
│  │  │  │  ┌────────────────────────────────────────────────────────────┐ │ │ │ │
│  │  │  │  │  Subnet: private-endpoints-subnet                          │ │ │ │ │
│  │  │  │  │  CIDR: 10.0.3.0/24                                         │ │ │ │ │
│  │  │  │  │  For: Private endpoints to Azure services                  │ │ │ │ │
│  │  │  │  └────────────────────────────────────────────────────────────┘ │ │ │ │
│  │  │  └──────────────────────────────────────────────────────────────────┘ │ │ │
│  │  │                                                                        │ │ │
│  │  │  • Azure Load Balancer (Public IP: 20.x.x.x)                          │ │ │
│  │  │  • Azure Container Registry (acrforgerockprod.azurecr.io)             │ │ │
│  │  │  • Azure Key Vault (kv-forgerock-prod)                                │ │ │
│  │  │  • Azure Monitor / Log Analytics (law-forgerock-prod)                 │ │ │
│  │  │  • Azure Disk Storage (Premium SSD)                                   │ │ │
│  │  │  • Azure DNS Zone (yourdomain.com)                                    │ │ │
│  │  └───────────────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

See the full document for detailed diagrams of:
- AKS Cluster Node Pools
- Networking Flow
- Storage Architecture
- Security & Identity
- Monitoring & Observability
- Auto-Scaling
- Complete Data Flow Examples
