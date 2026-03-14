# ForgeRock Secret Management Architecture
## Azure Key Vault + Venafi + Secret Agent Integration

## 🎯 Overview

This document details the complete secret management strategy for ForgeRock Identity Platform on AKS, including:
- **Where secrets are stored** (Azure Key Vault as source of truth)
- **How secrets are accessed** (CSI Driver + Secret Agent)
- **How secrets are rotated** (Automated and manual processes)
- **Certificate lifecycle** (Venafi integration)

---

## 1. Secret Taxonomy

### **ForgeRock Secret Categories**

Based on the Helm templates analysis:

```
FORGEROCK SECRETS BREAKDOWN:

1. PLATFORM SECRETS
   ├─ platform-ca (Root CA certificate)
   ├─ truststore-pem (Java truststore - PEM format)
   └─ truststore (Java truststore - JKS format)

2. DIRECTORY SERVER (DS) SECRETS
   ├─ ds-passwords
   │  ├─ dirmanager.pw (Directory Manager password)
   │  └─ monitor.pw (Monitor user password)
   ├─ ds (Keystore and certificates)
   │  ├─ ssl-key-pair (LDAPS certificate)
   │  ├─ master-key-pair (Replication key)
   │  ├─ keystore.pin (Keystore password)
   │  └─ keystore (PKCS12 keystore)
   └─ ds-env-secrets
      ├─ AM_STORES_APPLICATION_PASSWORD
      ├─ AM_STORES_CTS_PASSWORD
      └─ AM_STORES_USER_PASSWORD

3. ACCESS MANAGER (AM) SECRETS
   ├─ am-passwords
   │  ├─ .keypass (Keystore key password)
   │  ├─ .storepass (Keystore store password)
   │  └─ username (Admin username: amadmin)
   ├─ am-env-secrets
   │  ├─ AM_AUTHENTICATION_SHARED_SECRET
   │  ├─ AM_ENCRYPTION_KEY
   │  ├─ AM_OIDC_CLIENT_SUBJECT_IDENTIFIER_HASH_SALT
   │  ├─ AM_PASSWORDS_AMADMIN_CLEAR
   │  ├─ AM_SELFSERVICE_LEGACY_CONFIRMATION_EMAIL_LINK_SIGNING_KEY
   │  ├─ AM_SESSION_STATELESS_ENCRYPTION_KEY
   │  └─ AM_SESSION_STATELESS_SIGNING_KEY
   └─ am-keystore
      └─ keystore.jceks (JCEKS with multiple key aliases)

4. IDENTITY MANAGER (IDM) SECRETS
   ├─ idm-env-secrets
   │  ├─ OPENIDM_ADMIN_PASSWORD
   │  └─ OPENIDM_KEYSTORE_PASSWORD
   └─ idm
      ├─ truststore (Java truststore)
      └─ keystore.jceks (JCEKS keystore)

5. AMSTER SECRETS
   ├─ amster-env-secrets
   │  ├─ IDM_PROVISIONING_CLIENT_SECRET
   │  └─ IDM_RS_CLIENT_SECRET
   └─ amster
      ├─ id_rsa (SSH private key)
      └─ id_rsa.pub (SSH public key)

6. TLS/SSL CERTIFICATES
   ├─ identity-platform-tls (Ingress TLS from Venafi)
   └─ ds-ssl-keypair (DS LDAPS certificate from Venafi)
```

---

## 2. Secret Storage Strategy

### **WHERE SECRETS ARE STORED**

```
┌─────────────────────────────────────────────────────────────────┐
│              AZURE KEY VAULT (Source of Truth)                  │
│  Name: kv-forgerock-prod                                       │
│  Region: East US (with geo-replication to West US)             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SECRETS (Type: Secret)                                         │
│  ├─ ds-dirmanager-password                                      │
│  ├─ ds-monitor-password                                         │
│  ├─ am-keystore-password                                        │
│  ├─ am-storepass                                                │
│  ├─ am-encryption-key                                           │
│  ├─ am-session-encryption-key                                   │
│  ├─ am-session-signing-key                                      │
│  ├─ am-admin-password                                           │
│  ├─ idm-admin-password                                          │
│  ├─ idm-keystore-password                                       │
│  ├─ amster-idm-provisioning-secret                              │
│  ├─ amster-idm-rs-secret                                        │
│  └─ amster-ssh-private-key                                      │
│                                                                  │
│  CERTIFICATES (Type: Certificate - from Venafi)                 │
│  ├─ identity-platform-tls                                       │
│  │  ├─ Certificate                                              │
│  │  ├─ Private Key                                              │
│  │  └─ Certificate Chain                                        │
│  ├─ ds-ssl-cert                                                 │
│  └─ platform-ca-cert                                            │
│                                                                  │
│  KEYS (Type: Key - for encryption)                              │
│  ├─ am-jwt-signing-key (RSA 2048)                               │
│  └─ idm-encryption-key (AES 256)                                │
│                                                                  │
│  FEATURES ENABLED:                                              │
│  • Soft delete: 90 days retention                               │
│  • Purge protection: Enabled                                    │
│  • RBAC: Azure AD integration                                   │
│  • Private endpoint: No public access                           │
│  • Audit logging: All access logged to Log Analytics            │
│  • Versioning: Automatic (every update creates new version)     │
│  • Backup: Azure Backup enabled                                 │
│  • Geo-replication: Enabled                                     │
└─────────────────────────────────────────────────────────────────┘
```

### **Secret Storage Decision Matrix**

| Secret Type | Primary Storage | Secondary Storage | Managed By | Rotation |
|-------------|-----------------|-------------------|------------|----------|
| **Passwords** | Azure Key Vault | K8s Secrets (synced) | Manual/Secret Agent | CSI sync on pod restart |
| **Encryption Keys** | Azure Key Vault | K8s Secrets (synced) | Manual/Secret Agent | Versioned, blue-green deploy |
| **TLS Certificates** | Azure Key Vault | K8s Secrets (cert-manager) | Venafi + cert-manager | Automated (30 days before expiry) |
| **Keystores (JCEKS/PKCS12)** | Azure Key Vault (backup) | K8s Secrets | Secret Agent | Generated once, backed up |
| **Truststores** | K8s Secrets | Azure Key Vault (backup) | Secret Agent | Regenerated when CA changes |
| **SSH Keys** | Azure Key Vault | K8s Secrets (synced) | Manual | Manual rotation |
| **Platform CA** | K8s Secret | Azure Key Vault (backup) | Secret Agent | Long-lived (10 years) |

---

## 3. Secret Access Architecture

### **How Pods Access Secrets**

```
┌─────────────────────────────────────────────────────────────────┐
│  METHOD 1: CSI Secret Store Driver (Recommended for Passwords)  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Azure Key Vault                                                │
│       ↓ (Managed Identity authentication)                       │
│  Secrets Store CSI Driver                                       │
│       ↓ (Mount as volume)                                       │
│  Pod filesystem: /var/run/secrets/azure/                        │
│                                                                  │
│  Example Pod Configuration:                                     │
│  volumes:                                                       │
│    - name: secrets-from-keyvault                                │
│      csi:                                                       │
│        driver: secrets-store.csi.k8s.io                         │
│        readOnly: true                                           │
│        volumeAttributes:                                        │
│          secretProviderClass: forgerock-secrets                 │
│                                                                  │
│  containers:                                                    │
│    - name: am                                                   │
│      volumeMounts:                                              │
│        - name: secrets-from-keyvault                            │
│          mountPath: /var/run/secrets/azure                      │
│          readOnly: true                                         │
│                                                                  │
│  Files available in pod:                                        │
│  /var/run/secrets/azure/dirmanager.pw                           │
│  /var/run/secrets/azure/.keypass                                │
│  /var/run/secrets/azure/am-admin-password                       │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  METHOD 2: Secret Agent (For Generated Secrets)                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Secret Agent Operator                                          │
│       ↓ (Generates complex secrets)                             │
│  Azure Key Vault (stores generated secrets)                     │
│       ↓ (Creates K8s Secret objects)                            │
│  Kubernetes Secrets                                             │
│       ↓ (Mounted as volume)                                     │
│  Pod filesystem: /var/run/secrets/am/                           │
│                                                                  │
│  Example: am-keystore secret                                    │
│  volumes:                                                       │
│    - name: am-keystore                                          │
│      secret:                                                    │
│        secretName: am-keystore                                  │
│                                                                  │
│  Files available in pod:                                        │
│  /var/run/secrets/am/keystore.jceks                             │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  METHOD 3: cert-manager (For TLS Certificates)                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Venafi TPP                                                     │
│       ↓ (Issues certificate)                                    │
│  cert-manager                                                   │
│       ↓ (Creates K8s Secret)                                    │
│  Kubernetes Secret: identity-platform-tls                       │
│       ↓ (Referenced by Istio Gateway)                           │
│  Istio Gateway (TLS termination)                                │
│                                                                  │
│  Certificate auto-renewed 30 days before expiry                 │
│  Zero downtime (Istio hot-reloads certificates)                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Secret Rotation Mechanisms

### **4.1 Password Rotation**

```
MANUAL PASSWORD ROTATION (Recommended for Production):

Step 1: Generate new password
  $ openssl rand -base64 32

Step 2: Update in Azure Key Vault
  $ az keyvault secret set \
      --vault-name kv-forgerock-prod \
      --name ds-dirmanager-password \
      --value "<new-password>"

Step 3: Trigger pod restart (CSI driver fetches new secret)
  $ kubectl rollout restart deployment/am -n forgerock-prod
  $ kubectl rollout restart statefulset/ds-idrepo -n forgerock-prod

Step 4: Update application configuration (if needed)
  # For DS: Use dsconfig to update password
  # For AM: Use amster to update password
  # For IDM: Update in IDM configuration

Frequency: Every 90 days (compliance requirement)
```

### **4.2 Encryption Key Rotation**

```
ENCRYPTION KEY ROTATION (Blue-Green Strategy):

Scenario: Rotate AM session encryption key

Step 1: Create new key version in Key Vault
  $ az keyvault secret set \
      --vault-name kv-forgerock-prod \
      --name am-session-encryption-key \
      --value "<new-key>"
  
  Result: Key Vault now has two versions:
    - Version 1 (old): abc123
    - Version 2 (new): def456

Step 2: Deploy new AM pods with new key
  # Update Helm values to use new key version
  # Deploy alongside existing pods (blue-green)
  
  $ helm upgrade identity-platform ./charts/identity-platform \
      --set am.replicaCount=6 \  # Double the replicas
      --set am.keyVersion=def456

Step 3: Gradually shift traffic
  # Use Istio VirtualService to shift traffic
  # 90% old pods, 10% new pods
  # Monitor for errors
  # Increase to 50/50, then 0/100

Step 4: Remove old pods
  $ kubectl scale deployment/am --replicas=3

Step 5: Deactivate old key version in Key Vault
  $ az keyvault secret set-attributes \
      --vault-name kv-forgerock-prod \
      --name am-session-encryption-key \
      --version abc123 \
      --enabled false

Frequency: Every 6 months or upon compromise
```

### **4.3 TLS Certificate Rotation (Automated)**

```
AUTOMATED TLS CERTIFICATE ROTATION (Venafi + cert-manager):

Process: Fully automated, zero downtime

Timeline:
  Day 0:   Certificate issued (90-day validity)
  Day 60:  cert-manager triggers renewal (30 days before expiry)
  Day 60:  New certificate requested from Venafi
  Day 60:  Venafi issues new certificate
  Day 60:  cert-manager updates K8s Secret
  Day 60:  Istio Gateway hot-reloads certificate
  Day 60:  Zero downtime, users unaffected

Monitoring:
  # Alert if certificate not renewed 15 days before expiry
  # Alert if certificate renewal fails

Manual intervention: Only if automated renewal fails
```

### **4.4 Keystore Rotation**

```
KEYSTORE ROTATION (Rare, Complex):

Scenario: Rotate AM keystore (contains multiple key aliases)

Complexity: HIGH (requires application downtime)
Frequency: Only when compromised or major version upgrade

Step 1: Generate new keystore using Secret Agent
  # Update SecretAgentConfiguration
  # Trigger regeneration

Step 2: Export AM configuration
  # Use amster to export current config

Step 3: Deploy new AM pods with new keystore
  # Blue-green deployment
  # Test thoroughly in staging first

Step 4: Import configuration to new AM
  # Use amster to import config
  # Update key aliases if needed

Step 5: Switch traffic to new AM
  # Use Istio for gradual traffic shift

Recommendation: Avoid keystore rotation in production
              Use key versioning within same keystore instead
```

---

## 5. Secret Agent Configuration

### **5.1 Secret Agent with Azure Key Vault Backend**

```yaml
apiVersion: secret-agent.secrets.forgerock.io/v1alpha1
kind: SecretAgentConfiguration
metadata:
  name: forgerock-sac
  namespace: forgerock-prod
spec:
  appConfig:
    createKubernetesObjects: true
    secretTimeout: 60
    
    # Azure Key Vault as source of truth
    secretsManager: Azure
    azureVaultName: kv-forgerock-prod
    
    # Credentials for Key Vault access
    credentialsSecretName: secret-agent-azure-credentials
  
  secrets:
    # Platform CA (generated by Secret Agent, stored in Key Vault)
    - name: platform-ca
      keys:
        - name: ca
          type: ca
          spec:
            distinguishedName:
              commonName: "ForgeRock Platform CA"
              organization: ["YourCompany"]
            duration: "87600h"  # 10 years
    
    # Truststore (imports Venafi CA + Platform CA)
    - name: truststore-pem
      keys:
        - name: cacerts
          type: truststore
          spec:
            pemFormat: true
            truststoreImportPaths:
              - "platform-ca/ca"
              - "venafi-ca/ca"  # Venafi root CA
    
    # AM Keystore (complex, generated by Secret Agent)
    - name: am-keystore
      keys:
        - name: keystore.jceks
          type: keytool
          spec:
            storeType: jceks
            storePassPath: am-passwords/.storepass
            keyPassPath: am-passwords/.keypass
            keytoolAliases:
              - name: rsajwtsigningkey
                cmd: genkeypair
                args: ["-keyalg", "RSA", "-keysize", "2048"]
              - name: es256test
                cmd: genkeypair
                args: ["-keyalg", "EC", "-keysize", "256"]
              # ... more aliases
    
    # DS Keystore
    - name: ds
      keys:
        - name: keystore
          type: keytool
          spec:
            storeType: pkcs12
            storePassPath: ds/keystore.pin
            keyPassPath: ds/keystore.pin
            keytoolAliases:
              - name: ssl-key-pair
                cmd: importkeystore
                sourcePath: "ds-ssl-keypair/tls"  # From Venafi
                isKeyPair: true
```

### **5.2 Secret Agent Workflow**

```
┌─────────────────────────────────────────────────────────────────┐
│  SECRET AGENT WORKFLOW                                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. SecretAgentConfiguration created/updated                    │
│       ↓                                                         │
│  2. Secret Agent Operator detects change                        │
│       ↓                                                         │
│  3. For each secret in spec.secrets:                            │
│     a. Check if secret exists in Azure Key Vault               │
│     b. If exists: Use existing value                            │
│     c. If not exists: Generate new secret                       │
│     d. Store in Azure Key Vault                                 │
│     e. Create Kubernetes Secret object                          │
│       ↓                                                         │
│  4. Secrets available for pod consumption                       │
│       ↓                                                         │
│  5. Pods mount secrets as volumes                               │
│                                                                  │
│  Benefits:                                                      │
│  • Azure Key Vault is source of truth                           │
│  • Secrets persist across cluster rebuilds                      │
│  • Secrets can be shared across clusters                        │
│  • Audit trail in Key Vault                                     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. CSI Driver Configuration

### **6.1 SecretProviderClass for ForgeRock**

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: forgerock-secrets
  namespace: forgerock-prod
spec:
  provider: azure
  parameters:
    keyvaultName: kv-forgerock-prod
    tenantId: "your-tenant-id"
    usePodIdentity: "false"
    useVMManagedIdentity: "true"
    userAssignedIdentityID: "your-managed-identity-client-id"
    
    objects: |
      array:
        # DS Passwords
        - objectName: ds-dirmanager-password
          objectType: secret
          objectAlias: dirmanager.pw
        - objectName: ds-monitor-password
          objectType: secret
          objectAlias: monitor.pw
        
        # AM Passwords
        - objectName: am-keystore-password
          objectType: secret
          objectAlias: .keypass
        - objectName: am-storepass
          objectType: secret
          objectAlias: .storepass
        - objectName: am-admin-password
          objectType: secret
          objectAlias: AM_PASSWORDS_AMADMIN_CLEAR
        
        # AM Encryption Keys
        - objectName: am-encryption-key
          objectType: secret
          objectAlias: AM_ENCRYPTION_KEY
        - objectName: am-session-encryption-key
          objectType: secret
          objectAlias: AM_SESSION_STATELESS_ENCRYPTION_KEY
        - objectName: am-session-signing-key
          objectType: secret
          objectAlias: AM_SESSION_STATELESS_SIGNING_KEY
        
        # IDM Passwords
        - objectName: idm-admin-password
          objectType: secret
          objectAlias: OPENIDM_ADMIN_PASSWORD
        - objectName: idm-keystore-password
          objectType: secret
          objectAlias: OPENIDM_KEYSTORE_PASSWORD
        
        # Amster Secrets
        - objectName: amster-ssh-private-key
          objectType: secret
          objectAlias: id_rsa
        - objectName: amster-idm-provisioning-secret
          objectType: secret
          objectAlias: IDM_PROVISIONING_CLIENT_SECRET
    
    # Optionally create Kubernetes Secret objects
    secretObjects:
      - secretName: ds-passwords
        type: Opaque
        data:
          - objectName: dirmanager.pw
            key: dirmanager.pw
          - objectName: monitor.pw
            key: monitor.pw
      
      - secretName: am-passwords
        type: Opaque
        data:
          - objectName: .keypass
            key: .keypass
          - objectName: .storepass
            key: .storepass
      
      - secretName: am-env-secrets
        type: Opaque
        data:
          - objectName: AM_PASSWORDS_AMADMIN_CLEAR
            key: AM_PASSWORDS_AMADMIN_CLEAR
          - objectName: AM_ENCRYPTION_KEY
            key: AM_ENCRYPTION_KEY
          - objectName: AM_SESSION_STATELESS_ENCRYPTION_KEY
            key: AM_SESSION_STATELESS_ENCRYPTION_KEY
          - objectName: AM_SESSION_STATELESS_SIGNING_KEY
            key: AM_SESSION_STATELESS_SIGNING_KEY
      
      - secretName: idm-env-secrets
        type: Opaque
        data:
          - objectName: OPENIDM_ADMIN_PASSWORD
            key: OPENIDM_ADMIN_PASSWORD
          - objectName: OPENIDM_KEYSTORE_PASSWORD
            key: OPENIDM_KEYSTORE_PASSWORD
      
      - secretName: amster
        type: Opaque
        data:
          - objectName: id_rsa
            key: id_rsa
      
      - secretName: amster-env-secrets
        type: Opaque
        data:
          - objectName: IDM_PROVISIONING_CLIENT_SECRET
            key: IDM_PROVISIONING_CLIENT_SECRET
```

### **6.2 Pod Configuration with CSI Driver**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: am-example
  namespace: forgerock-prod
spec:
  serviceAccountName: forgerock-workload-identity
  
  volumes:
    # Secrets from Azure Key Vault via CSI Driver
    - name: secrets-from-keyvault
      csi:
        driver: secrets-store.csi.k8s.io
        readOnly: true
        volumeAttributes:
          secretProviderClass: forgerock-secrets
    
    # Keystore from Secret Agent (K8s Secret)
    - name: am-keystore
      secret:
        secretName: am-keystore
    
    # Truststore from Secret Agent (K8s Secret)
    - name: truststore
      secret:
        secretName: truststore-pem
  
  containers:
    - name: am
      image: us-docker.pkg.dev/forgeops-public/images/am:7.5.0
      
      volumeMounts:
        # Mount Key Vault secrets
        - name: secrets-from-keyvault
          mountPath: /var/run/secrets/azure
          readOnly: true
        
        # Mount keystore
        - name: am-keystore
          mountPath: /var/run/secrets/am
          readOnly: true
        
        # Mount truststore
        - name: truststore
          mountPath: /var/run/secrets/truststore
          readOnly: true
      
      env:
        # Reference secrets from mounted files
        - name: AM_PASSWORDS_AMADMIN_CLEAR
          valueFrom:
            secretKeyRef:
              name: am-env-secrets  # Created by CSI secretObjects
              key: AM_PASSWORDS_AMADMIN_CLEAR
```

---

## 7. Summary: Secret Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│  COMPLETE SECRET LIFECYCLE                                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CREATION:                                                      │
│  1. Passwords → Manually created in Azure Key Vault             │
│  2. Keystores → Generated by Secret Agent, stored in Key Vault  │
│  3. Certificates → Issued by Venafi, managed by cert-manager    │
│                                                                  │
│  STORAGE:                                                       │
│  • Azure Key Vault: Source of truth for all secrets             │
│  • Kubernetes Secrets: Synced from Key Vault or created by      │
│    Secret Agent/cert-manager                                    │
│                                                                  │
│  ACCESS:                                                        │
│  • Pods mount secrets via CSI Driver (Key Vault secrets)        │
│  • Pods mount secrets via volume (K8s Secrets)                  │
│  • Istio Gateway references TLS secrets directly                │
│                                                                  │
│  ROTATION:                                                      │
│  • Passwords: Manual, every 90 days, pod restart required       │
│  • Encryption Keys: Blue-green deployment, zero downtime        │
│  • TLS Certificates: Automated by cert-manager, zero downtime   │
│  • Keystores: Rare, complex, requires planning                  │
│                                                                  │
│  BACKUP:                                                        │
│  • Azure Key Vault: Geo-replicated, soft delete enabled         │
│  • Kubernetes Secrets: Backed up with Velero                    │
│                                                                  │
│  AUDIT:                                                         │
│  • All Key Vault access logged to Log Analytics                 │
│  • Kubernetes API audit logs enabled                            │
│  • Venafi certificate issuance tracked                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8. Best Practices

1. **Never store secrets in Git** - Use Azure Key Vault as source of truth
2. **Use Managed Identity** - No service principal credentials in cluster
3. **Enable soft delete** - Protect against accidental deletion
4. **Rotate regularly** - Passwords every 90 days, keys every 6 months
5. **Monitor expiry** - Alert 15 days before certificate expiry
6. **Test rotation** - Practice in staging before production
7. **Backup Key Vault** - Regular backups, test restore process
8. **Least privilege** - RBAC for Key Vault access
9. **Audit everything** - Log all secret access
10. **Encrypt at rest** - Use customer-managed keys for Key Vault
