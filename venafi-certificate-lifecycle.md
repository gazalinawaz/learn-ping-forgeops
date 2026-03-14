# Venafi Certificate Lifecycle Management
## ForgeRock Identity Platform on AKS

## 🎯 Overview

This document details the complete certificate lifecycle management for ForgeRock Identity Platform using Venafi Trust Protection Platform integrated with cert-manager on AKS.

---

## 1. Venafi Integration Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    VENAFI CERTIFICATE MANAGEMENT FLOW                            │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  LAYER 1: VENAFI TRUST PROTECTION PLATFORM (TPP)                                │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │  Venafi TPP Server                                                        │ │
│  │  URL: https://venafi.company.com                                          │ │
│  │                                                                            │ │
│  │  ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │  │  Certificate Authority Integration                                  │  │ │
│  │  │  ├─ DigiCert (Public CA)                                            │  │ │
│  │  │  ├─ Entrust (Public CA)                                             │  │ │
│  │  │  ├─ Let's Encrypt (Public CA - Free)                                │  │ │
│  │  │  └─ Microsoft ADCS (Internal CA)                                    │  │ │
│  │  └─────────────────────────────────────────────────────────────────────┘  │ │
│  │                                                                            │ │
│  │  ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │  │  Policy Zones (Certificate Policies)                                │  │ │
│  │  │                                                                      │  │ │
│  │  │  Zone: AKS\ForgeRock\Production                                     │  │ │
│  │  │  ├─ Certificate Validity: 90 days                                   │  │ │
│  │  │  ├─ Key Algorithm: RSA 2048 or ECDSA P-256                          │  │ │
│  │  │  ├─ Allowed SANs: *.yourdomain.com, *.identity.yourdomain.com       │  │ │
│  │  │  ├─ Auto-renewal: Enabled (30 days before expiry)                   │  │ │
│  │  │  ├─ Approval Workflow: Auto-approve for AKS                         │  │ │
│  │  │  └─ CA: DigiCert                                                    │  │ │
│  │  │                                                                      │  │ │
│  │  │  Zone: AKS\ForgeRock\Internal                                       │  │ │
│  │  │  ├─ Certificate Validity: 365 days                                  │  │ │
│  │  │  ├─ Key Algorithm: RSA 2048                                         │  │ │
│  │  │  ├─ Allowed SANs: *.ds, *.ds-idrepo, *.ds-cts                       │  │ │
│  │  │  ├─ Auto-renewal: Enabled (60 days before expiry)                   │  │ │
│  │  │  ├─ Approval Workflow: Auto-approve                                 │  │ │
│  │  │  └─ CA: Microsoft ADCS (Internal)                                   │  │ │
│  │  └─────────────────────────────────────────────────────────────────────┘  │ │
│  │                                                                            │ │
│  │  ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │  │  Certificate Inventory & Monitoring                                 │  │ │
│  │  │  ├─ All issued certificates tracked                                 │  │ │
│  │  │  ├─ Expiry monitoring (alerts 30/15/7 days before)                  │  │ │
│  │  │  ├─ Compliance reporting                                            │  │ │
│  │  │  ├─ Certificate usage analytics                                     │  │ │
│  │  │  └─ Revocation management                                           │  │ │
│  │  └─────────────────────────────────────────────────────────────────────┘  │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
│                                     ↓ REST API                                  │
│  LAYER 2: AKS CLUSTER - CERT-MANAGER                                            │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │  Namespace: cert-manager                                                  │ │
│  │                                                                            │ │
│  │  ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │  │  Venafi Credentials Secret                                          │  │ │
│  │  │  Name: venafi-tpp-credentials                                       │  │ │
│  │  │                                                                      │  │ │
│  │  │  Data (from Azure Key Vault via CSI):                               │  │ │
│  │  │    access-token: <venafi-api-token>                                 │  │ │
│  │  │    # OR username/password authentication                            │  │ │
│  │  │    # username: <venafi-username>                                    │  │ │
│  │  │    # password: <venafi-password>                                    │  │ │
│  │  └─────────────────────────────────────────────────────────────────────┘  │ │
│  │                                                                            │ │
│  │  ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │  │  ClusterIssuer: venafi-tpp-production                               │  │ │
│  │  │                                                                      │  │ │
│  │  │  spec:                                                               │  │ │
│  │  │    venafi:                                                           │  │ │
│  │  │      zone: "AKS\\ForgeRock\\Production"                             │  │ │
│  │  │      tpp:                                                            │  │ │
│  │  │        url: https://venafi.company.com/vedsdk                        │  │ │
│  │  │        credentialsRef:                                               │  │ │
│  │  │          name: venafi-tpp-credentials                                │  │ │
│  │  │        caBundle: <base64-venafi-server-ca>                           │  │ │
│  │  └─────────────────────────────────────────────────────────────────────┘  │ │
│  │                                                                            │ │
│  │  ┌─────────────────────────────────────────────────────────────────────┐  │ │
│  │  │  ClusterIssuer: venafi-tpp-internal                                 │  │ │
│  │  │                                                                      │  │ │
│  │  │  spec:                                                               │  │ │
│  │  │    venafi:                                                           │  │ │
│  │  │      zone: "AKS\\ForgeRock\\Internal"                               │  │ │
│  │  │      tpp:                                                            │  │ │
│  │  │        url: https://venafi.company.com/vedsdk                        │  │ │
│  │  │        credentialsRef:                                               │  │ │
│  │  │          name: venafi-tpp-credentials                                │  │ │
│  │  └─────────────────────────────────────────────────────────────────────┘  │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
│                                     ↓                                           │
│  LAYER 3: CERTIFICATE RESOURCES                                                 │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │  Namespace: forgerock-prod                                                │ │
│  │                                                                            │ │
│  │  Certificate: identity-platform-tls (Public-facing Ingress)               │ │
│  │  Certificate: ds-ldaps-tls (Internal DS LDAPS)                            │ │
│  │  Certificate: am-internal-tls (Internal AM communication)                 │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
│                                     ↓                                           │
│  LAYER 4: KUBERNETES SECRETS                                                    │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │  Auto-created by cert-manager                                             │ │
│  │  Type: kubernetes.io/tls                                                  │ │
│  │  Data: tls.crt, tls.key, ca.crt                                           │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
│                                     ↓                                           │
│  LAYER 5: CONSUMPTION                                                           │
│  ┌───────────────────────────────────────────────────────────────────────────┐ │
│  │  • Istio Gateway (references secret for TLS termination)                  │ │
│  │  • DS Pods (mount secret for LDAPS)                                       │ │
│  │  • Truststore (Secret Agent imports certificates)                         │ │
│  └───────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Certificate Definitions

### **2.1 Public-Facing Ingress Certificate**

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: identity-platform-tls
  namespace: forgerock-prod
spec:
  # Kubernetes Secret to store certificate
  secretName: identity-platform-tls
  
  # Certificate validity
  duration: 2160h  # 90 days
  renewBefore: 720h  # Renew 30 days before expiry
  
  # Issuer reference
  issuerRef:
    name: venafi-tpp-production
    kind: ClusterIssuer
    group: cert-manager.io
  
  # Certificate subject
  commonName: identity.yourdomain.com
  
  # Subject Alternative Names (SANs)
  dnsNames:
    - identity.yourdomain.com
    - "*.identity.yourdomain.com"
    - am.identity.yourdomain.com
    - idm.identity.yourdomain.com
    - ig.identity.yourdomain.com
    - admin.identity.yourdomain.com
    - login.identity.yourdomain.com
  
  # Key configuration
  privateKey:
    algorithm: RSA
    size: 2048
    rotationPolicy: Always  # Generate new key on renewal
  
  # Certificate usages
  usages:
    - digital signature
    - key encipherment
    - server auth
  
  # Additional metadata
  subject:
    organizations:
      - "YourCompany"
    organizationalUnits:
      - "Identity Platform"
    countries:
      - "US"
    localities:
      - "New York"
```

### **2.2 Internal DS LDAPS Certificate**

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: ds-ldaps-tls
  namespace: forgerock-prod
spec:
  secretName: ds-ssl-keypair
  
  duration: 8760h  # 365 days (internal cert, longer validity)
  renewBefore: 1440h  # Renew 60 days before expiry
  
  issuerRef:
    name: venafi-tpp-internal
    kind: ClusterIssuer
  
  commonName: ds
  
  # SANs for StatefulSet pods
  dnsNames:
    # Wildcard for all DS services
    - "*.ds"
    - "*.ds-idrepo"
    - "*.ds-cts"
    
    # Specific pod DNS names (StatefulSet)
    - "ds-idrepo-0.ds-idrepo.forgerock-prod.svc.cluster.local"
    - "ds-idrepo-1.ds-idrepo.forgerock-prod.svc.cluster.local"
    - "ds-idrepo-2.ds-idrepo.forgerock-prod.svc.cluster.local"
    - "ds-cts-0.ds-cts.forgerock-prod.svc.cluster.local"
    - "ds-cts-1.ds-cts.forgerock-prod.svc.cluster.local"
    - "ds-cts-2.ds-cts.forgerock-prod.svc.cluster.local"
    
    # Headless service DNS names
    - "ds-idrepo.forgerock-prod.svc.cluster.local"
    - "ds-cts.forgerock-prod.svc.cluster.local"
  
  privateKey:
    algorithm: ECDSA
    size: 256  # ECDSA P-256 (faster than RSA for internal use)
  
  usages:
    - digital signature
    - key encipherment
    - server auth
    - client auth  # For mutual TLS between DS instances
```

---

## 3. Certificate Renewal Process

### **3.1 Automated Renewal Timeline**

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    CERTIFICATE RENEWAL TIMELINE (90-day cert)                    │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  DAY 0: Certificate Issued                                                      │
│  ├─ Issued: 2026-03-14 00:00:00 UTC                                             │
│  ├─ Expires: 2026-06-12 00:00:00 UTC (90 days)                                  │
│  ├─ Renew Before: 2026-05-13 00:00:00 UTC (30 days before expiry)               │
│  └─ Status: Ready=True, Reason=Ready                                            │
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │  DAY 1-59: Monitoring Phase                                              │  │
│  │                                                                           │  │
│  │  cert-manager checks every hour:                                         │  │
│  │  ├─ kubectl get certificate identity-platform-tls -n forgerock-prod      │  │
│  │  ├─ Status: Ready=True                                                   │  │
│  │  ├─ Not Before: 2026-03-14                                               │  │
│  │  ├─ Not After: 2026-06-12                                                │  │
│  │  └─ Renewal Time: 2026-05-13 (not yet reached)                           │  │
│  │                                                                           │  │
│  │  Venafi TPP monitoring:                                                  │  │
│  │  ├─ Day 60 alert: "Certificate expires in 30 days"                       │  │
│  │  ├─ Day 75 alert: "Certificate expires in 15 days"                       │  │
│  │  └─ Day 83 alert: "Certificate expires in 7 days"                        │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                     ↓                                            │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │  DAY 60: Renewal Triggered (2026-05-13)                                  │  │
│  │                                                                           │  │
│  │  00:00:00 - cert-manager detects renewal needed                          │  │
│  │    └─ Certificate status: Ready=False, Reason=Renewing                   │  │
│  │                                                                           │  │
│  │  00:00:01 - Create CertificateRequest                                    │  │
│  │    ├─ Generate new RSA 2048 private key                                  │  │
│  │    ├─ Create CSR with same SANs                                          │  │
│  │    └─ CertificateRequest: identity-platform-tls-xxxxx                    │  │
│  │                                                                           │  │
│  │  00:00:02 - Venafi Issuer processes request                              │  │
│  │    ├─ Authenticate to Venafi TPP using access token                      │  │
│  │    ├─ Submit CSR to zone: AKS\ForgeRock\Production                       │  │
│  │    └─ Request ID: REQ-2026-05-13-001                                     │  │
│  │                                                                           │  │
│  │  00:00:05 - Venafi validates CSR                                         │  │
│  │    ├─ Check: Key size = RSA 2048 ✓                                       │  │
│  │    ├─ Check: SANs match allowed patterns ✓                               │  │
│  │    ├─ Check: Validity = 90 days ✓                                        │  │
│  │    ├─ Check: Policy compliance ✓                                         │  │
│  │    └─ Approval: Auto-approved (policy allows)                            │  │
│  │                                                                           │  │
│  │  00:00:10 - Venafi forwards to CA (DigiCert)                             │  │
│  │    ├─ CA Order ID: DG-2026-05-13-ABC123                                  │  │
│  │    └─ Domain validation: Skipped (pre-validated)                         │  │
│  │                                                                           │  │
│  │  00:00:30 - DigiCert issues certificate                                  │  │
│  │    ├─ Serial Number: 0A:1B:2C:3D:4E:5F:6A:7B                             │  │
│  │    ├─ Signature Algorithm: SHA256-RSA                                    │  │
│  │    ├─ Issued: 2026-05-13 00:00:30 UTC                                    │  │
│  │    ├─ Expires: 2026-08-11 00:00:30 UTC (90 days)                         │  │
│  │    └─ Certificate chain included                                         │  │
│  │                                                                           │  │
│  │  00:00:35 - Venafi receives certificate                                  │  │
│  │    ├─ Log in Venafi inventory                                            │  │
│  │    ├─ Update certificate metadata                                        │  │
│  │    └─ Return to cert-manager                                             │  │
│  │                                                                           │  │
│  │  00:00:40 - cert-manager updates Kubernetes Secret                       │  │
│  │    ├─ Secret: identity-platform-tls                                      │  │
│  │    ├─ Update tls.crt (new certificate)                                   │  │
│  │    ├─ Update tls.key (new private key)                                   │  │
│  │    ├─ Update ca.crt (CA certificate chain)                               │  │
│  │    └─ Add annotation: cert-manager.io/certificate-name                   │  │
│  │                                                                           │  │
│  │  00:00:41 - Istio detects secret change                                  │  │
│  │    ├─ Istio watches Secret via Kubernetes API                            │  │
│  │    ├─ Secret resourceVersion changed                                     │  │
│  │    ├─ Trigger Envoy SDS (Secret Discovery Service)                       │  │
│  │    └─ Envoy hot-reloads TLS certificate                                  │  │
│  │                                                                           │  │
│  │  00:00:42 - New certificate active                                       │  │
│  │    ├─ New HTTPS connections use new certificate                          │  │
│  │    ├─ Existing connections continue with old certificate                 │  │
│  │    ├─ No pod restarts required                                           │  │
│  │    ├─ No service interruption                                            │  │
│  │    └─ Total downtime: 0 seconds                                          │  │
│  │                                                                           │  │
│  │  00:01:00 - Certificate status updated                                   │  │
│  │    ├─ Status: Ready=True, Reason=Ready                                   │  │
│  │    ├─ Not Before: 2026-05-13                                             │  │
│  │    ├─ Not After: 2026-08-11                                              │  │
│  │    └─ Next Renewal: 2026-07-12 (30 days before new expiry)               │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                     ↓                                            │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │  DAY 60+: Post-Renewal                                                   │  │
│  │                                                                           │  │
│  │  Optional: Sync to Azure Key Vault                                       │  │
│  │  ├─ CronJob: sync-certs-to-keyvault runs every 30 minutes                │  │
│  │  ├─ Detects new certificate version in K8s Secret                        │  │
│  │  ├─ Upload to Key Vault as Certificate object                            │  │
│  │  ├─ Key Vault certificate version: v2                                    │  │
│  │  └─ Tags: issuer=venafi, expiry=2026-08-11, serial=0A1B2C...             │  │
│  │                                                                           │  │
│  │  Verification:                                                           │  │
│  │  $ kubectl get certificate -n forgerock-prod                             │  │
│  │  NAME                     READY   SECRET                   AGE           │  │
│  │  identity-platform-tls    True    identity-platform-tls   60d           │  │
│  │                                                                           │  │
│  │  $ kubectl describe certificate identity-platform-tls -n forgerock-prod  │  │
│  │  Status:                                                                 │  │
│  │    Conditions:                                                           │  │
│  │      Type:    Ready                                                      │  │
│  │      Status:  True                                                       │  │
│  │      Reason:  Ready                                                      │  │
│  │    Not After:  2026-08-11T00:00:30Z                                      │  │
│  │    Not Before: 2026-05-13T00:00:30Z                                      │  │
│  │    Renewal Time: 2026-07-12T00:00:30Z                                    │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Istio Gateway TLS Configuration

### **4.1 Gateway Resource with Venafi Certificate**

```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: forgerock-gateway
  namespace: forgerock-prod
spec:
  selector:
    istio: ingressgateway
  servers:
    # HTTPS server with Venafi certificate
    - port:
        number: 443
        name: https
        protocol: HTTPS
      tls:
        mode: SIMPLE
        credentialName: identity-platform-tls  # References K8s Secret from cert-manager
      hosts:
        - "*.identity.yourdomain.com"
    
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

### **4.2 How Istio Consumes Certificates**

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    ISTIO CERTIFICATE CONSUMPTION                                 │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  1. Gateway resource references Secret                                          │
│     spec.servers[].tls.credentialName: identity-platform-tls                    │
│                                                                                  │
│  2. Istio Control Plane (istiod) watches Secret                                 │
│     ├─ Kubernetes API watch on Secret: identity-platform-tls                    │
│     └─ Namespace: forgerock-prod                                                │
│                                                                                  │
│  3. istiod pushes certificate to Envoy via SDS                                  │
│     ├─ Secret Discovery Service (SDS)                                           │
│     ├─ gRPC stream to Istio Ingress Gateway pods                                │
│     └─ Certificate data: tls.crt, tls.key, ca.crt                               │
│                                                                                  │
│  4. Envoy (in Istio Ingress Gateway) receives certificate                       │
│     ├─ Store in memory (not on disk)                                            │
│     ├─ Configure TLS listener on port 443                                       │
│     └─ Ready to serve HTTPS traffic                                             │
│                                                                                  │
│  5. When Secret is updated (renewal):                                           │
│     ├─ istiod detects Secret change (resourceVersion)                           │
│     ├─ Push new certificate to Envoy via SDS                                    │
│     ├─ Envoy hot-reloads certificate (no restart)                               │
│     ├─ New connections use new certificate                                      │
│     └─ Old connections drain gracefully                                         │
│                                                                                  │
│  Benefits:                                                                      │
│  • Zero downtime certificate renewal                                            │
│  • No pod restarts required                                                     │
│  • Automatic certificate rotation                                               │
│  • Centralized certificate management                                           │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. DS LDAPS Certificate Configuration

### **5.1 DS StatefulSet with Venafi Certificate**

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: ds-idrepo
  namespace: forgerock-prod
spec:
  serviceName: ds-idrepo
  replicas: 3
  template:
    spec:
      volumes:
        # DS SSL certificate from Venafi
        - name: ds-ssl-keypair
          secret:
            secretName: ds-ssl-keypair  # Created by cert-manager
            items:
              - key: tls.crt
                path: tls.crt
              - key: tls.key
                path: tls.key
              - key: ca.crt
                path: ca.crt
        
        # Truststore (includes Venafi CA)
        - name: truststore
          secret:
            secretName: truststore-pem
      
      containers:
        - name: ds
          image: us-docker.pkg.dev/forgeops-public/images/ds-idrepo:7.5.0
          
          volumeMounts:
            - name: ds-ssl-keypair
              mountPath: /var/run/secrets/ds-ssl
              readOnly: true
            
            - name: truststore
              mountPath: /var/run/secrets/truststore
              readOnly: true
          
          env:
            # Enable LDAPS
            - name: DS_ENABLE_LDAPS
              value: "true"
            
            # Certificate paths
            - name: DS_SSL_CERT_FILE
              value: /var/run/secrets/ds-ssl/tls.crt
            
            - name: DS_SSL_KEY_FILE
              value: /var/run/secrets/ds-ssl/tls.key
            
            # Truststore path
            - name: DS_TRUSTSTORE_FILE
              value: /var/run/secrets/truststore/cacerts
          
          ports:
            - name: ldap
              containerPort: 1389
            - name: ldaps
              containerPort: 1636
            - name: admin
              containerPort: 4444
            - name: replication
              containerPort: 8989
```

### **5.2 DS Certificate Renewal**

```
DS LDAPS CERTIFICATE RENEWAL PROCESS:

1. cert-manager renews ds-ldaps-tls certificate (60 days before expiry)
2. Kubernetes Secret ds-ssl-keypair updated
3. DS pods detect secret change via volume mount
4. DS automatically reloads certificate (no restart needed)
   OR
5. If DS doesn't support hot-reload, rolling restart:
   $ kubectl rollout restart statefulset/ds-idrepo -n forgerock-prod
   $ kubectl rollout restart statefulset/ds-cts -n forgerock-prod
   
   Rolling restart ensures:
   • One pod at a time
   • Quorum maintained (2/3 pods always running)
   • No data loss
   • Minimal service interruption

Note: ForgeRock DS 7.x supports certificate hot-reload via admin API
```

---

## 6. Truststore Management

### **6.1 Importing Venafi CA into Truststore**

```yaml
apiVersion: secret-agent.secrets.forgerock.io/v1alpha1
kind: SecretAgentConfiguration
metadata:
  name: forgerock-sac
  namespace: forgerock-prod
spec:
  appConfig:
    createKubernetesObjects: true
    secretsManager: Azure
    azureVaultName: kv-forgerock-prod
  
  secrets:
    # Truststore with Venafi CA
    - name: truststore-pem
      keys:
        - name: cacerts
          type: truststore
          spec:
            pemFormat: true
            truststoreImportPaths:
              # Platform CA (generated by Secret Agent)
              - "platform-ca/ca"
              
              # Venafi root CA (manually created secret)
              - "venafi-root-ca/ca"
              
              # Venafi intermediate CA (manually created secret)
              - "venafi-intermediate-ca/ca"
              
              # DS SSL CA (from cert-manager)
              - "ds-ssl-keypair/ca"
    
    # JKS truststore (for Java applications)
    - name: truststore
      keys:
        - name: cacerts
          type: truststore
          spec:
            pemFormat: false
            truststoreImportPaths:
              - "platform-ca/ca"
              - "venafi-root-ca/ca"
              - "venafi-intermediate-ca/ca"
              - "ds-ssl-keypair/ca"
```

### **6.2 Creating Venafi CA Secret**

```bash
# Download Venafi root CA certificate
curl -o venafi-root-ca.pem https://venafi.company.com/ca/root-ca.pem

# Create Kubernetes Secret
kubectl create secret generic venafi-root-ca \
  --from-file=ca.pem=venafi-root-ca.pem \
  -n forgerock-prod

# Verify
kubectl get secret venafi-root-ca -n forgerock-prod -o yaml
```

---

## 7. Monitoring and Alerting

### **7.1 Certificate Expiry Monitoring**

```yaml
# Prometheus alert for certificate expiry
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: certificate-expiry-alerts
  namespace: forgerock-prod
spec:
  groups:
    - name: certificates
      interval: 1h
      rules:
        # Alert 30 days before expiry
        - alert: CertificateExpiringSoon
          expr: |
            certmanager_certificate_expiration_timestamp_seconds - time() < 30 * 24 * 3600
          for: 1h
          labels:
            severity: warning
          annotations:
            summary: "Certificate {{ $labels.name }} expiring soon"
            description: "Certificate {{ $labels.name }} in namespace {{ $labels.namespace }} expires in {{ $value | humanizeDuration }}"
        
        # Alert 15 days before expiry
        - alert: CertificateExpiringCritical
          expr: |
            certmanager_certificate_expiration_timestamp_seconds - time() < 15 * 24 * 3600
          for: 1h
          labels:
            severity: critical
          annotations:
            summary: "Certificate {{ $labels.name }} expiring critically soon"
            description: "Certificate {{ $labels.name }} in namespace {{ $labels.namespace }} expires in {{ $value | humanizeDuration }}"
        
        # Alert if certificate renewal fails
        - alert: CertificateRenewalFailed
          expr: |
            certmanager_certificate_ready_status{condition="False"} == 1
          for: 1h
          labels:
            severity: critical
          annotations:
            summary: "Certificate {{ $labels.name }} renewal failed"
            description: "Certificate {{ $labels.name }} in namespace {{ $labels.namespace }} is not ready. Check cert-manager logs."
```

### **7.2 Venafi Monitoring Dashboard**

```
Venafi TPP Dashboard Metrics:

1. Certificate Inventory
   ├─ Total certificates: 15
   ├─ Expiring in 30 days: 2
   ├─ Expiring in 15 days: 0
   └─ Expired: 0

2. Certificate Issuance
   ├─ Issued today: 3
   ├─ Issued this week: 12
   ├─ Issued this month: 45
   └─ Average issuance time: 30 seconds

3. Policy Compliance
   ├─ Compliant: 100%
   ├─ Non-compliant: 0%
   └─ Pending approval: 0

4. Certificate Authorities
   ├─ DigiCert: 10 certificates
   ├─ Microsoft ADCS: 5 certificates
   └─ Let's Encrypt: 0 certificates

5. Alerts
   ├─ Active alerts: 0
   ├─ Resolved today: 2
   └─ Escalated: 0
```

---

## 8. Troubleshooting

### **8.1 Certificate Not Renewing**

```bash
# Check Certificate status
kubectl describe certificate identity-platform-tls -n forgerock-prod

# Check CertificateRequest
kubectl get certificaterequest -n forgerock-prod
kubectl describe certificaterequest <name> -n forgerock-prod

# Check cert-manager logs
kubectl logs -n cert-manager deployment/cert-manager -f

# Check Venafi connectivity
kubectl exec -n cert-manager deployment/cert-manager -- \
  curl -v https://venafi.company.com/vedsdk

# Manual renewal trigger
kubectl delete certificaterequest <name> -n forgerock-prod
# cert-manager will create a new CertificateRequest
```

### **8.2 Istio Not Picking Up New Certificate**

```bash
# Check if Secret was updated
kubectl get secret identity-platform-tls -n forgerock-prod -o yaml

# Check Istio Ingress Gateway logs
kubectl logs -n istio-system deployment/istio-ingressgateway -f

# Force Istio to reload
kubectl rollout restart deployment/istio-ingressgateway -n istio-system

# Verify certificate in use
openssl s_client -connect identity.yourdomain.com:443 -servername identity.yourdomain.com < /dev/null | openssl x509 -noout -dates
```

---

## 9. Best Practices

1. **Use separate issuers for public and internal certificates**
   - Public: DigiCert/Entrust (trusted by browsers)
   - Internal: Microsoft ADCS (cost-effective for internal services)

2. **Set appropriate renewal windows**
   - Public certs: Renew 30 days before expiry
   - Internal certs: Renew 60 days before expiry

3. **Monitor certificate expiry**
   - Prometheus alerts at 30, 15, 7 days
   - Venafi dashboard daily review

4. **Test renewals in staging**
   - Verify automated renewal works
   - Test Istio hot-reload

5. **Backup certificates to Key Vault**
   - Disaster recovery
   - Cross-cluster sharing

6. **Use Istio for zero-downtime renewals**
   - No pod restarts needed
   - Envoy hot-reloads certificates

7. **Document certificate inventory**
   - Track all certificates
   - Know what's issued where

8. **Rotate private keys on renewal**
   - `privateKey.rotationPolicy: Always`
   - Better security posture

9. **Use short-lived certificates**
   - 90 days for public (industry standard)
   - 365 days for internal (balance security/ops)

10. **Automate everything**
    - No manual certificate management
    - Venafi + cert-manager handles it all
