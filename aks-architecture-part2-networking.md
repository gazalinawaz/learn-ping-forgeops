# AKS Architecture - Part 2: Networking & Traffic Flow

## 🌐 Complete Network Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          INTERNET / END USERS                            │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │ HTTPS (443)
                                 ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                    Azure Load Balancer (Public)                          │
│  Public IP: 20.x.x.x                                                    │
│  DNS: identity-platform.yourdomain.com                                  │
│  Rules: 80→80, 443→443                                                  │
│  Backend Pool: NGINX Ingress Controller pods                            │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ↓ Routes to VNet
┌─────────────────────────────────────────────────────────────────────────┐
│                    Virtual Network: 10.0.0.0/16                          │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │              Subnet: aks-subnet (10.0.1.0/24)                      │ │
│  │                                                                     │ │
│  │  ┌──────────────────────────────────────────────────────────────┐ │ │
│  │  │  Namespace: ingress-nginx                                    │ │ │
│  │  │                                                               │ │ │
│  │  │  NGINX Ingress Controller (DaemonSet/Deployment)             │ │ │
│  │  │  ├─ Pod: nginx-ingress-xxx (10.0.1.10)                       │ │ │
│  │  │  ├─ Pod: nginx-ingress-yyy (10.0.1.11)                       │ │ │
│  │  │  └─ Pod: nginx-ingress-zzz (10.0.1.12)                       │ │ │
│  │  │                                                               │ │ │
│  │  │  Service: ingress-nginx-controller                           │ │ │
│  │  │  Type: LoadBalancer                                          │ │ │
│  │  │  External IP: 20.x.x.x (from Azure LB)                       │ │ │
│  │  │                                                               │ │ │
│  │  │  Functions:                                                  │ │ │
│  │  │  • Terminates TLS/SSL                                        │ │ │
│  │  │  • Routes based on hostname/path                             │ │ │
│  │  │  • Session affinity (sticky sessions)                        │ │ │
│  │  │  • Load balancing                                            │ │ │
│  │  └──────────────────────────────────────────────────────────────┘ │ │
│  │                              ↓                                     │ │
│  │  ┌──────────────────────────────────────────────────────────────┐ │ │
│  │  │  Namespace: identity-platform                                │ │ │
│  │  │                                                               │ │ │
│  │  │  ┌────────────────────────────────────────────────────────┐ │ │ │
│  │  │  │  INGRESS RESOURCES (Routing Rules)                    │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  am-ingress:                                           │ │ │ │
│  │  │  │    host: identity-platform.yourdomain.com              │ │ │ │
│  │  │  │    path: /am/* → am-service:80                         │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  idm-ingress:                                          │ │ │ │
│  │  │  │    path: /openidm/* → idm-service:80                   │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  admin-ui-ingress:                                     │ │ │ │
│  │  │  │    path: /platform/* → admin-ui-service:80             │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  end-user-ui-ingress:                                  │ │ │ │
│  │  │  │    path: /enduser/* → end-user-ui-service:80           │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  login-ui-ingress:                                     │ │ │ │
│  │  │  │    path: / → login-ui-service:80                       │ │ │ │
│  │  │  └────────────────────────────────────────────────────────┘ │ │ │
│  │  │                              ↓                                │ │ │
│  │  │  ┌────────────────────────────────────────────────────────┐ │ │ │
│  │  │  │  SERVICES (ClusterIP - Internal Load Balancing)        │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  am-service                                            │ │ │ │
│  │  │  │    ClusterIP: 10.1.1.10                                │ │ │ │
│  │  │  │    Port: 80 → targetPort: 8080                         │ │ │ │
│  │  │  │    Selector: app=am                                    │ │ │ │
│  │  │  │    Endpoints: [10.0.1.50, 10.0.1.51]                   │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  idm-service                                           │ │ │ │
│  │  │  │    ClusterIP: 10.1.1.20                                │ │ │ │
│  │  │  │    Port: 80 → targetPort: 8080                         │ │ │ │
│  │  │  │    Endpoints: [10.0.1.60]                              │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  ds-idrepo-service (Headless)                          │ │ │ │
│  │  │  │    ClusterIP: None                                     │ │ │ │
│  │  │  │    Ports: 1636, 1389, 8080                             │ │ │ │
│  │  │  │    DNS: ds-idrepo-0.ds-idrepo-service                  │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  ds-cts-service (Headless)                             │ │ │ │
│  │  │  │    ClusterIP: None                                     │ │ │ │
│  │  │  │    Ports: 1636, 1389, 8080                             │ │ │ │
│  │  │  │    DNS: ds-cts-0.ds-cts-service                        │ │ │ │
│  │  │  └────────────────────────────────────────────────────────┘ │ │ │
│  │  │                              ↓                                │ │ │
│  │  │  ┌────────────────────────────────────────────────────────┐ │ │ │
│  │  │  │  PODS (Application Containers)                         │ │ │ │
│  │  │  │  Each pod has VNet IP (Azure CNI)                      │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  Frontend Pods:                                        │ │ │ │
│  │  │  │  ├─ admin-ui-xxx (10.0.1.70)                           │ │ │ │
│  │  │  │  ├─ end-user-ui-xxx (10.0.1.80)                        │ │ │ │
│  │  │  │  └─ login-ui-xxx (10.0.1.90)                           │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  Application Pods:                                     │ │ │ │
│  │  │  │  ├─ am-xxx (10.0.1.50)                                 │ │ │ │
│  │  │  │  ├─ am-yyy (10.0.1.51)                                 │ │ │ │
│  │  │  │  ├─ idm-xxx (10.0.1.60)                                │ │ │ │
│  │  │  │  └─ ig-xxx (10.0.1.100)                                │ │ │ │
│  │  │  │                                                         │ │ │ │
│  │  │  │  Database Pods (StatefulSet):                          │ │ │ │
│  │  │  │  ├─ ds-idrepo-0 (10.0.1.110)                           │ │ │ │
│  │  │  │  └─ ds-cts-0 (10.0.1.120)                              │ │ │ │
│  │  │  └────────────────────────────────────────────────────────┘ │ │ │
│  │  └──────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

## 🔄 User Login Flow - Step by Step

```
STEP 1: User Opens Browser
  Browser: https://identity-platform.yourdomain.com
        ↓

STEP 2: DNS Resolution
  DNS Query → Azure DNS
  Response: 20.x.x.x (Load Balancer Public IP)
        ↓

STEP 3: TLS Handshake
  Browser → Azure Load Balancer (20.x.x.x:443)
        ↓

STEP 4: Load Balancer Routes
  Azure LB → NGINX Ingress Pod (10.0.1.10)
  Health check: OK
  Load balancing: Round-robin
        ↓

STEP 5: NGINX Terminates TLS
  NGINX Ingress Controller:
    • Reads TLS cert from Secret: identity-platform-tls
    • Decrypts HTTPS → HTTP
    • Reads Ingress rules
    • Path: / matches login-ui-ingress
        ↓

STEP 6: Route to Login UI Service
  NGINX → login-ui-service (ClusterIP: 10.1.1.50)
        ↓

STEP 7: Service Load Balances
  login-ui-service → login-ui-xxx pod (10.0.1.90)
  iptables rules: Round-robin to endpoints
        ↓

STEP 8: Login UI Pod Responds
  Pod: login-ui-xxx
    • nginx serves static files
    • Returns login.html with JavaScript
        ↓

STEP 9: User Sees Login Page
  Browser renders login form
        ↓

STEP 10: User Submits Credentials
  Browser → POST https://identity-platform.yourdomain.com/am/json/authenticate
  Body: { "username": "user@example.com", "password": "***" }
        ↓

STEP 11: Route to AM Service
  Azure LB → NGINX Ingress → am-service (10.1.1.10)
        ↓

STEP 12: AM Service Routes to Pod
  am-service → am-xxx pod (10.0.1.50)
        ↓

STEP 13: AM Authenticates User
  AM Pod (10.0.1.50):
    ┌─────────────────────────────────────────┐
    │ 1. Receive authentication request      │
    │ 2. Query user from DS-IDRepo            │
    │    ↓                                    │
    │    Connect to: ds-idrepo-0.ds-idrepo-service:1636 (LDAPS)
    │    Pod IP: 10.0.1.110                   │
    │    ↓                                    │
    │    LDAP Search: uid=user@example.com    │
    │    ↓                                    │
    │    DS-IDRepo reads from disk (Azure Disk)
    │    ↓                                    │
    │    Returns: User DN, password hash      │
    │                                         │
    │ 3. Validate password                    │
    │    Compare submitted password with hash │
    │    Result: SUCCESS                      │
    │                                         │
    │ 4. Create session token                 │
    │    ↓                                    │
    │    Connect to: ds-cts-0.ds-cts-service:1636 (LDAPS)
    │    Pod IP: 10.0.1.120                   │
    │    ↓                                    │
    │    LDAP Add: Session token entry        │
    │    ↓                                    │
    │    DS-CTS writes to disk (Azure Disk)   │
    │    ↓                                    │
    │    Returns: SUCCESS                     │
    │                                         │
    │ 5. Generate JWT token                   │
    │    Token: eyJhbGc...                    │
    └─────────────────────────────────────────┘
        ↓

STEP 14: AM Returns Token
  AM → NGINX → Azure LB → Browser
  Response: { "tokenId": "eyJhbGc...", "successUrl": "/enduser" }
        ↓

STEP 15: Browser Redirects
  Browser → https://identity-platform.yourdomain.com/enduser
  Headers: Cookie: iPlanetDirectoryPro=eyJhbGc...
        ↓

STEP 16: Route to End User UI
  Azure LB → NGINX Ingress
  Path: /enduser → end-user-ui-service
        ↓

STEP 17: End User UI Service
  end-user-ui-service → end-user-ui-xxx pod (10.0.1.80)
        ↓

STEP 18: End User UI Calls IDM
  End User UI Pod:
    • Serves UI (React/Vue app)
    • JavaScript calls: /openidm/managed/user/[userId]
        ↓

STEP 19: Route to IDM
  NGINX → idm-service → idm-xxx pod (10.0.1.60)
        ↓

STEP 20: IDM Queries DS-IDRepo
  IDM Pod:
    • Validates session with AM
    • Queries: ds-idrepo-0.ds-idrepo-service:1636
    • LDAP Search: Get user profile
    • Returns: { "givenName": "John", "sn": "Doe", ... }
        ↓

STEP 21: User Profile Displayed
  IDM → End User UI → Browser
  User sees dashboard with profile information
```

## 🔒 Network Security

### Network Security Groups (NSGs)

```
NSG: aks-subnet-nsg (Applied to aks-subnet)

Inbound Rules:
┌─────────┬────────────┬──────────┬─────────┬──────────┐
│ Priority│ Name       │ Source   │ Port    │ Action   │
├─────────┼────────────┼──────────┼─────────┼──────────┤
│ 100     │ AllowHTTPS │ Internet │ 443     │ Allow    │
│ 110     │ AllowHTTP  │ Internet │ 80      │ Allow    │
│ 200     │ AllowVNet  │ VNet     │ *       │ Allow    │
│ 300     │ AllowLB    │ AzureLB  │ *       │ Allow    │
│ 65000   │ DenyAll    │ *        │ *       │ Deny     │
└─────────┴────────────┴──────────┴─────────┴──────────┘

Outbound Rules:
┌─────────┬────────────┬──────────┬─────────┬──────────┐
│ Priority│ Name       │ Dest     │ Port    │ Action   │
├─────────┼────────────┼──────────┼─────────┼──────────┤
│ 100     │ AllowVNet  │ VNet     │ *       │ Allow    │
│ 110     │ AllowInternet│ Internet│ 443,80 │ Allow    │
│ 120     │ AllowAzure │ AzureCloud│ *      │ Allow    │
│ 65000   │ DenyAll    │ *        │ *       │ Deny     │
└─────────┴────────────┴──────────┴─────────┴──────────┘
```

### Network Policies (Pod-to-Pod)

```
Network Policy: allow-am-to-ds
  podSelector: app=am
  egress:
    - to:
      - podSelector: app=ds-idrepo
      - podSelector: app=ds-cts
      ports:
        - protocol: TCP
          port: 1636  # LDAPS
        - protocol: TCP
          port: 1389  # LDAP

Network Policy: allow-idm-to-ds
  podSelector: app=idm
  egress:
    - to:
      - podSelector: app=ds-idrepo
      ports:
        - protocol: TCP
          port: 1636

Network Policy: deny-ui-to-ds
  podSelector: app in (admin-ui, end-user-ui, login-ui)
  egress:
    - to:
      - podSelector: app notin (ds-idrepo, ds-cts)
  # UIs cannot directly access databases
```

## 🌐 Azure CNI vs Kubenet

**This deployment uses Azure CNI:**

```
Azure CNI (Used in this architecture):
┌────────────────────────────────────────┐
│  VNet: 10.0.0.0/16                     │
│  ├─ Subnet: 10.0.1.0/24                │
│     ├─ Node 1: 10.0.1.4                │
│     │  ├─ Pod 1: 10.0.1.50             │
│     │  ├─ Pod 2: 10.0.1.51             │
│     │  └─ Pod 3: 10.0.1.52             │
│     ├─ Node 2: 10.0.1.5                │
│     │  ├─ Pod 4: 10.0.1.60             │
│     │  └─ Pod 5: 10.0.1.61             │
└────────────────────────────────────────┘

Advantages:
✓ Pods get IPs from VNet (direct connectivity)
✓ No NAT required
✓ Better performance
✓ Simpler network policies
✓ Integration with Azure services

Disadvantages:
✗ Consumes more VNet IP addresses
✗ Requires larger subnet
```

## 📊 Network Traffic Patterns

```
External Traffic (from Internet):
  Internet → Azure LB → NGINX Ingress → Services → Pods

Internal Traffic (pod-to-pod):
  AM Pod → DS-IDRepo Pod (direct, no service)
  IDM Pod → DS-IDRepo Pod (direct, no service)
  UI Pods → AM/IDM Services → AM/IDM Pods

Egress Traffic (to Internet):
  Pods → NAT Gateway / Azure Firewall → Internet
  Examples:
    • Pulling images from Docker Hub
    • Calling external APIs
    • Downloading updates
```
