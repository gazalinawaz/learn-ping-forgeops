# ForgeRock Helm Templates - Beginner's Guide
## Understanding Every Template in the Identity Platform Chart

## 📚 Table of Contents

1. [Introduction to Helm Templates](#introduction)
2. [Helper Templates](#helper-templates)
3. [Configuration Templates](#configuration-templates)
4. [Secret Management Templates](#secret-management-templates)
5. [Access Manager (AM) Templates](#access-manager-templates)
6. [Identity Manager (IDM) Templates](#identity-manager-templates)
7. [Directory Services (DS) Templates](#directory-services-templates)
8. [Identity Gateway (IG) Templates](#identity-gateway-templates)
9. [UI Component Templates](#ui-component-templates)
10. [Job Templates](#job-templates)
11. [Storage Templates](#storage-templates)
12. [RBAC Templates](#rbac-templates)

---

## 🎯 Introduction to Helm Templates {#introduction}

### What is a Helm Template?

A **Helm template** is a YAML file that contains placeholders (variables) that get replaced with actual values when you deploy the application. Think of it like a form letter where you fill in the blanks.

**Example:**
```yaml
# Template (before deployment)
name: {{ .Values.appName }}
replicas: {{ .Values.replicas }}

# After deployment (with values filled in)
name: my-app
replicas: 3
```

### How Helm Works

```
┌─────────────────────────────────────────────────────────────────┐
│  HELM DEPLOYMENT PROCESS                                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. You run: helm install my-app ./chart -f values.yaml         │
│                                                                  │
│  2. Helm reads:                                                 │
│     ├─ templates/*.yaml (template files)                        │
│     └─ values.yaml (your configuration)                         │
│                                                                  │
│  3. Helm processes templates:                                   │
│     ├─ Replaces {{ .Values.xxx }} with actual values            │
│     ├─ Evaluates if/else conditions                             │
│     └─ Generates final Kubernetes YAML                          │
│                                                                  │
│  4. Helm sends final YAML to Kubernetes API                     │
│                                                                  │
│  5. Kubernetes creates resources (Pods, Services, etc.)         │
└─────────────────────────────────────────────────────────────────┘
```

### Template Syntax Basics

```yaml
# Variable substitution
{{ .Values.myVariable }}

# If condition
{{ if .Values.enabled }}
  enabled: true
{{ end }}

# Loop
{{ range .Values.items }}
  - {{ . }}
{{ end }}

# Include another template
{{ include "mytemplate" . }}
```

---

## 🛠️ Helper Templates {#helper-templates}

### **File: `_helpers.tpl`**

**Purpose:** Contains reusable template snippets that other templates can use. Think of it as a library of common functions.

**Why it starts with `_`:** Files starting with `_` are not rendered as Kubernetes resources. They only provide helper functions.

**Common Helpers:**

```yaml
{{/*
Generate the full name of a resource
Example: "my-release-am" or "my-release-idm"
*/}}
{{- define "identity-platform.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}

{{/*
Generate common labels for all resources
These labels help identify and manage resources
*/}}
{{- define "identity-platform.labels" -}}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version }}
app.kubernetes.io/name: {{ include "identity-platform.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.AppVersion }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}
```

**How it's used in other templates:**
```yaml
# In am-deployment.yaml
metadata:
  labels:
    {{- include "identity-platform.labels" . | nindent 4 }}
```

---

## ⚙️ Configuration Templates {#configuration-templates}

### **File: `platform-config-configmap.yaml`**

**What is a ConfigMap?**
A ConfigMap stores non-sensitive configuration data (like settings, URLs, feature flags) that pods can read.

**Purpose:** Stores platform-wide configuration shared by all ForgeRock components.

**Structure:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: platform-config
  namespace: {{ .Release.Namespace }}
data:
  # FQDN (Fully Qualified Domain Name) - the main domain
  FQDN: {{ .Values.platform.fqdn | quote }}
  
  # Component URLs
  AM_URL: "https://{{ .Values.platform.fqdn }}/am"
  IDM_URL: "https://{{ .Values.platform.fqdn }}/openidm"
  
  # Deployment environment (dev, staging, prod)
  DEPLOYMENT_ENV: {{ .Values.platform.deploymentEnv | default "dev" | quote }}
```

**How pods use it:**
```yaml
# In a deployment
env:
  - name: FQDN
    valueFrom:
      configMapKeyRef:
        name: platform-config
        key: FQDN
```

**Real-world example:**
```
If platform.fqdn = "identity.company.com"
Then pods will see:
  FQDN=identity.company.com
  AM_URL=https://identity.company.com/am
```

---

### **File: `am-logback-configmap.yaml`**

**Purpose:** Configures logging for Access Manager (AM).

**What is Logback?**
Logback is a logging framework for Java applications. It controls what gets logged and where.

**Structure:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: am-logback
data:
  logback.xml: |
    <configuration>
      <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
          <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger - %msg%n</pattern>
        </encoder>
      </appender>
      
      <logger name="org.forgerock" level="{{ .Values.am.logLevel | default "INFO" }}" />
      
      <root level="INFO">
        <appender-ref ref="STDOUT" />
      </root>
    </configuration>
```

**How AM uses it:**
```yaml
# In am-deployment.yaml
volumeMounts:
  - name: logback-config
    mountPath: /opt/am/logback.xml
    subPath: logback.xml

volumes:
  - name: logback-config
    configMap:
      name: am-logback
```

---

### **File: `idm-configmap.yaml`**

**Purpose:** Stores IDM configuration files (JSON format).

**Why separate from platform-config?**
IDM has complex configuration that's too large for environment variables. It needs full JSON files.

**Structure:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: idm-config
data:
  # Boot properties
  boot.properties: |
    openidm.host={{ .Values.platform.fqdn }}
    openidm.port.http=8080
    
  # Cluster configuration
  cluster.json: |
    {
      "instanceId" : "&{openidm.node.id}",
      "instanceTimeout" : "300000",
      "instanceRecoveryTimeout" : "30000"
    }
```

**How IDM uses it:**
```yaml
# Mounts entire directory of config files
volumeMounts:
  - name: idm-config
    mountPath: /opt/openidm/conf
```

---

## 🔐 Secret Management Templates {#secret-management-templates}

### **File: `platform-secrets.yaml`**

**What is a Kubernetes Secret?**
Similar to ConfigMap, but for sensitive data (passwords, keys). Data is base64-encoded.

**Purpose:** Creates basic Kubernetes Secrets for the platform.

**Structure:**
```yaml
{{- if .Values.platform.createSecrets }}
apiVersion: v1
kind: Secret
metadata:
  name: am-passwords
  namespace: {{ .Release.Namespace }}
type: Opaque
data:
  # Generate random password if not provided
  amadmin-password: {{ .Values.am.amadminPassword | default (randAlphaNum 32) | b64enc | quote }}
  
  # DS connection password
  ds-password: {{ .Values.ds.password | b64enc | quote }}
{{- end }}
```

**Important Notes:**
- `b64enc` = base64 encode (required for Kubernetes Secrets)
- `randAlphaNum 32` = generate random 32-character password
- `{{- if .Values.platform.createSecrets }}` = only create if enabled

**How pods use secrets:**
```yaml
env:
  - name: AMADMIN_PASSWORD
    valueFrom:
      secretKeyRef:
        name: am-passwords
        key: amadmin-password
```

---

### **File: `secret-agent-config.yaml`**

**What is Secret Agent?**
ForgeRock's custom operator that generates complex secrets (keystores, truststores, certificates) and can sync them to Azure Key Vault.

**Purpose:** Defines what secrets to generate and how to manage them.

**Structure:**
```yaml
apiVersion: secret-agent.secrets.forgerock.io/v1alpha1
kind: SecretAgentConfiguration
metadata:
  name: forgerock-sac
spec:
  # Where to store secrets
  appConfig:
    createKubernetesObjects: true  # Create K8s Secrets
    secretsManager: Azure          # Also sync to Azure Key Vault
    azureVaultName: {{ .Values.secretAgent.azureVaultName }}
  
  # Define secrets to generate
  secrets:
    # Platform CA certificate
    - name: platform-ca
      keys:
        - name: ca
          type: ca
          spec:
            distinguishedName: "CN=ForgeRock Platform CA"
            duration: 87600h  # 10 years
    
    # AM keystore (for encryption)
    - name: am-keystore
      keys:
        - name: keystore.jceks
          type: keystore
          spec:
            algorithm: AES
            keySize: 256
            storeType: JCEKS
            storePassPath: am-passwords/keystore-password
```

**What Secret Agent Does:**

```
┌─────────────────────────────────────────────────────────────────┐
│  SECRET AGENT WORKFLOW                                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. You deploy SecretAgentConfiguration                         │
│                                                                  │
│  2. Secret Agent operator reads the config                      │
│                                                                  │
│  3. For each secret defined:                                    │
│     ├─ Generate the secret (keystore, CA, etc.)                 │
│     ├─ Create Kubernetes Secret                                 │
│     └─ Upload to Azure Key Vault (if configured)                │
│                                                                  │
│  4. Pods mount these Kubernetes Secrets as volumes              │
│                                                                  │
│  5. Applications use the secrets (keystores, certs, etc.)       │
└─────────────────────────────────────────────────────────────────┘
```

**Answer to your questions:**

**Q: What does secret-agent do?**
A: It **generates** complex secrets (keystores, certificates, truststores) that are difficult to create manually. It doesn't just read secrets from Key Vault - it creates new ones.

**Q: Where does it store the secrets?**
A: Two places:
1. **Kubernetes Secrets** (always created)
2. **Azure Key Vault** (optional, if `secretsManager: Azure` is configured)

**Q: Is it mounted as a volume?**
A: Yes! The Kubernetes Secrets created by Secret Agent are mounted as volumes in pods:
```yaml
volumes:
  - name: am-keystore
    secret:
      secretName: am-keystore  # Created by Secret Agent
volumeMounts:
  - name: am-keystore
    mountPath: /var/run/secrets/am-keystore
```

**Q: Where does it get the secrets from?**
A: It **generates** them! It doesn't get them from anywhere. For example:
- Generates a new CA certificate with OpenSSL
- Generates a new keystore with random encryption keys
- Generates truststores by importing CA certificates

---

### **File: `platform-issuer.yaml`**

**What is an Issuer?**
A cert-manager resource that defines how to obtain TLS certificates.

**Purpose:** Configures cert-manager to get certificates from Venafi or Let's Encrypt.

**Structure:**
```yaml
{{- if .Values.certManager.enabled }}
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: venafi-issuer
spec:
  venafi:
    zone: "{{ .Values.certManager.venafi.zone }}"
    tpp:
      url: {{ .Values.certManager.venafi.url }}
      credentialsRef:
        name: venafi-credentials
{{- end }}
```

**How it works:**
```
Certificate resource → References Issuer → Issuer contacts Venafi → 
Venafi issues cert → cert-manager creates Secret → Pod uses Secret
```

---

### **File: `ds-certificates.yaml`**

**Purpose:** Creates Certificate resources for DS LDAPS.

**Structure:**
```yaml
{{- if .Values.ds.enableSSL }}
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: ds-ssl-keypair
spec:
  secretName: ds-ssl-keypair
  issuerRef:
    name: {{ .Values.certManager.issuerName }}
    kind: ClusterIssuer
  commonName: ds
  dnsNames:
    - "*.ds-idrepo"
    - "*.ds-cts"
    - "ds-idrepo-0.ds-idrepo.{{ .Release.Namespace }}.svc.cluster.local"
  duration: 8760h  # 1 year
  renewBefore: 720h  # Renew 30 days before expiry
{{- end }}
```

**What happens:**
1. cert-manager sees this Certificate resource
2. Requests certificate from the Issuer (Venafi)
3. Creates Kubernetes Secret `ds-ssl-keypair` with the certificate
4. DS pods mount this secret for LDAPS

---

## 🔑 Access Manager (AM) Templates {#access-manager-templates}

### **File: `am-deployment.yaml`**

**What is a Deployment?**
A Deployment manages a set of identical pods. It ensures the desired number of pods are always running and handles updates.

**Purpose:** Deploys Access Manager (authentication service).

**Key Sections Explained:**

#### **1. Metadata**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: am
  namespace: {{ .Release.Namespace }}
  labels:
    app: am
    component: access-manager
```
- `apiVersion`: Which Kubernetes API to use
- `kind`: Type of resource (Deployment)
- `metadata.name`: Name of this deployment
- `labels`: Tags for organizing resources

#### **2. Replica Configuration**
```yaml
spec:
  replicas: {{ .Values.am.replicas | default 3 }}
  selector:
    matchLabels:
      app: am
```
- `replicas`: How many AM pods to run (default 3 for HA)
- `selector`: How to find pods managed by this deployment

#### **3. Pod Template**
```yaml
template:
  metadata:
    labels:
      app: am
      version: {{ .Chart.AppVersion }}
  spec:
    serviceAccountName: {{ .Values.serviceAccount.name }}
```
- `template`: Blueprint for creating pods
- `serviceAccountName`: Identity for the pod (for RBAC)

#### **4. Init Containers**
```yaml
initContainers:
  - name: truststore-init
    image: {{ .Values.am.image.repository }}:{{ .Values.am.image.tag }}
    command:
      - /bin/sh
      - -c
      - |
        # Copy truststore to writable location
        cp /var/run/secrets/truststore/cacerts /opt/am/truststore/cacerts
    volumeMounts:
      - name: truststore
        mountPath: /var/run/secrets/truststore
      - name: am-truststore
        mountPath: /opt/am/truststore
```
**What are init containers?**
- Run **before** the main application container
- Used for setup tasks (copy files, wait for dependencies)
- Must complete successfully before main container starts

**Why needed here?**
- Secrets are mounted read-only
- AM needs to write to truststore
- Solution: Copy to writable volume

#### **5. Main Container**
```yaml
containers:
  - name: am
    image: {{ .Values.am.image.repository }}:{{ .Values.am.image.tag }}
    imagePullPolicy: {{ .Values.am.image.pullPolicy }}
    
    ports:
      - name: http
        containerPort: 8080
        protocol: TCP
    
    env:
      # Environment variables from ConfigMap
      - name: FQDN
        valueFrom:
          configMapKeyRef:
            name: platform-config
            key: FQDN
      
      # Environment variables from Secret
      - name: AMADMIN_PASSWORD
        valueFrom:
          secretKeyRef:
            name: am-passwords
            key: amadmin-password
      
      # Direct environment variables
      - name: CATALINA_OPTS
        value: "-Xmx2g -server"
    
    volumeMounts:
      # Mount secrets
      - name: am-passwords
        mountPath: /var/run/secrets/am-passwords
        readOnly: true
      
      # Mount keystore
      - name: am-keystore
        mountPath: /var/run/secrets/am-keystore
        readOnly: true
      
      # Mount truststore (writable)
      - name: am-truststore
        mountPath: /opt/am/truststore
    
    livenessProbe:
      httpGet:
        path: /am/json/health/live
        port: 8080
      initialDelaySeconds: 120
      periodSeconds: 30
      timeoutSeconds: 5
      failureThreshold: 3
    
    readinessProbe:
      httpGet:
        path: /am/json/health/ready
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10
      timeoutSeconds: 5
      failureThreshold: 3
    
    resources:
      requests:
        memory: {{ .Values.am.resources.requests.memory | default "2Gi" }}
        cpu: {{ .Values.am.resources.requests.cpu | default "1000m" }}
      limits:
        memory: {{ .Values.am.resources.limits.memory | default "4Gi" }}
        cpu: {{ .Values.am.resources.limits.cpu | default "2000m" }}
```

**Key Concepts:**

**Ports:**
- `containerPort: 8080` = AM listens on port 8080 inside the pod

**Environment Variables:**
- `configMapKeyRef` = Read from ConfigMap
- `secretKeyRef` = Read from Secret (base64 decoded automatically)
- Direct values = Hardcoded

**Volume Mounts:**
- Secrets/ConfigMaps mounted as files in the container
- `readOnly: true` = Cannot modify
- Path: `/var/run/secrets/am-passwords/amadmin-password` (file contains password)

**Probes:**
- **Liveness**: Is the container alive? If fails, restart container
- **Readiness**: Is the container ready for traffic? If fails, remove from service
- `initialDelaySeconds`: Wait before first check
- `periodSeconds`: How often to check
- `failureThreshold`: How many failures before action

**Resources:**
- `requests`: Minimum resources guaranteed
- `limits`: Maximum resources allowed
- `1000m` = 1 CPU core, `2Gi` = 2 gigabytes RAM

#### **6. Volumes**
```yaml
volumes:
  # Secret volumes
  - name: am-passwords
    secret:
      secretName: am-passwords
  
  - name: am-keystore
    secret:
      secretName: am-keystore
  
  - name: truststore
    secret:
      secretName: truststore-pem
  
  # EmptyDir volume (temporary, writable)
  - name: am-truststore
    emptyDir: {}
  
  # ConfigMap volume
  - name: logback-config
    configMap:
      name: am-logback
```

**Volume Types:**
- `secret`: Mount Kubernetes Secret
- `configMap`: Mount ConfigMap
- `emptyDir`: Temporary storage, deleted when pod dies
- `persistentVolumeClaim`: Persistent storage (survives pod restarts)

---

### **File: `am-service.yaml`**

**What is a Service?**
A Service provides a stable network endpoint for accessing pods. Even if pods die and restart with new IPs, the Service IP stays the same.

**Purpose:** Expose AM pods to other components.

**Structure:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: am
  namespace: {{ .Release.Namespace }}
  labels:
    app: am
spec:
  type: ClusterIP  # Internal only, not exposed outside cluster
  ports:
    - port: 80       # Service listens on port 80
      targetPort: 8080  # Forwards to pod port 8080
      protocol: TCP
      name: http
  selector:
    app: am  # Route traffic to pods with this label
```

**How it works:**
```
Other pods → am.forgerock-prod.svc.cluster.local:80 → 
Service (load balances) → AM pod 1, 2, or 3 on port 8080
```

**Service Types:**
- `ClusterIP`: Internal only (default)
- `NodePort`: Exposed on each node's IP
- `LoadBalancer`: Creates external load balancer (Azure LB)

---

### **File: `am-ingress.yaml`**

**What is Ingress?**
Ingress manages external HTTP/HTTPS access to services. It's like a reverse proxy.

**Purpose:** Route external traffic to AM service.

**Structure:**
```yaml
{{- if .Values.am.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: am
  annotations:
    # Ingress controller specific settings
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/affinity: "cookie"
    nginx.ingress.kubernetes.io/session-cookie-name: "amlbcookie"
spec:
  ingressClassName: {{ .Values.am.ingress.className | default "nginx" }}
  
  tls:
    - hosts:
        - {{ .Values.platform.fqdn }}
      secretName: identity-platform-tls  # TLS certificate
  
  rules:
    - host: {{ .Values.platform.fqdn }}
      http:
        paths:
          - path: /am
            pathType: Prefix
            backend:
              service:
                name: am
                port:
                  number: 80
{{- end }}
```

**How it works:**
```
User → https://identity.company.com/am → 
Ingress (TLS termination) → 
AM Service → 
AM Pod
```

**Key Concepts:**
- `tls`: HTTPS configuration, uses certificate from Secret
- `rules`: Routing rules (which host/path goes to which service)
- `pathType: Prefix`: Match /am, /am/*, /am/anything
- `annotations`: Controller-specific settings (sticky sessions, SSL redirect)

---

### **File: `am-hpa.yaml`**

**What is HPA?**
HorizontalPodAutoscaler automatically scales the number of pods based on CPU/memory usage.

**Purpose:** Auto-scale AM pods when load increases.

**Structure:**
```yaml
{{- if .Values.am.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: am
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: am
  
  minReplicas: {{ .Values.am.autoscaling.minReplicas | default 3 }}
  maxReplicas: {{ .Values.am.autoscaling.maxReplicas | default 10 }}
  
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.am.autoscaling.targetCPU | default 70 }}
{{- end }}
```

**How it works:**
```
CPU usage > 70% → HPA increases replicas (3 → 4 → 5 → ... → 10)
CPU usage < 70% → HPA decreases replicas (10 → 9 → 8 → ... → 3)
```

**Example:**
- Start with 3 AM pods
- Traffic increases, CPU hits 80%
- HPA creates 4th pod
- Traffic continues, CPU still high
- HPA creates 5th pod
- Traffic decreases, CPU drops to 50%
- HPA removes pods back to 3

---

## 👤 Identity Manager (IDM) Templates {#identity-manager-templates}

### **File: `idm-deployment.yaml`**

**Purpose:** Deploys Identity Manager (user management service).

**Similar to AM deployment, but with IDM-specific configuration:**

```yaml
spec:
  replicas: {{ .Values.idm.replicas | default 2 }}
  template:
    spec:
      containers:
        - name: idm
          image: {{ .Values.idm.image.repository }}:{{ .Values.idm.image.tag }}
          
          env:
            # IDM-specific environment variables
            - name: OPENIDM_CLUSTER_ID
              value: {{ .Release.Name }}-idm
            
            - name: OPENIDM_REPO_HOST
              value: ds-idrepo
            
            - name: OPENIDM_REPO_PORT
              value: "1389"
          
          volumeMounts:
            # Mount IDM configuration files
            - name: idm-config
              mountPath: /opt/openidm/conf
            
            # Mount secrets
            - name: idm-secrets
              mountPath: /var/run/secrets/idm
      
      volumes:
        - name: idm-config
          configMap:
            name: idm-config
        
        - name: idm-secrets
          secret:
            secretName: idm-env-secrets
```

**Key Differences from AM:**
- IDM uses ConfigMap for complex JSON configuration
- IDM connects to DS for user storage
- IDM has clustering configuration

---

## 📁 Directory Services (DS) Templates {#directory-services-templates}

### **File: `ds-idrepo-statefulset.yaml`**

**What is a StatefulSet?**
Like a Deployment, but for stateful applications that need:
- Stable network identity (ds-idrepo-0, ds-idrepo-1, ds-idrepo-2)
- Persistent storage
- Ordered deployment and scaling

**Purpose:** Deploy DS instances for user data storage.

**Structure:**
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: ds-idrepo
spec:
  serviceName: ds-idrepo  # Headless service for stable DNS
  replicas: {{ .Values.ds.idrepo.replicas | default 3 }}
  
  # Pod management policy
  podManagementPolicy: Parallel  # Start all pods at once
  
  # Update strategy
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0  # Update all pods
  
  selector:
    matchLabels:
      app: ds-idrepo
  
  template:
    metadata:
      labels:
        app: ds-idrepo
    spec:
      containers:
        - name: ds
          image: {{ .Values.ds.image.repository }}:{{ .Values.ds.image.tag }}
          
          ports:
            - name: ldap
              containerPort: 1389
            - name: ldaps
              containerPort: 1636
            - name: admin
              containerPort: 4444
            - name: replication
              containerPort: 8989
          
          env:
            - name: DS_SET_UID_ADMIN_AND_MONITOR_PASSWORDS
              value: "true"
            
            - name: DS_UID_MONITOR_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: ds-passwords
                  key: monitor.pw
          
          volumeMounts:
            # Persistent data
            - name: data
              mountPath: /opt/opendj/data
            
            # SSL certificate
            - name: ds-ssl-keypair
              mountPath: /var/run/secrets/ds-ssl
          
          livenessProbe:
            exec:
              command:
                - /opt/opendj/bin/ldapsearch
                - --hostname
                - localhost
                - --port
                - "1389"
                - --bindDN
                - cn=monitor
                - --bindPassword
                - $(DS_UID_MONITOR_PASSWORD)
                - --baseDN
                - cn=monitor
                - --searchScope
                - base
                - (objectClass=*)
            initialDelaySeconds: 60
            periodSeconds: 30
  
  # Persistent Volume Claim template
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: {{ .Values.ds.storageClass }}
        resources:
          requests:
            storage: {{ .Values.ds.idrepo.storageSize | default "500Gi" }}
```

**Key Concepts:**

**StatefulSet vs Deployment:**
| Feature | Deployment | StatefulSet |
|---------|-----------|-------------|
| Pod names | Random (am-abc123) | Ordered (ds-0, ds-1, ds-2) |
| Storage | Shared or none | Dedicated per pod |
| Network | Random IP | Stable DNS |
| Use case | Stateless apps | Databases, queues |

**Persistent Volume Claims:**
- Each DS pod gets its own 500GB disk
- Data survives pod restarts
- Stored on Azure Premium SSD

**Headless Service:**
```yaml
# ds-idrepo-service.yaml
spec:
  clusterIP: None  # Headless - no load balancing
  selector:
    app: ds-idrepo
```
- Allows direct access to specific pods
- DNS: `ds-idrepo-0.ds-idrepo.namespace.svc.cluster.local`

**Replication:**
- DS pods replicate data between each other
- Port 8989 for replication traffic
- All pods have same data (multi-master)

---

### **File: `ds-cts-statefulset.yaml`**

**Purpose:** Deploy DS instances for session storage (CTS = Core Token Service).

**Similar to ds-idrepo, but:**
- Smaller storage (200GB vs 500GB)
- Different configuration
- Stores AM sessions instead of user data

---

### **File: `ds-idrepo-service.yaml`**

**Purpose:** Headless service for DS pods.

**Structure:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: ds-idrepo
spec:
  clusterIP: None  # Headless
  publishNotReadyAddresses: true  # Include pods not ready
  ports:
    - name: ldap
      port: 1389
      targetPort: 1389
    - name: ldaps
      port: 1636
      targetPort: 1636
    - name: admin
      port: 4444
      targetPort: 4444
    - name: replication
      port: 8989
      targetPort: 8989
  selector:
    app: ds-idrepo
```

**Why headless?**
- Need to access specific DS pods (ds-idrepo-0, ds-idrepo-1)
- Replication requires pod-to-pod communication
- No load balancing needed (clients connect to all pods)

---

### **File: `ds-snapshot-cronjob.yaml`**

**What is a CronJob?**
Runs a job on a schedule (like cron in Linux).

**Purpose:** Backup DS data periodically.

**Structure:**
```yaml
{{- if .Values.ds.backup.enabled }}
apiVersion: batch/v1
kind: CronJob
metadata:
  name: ds-idrepo-snapshot
spec:
  schedule: {{ .Values.ds.backup.schedule | default "0 2 * * *" | quote }}
  
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: ds-snapshot
          
          containers:
            - name: snapshot
              image: {{ .Values.ds.image.repository }}:{{ .Values.ds.image.tag }}
              
              command:
                - /bin/bash
                - -c
                - |
                  # Export DS data
                  /opt/opendj/bin/export-ldif \
                    --hostname ds-idrepo-0.ds-idrepo \
                    --port 4444 \
                    --bindDN "cn=Directory Manager" \
                    --bindPassword "$DS_PASSWORD" \
                    --backendID userRoot \
                    --ldifFile /backup/ds-backup-$(date +%Y%m%d-%H%M%S).ldif
                  
                  # Upload to Azure Blob Storage
                  az storage blob upload \
                    --account-name {{ .Values.ds.backup.storageAccount }} \
                    --container-name ds-backups \
                    --file /backup/*.ldif
              
              env:
                - name: DS_PASSWORD
                  valueFrom:
                    secretKeyRef:
                      name: ds-passwords
                      key: dirmanager.pw
              
              volumeMounts:
                - name: backup
                  mountPath: /backup
          
          volumes:
            - name: backup
              emptyDir: {}
          
          restartPolicy: OnFailure
{{- end }}
```

**How it works:**
```
Every day at 2 AM:
1. CronJob creates a Job
2. Job creates a Pod
3. Pod exports DS data to LDIF file
4. Pod uploads to Azure Blob Storage
5. Pod completes and is deleted
```

**Schedule format:**
```
"0 2 * * *"
 │ │ │ │ │
 │ │ │ │ └─ Day of week (0-6, Sunday=0)
 │ │ │ └─── Month (1-12)
 │ │ └───── Day of month (1-31)
 │ └─────── Hour (0-23)
 └───────── Minute (0-59)

Examples:
"0 2 * * *"     = Every day at 2 AM
"0 */6 * * *"   = Every 6 hours
"0 0 * * 0"     = Every Sunday at midnight
```

---

## 🌐 Identity Gateway (IG) Templates {#identity-gateway-templates}

### **File: `ig-deployment.yaml`**

**What is Identity Gateway?**
A reverse proxy that protects applications by enforcing authentication and authorization.

**Purpose:** Deploy IG instances.

**Structure:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ig
spec:
  replicas: {{ .Values.ig.replicas | default 2 }}
  template:
    spec:
      containers:
        - name: ig
          image: {{ .Values.ig.image.repository }}:{{ .Values.ig.image.tag }}
          
          ports:
            - name: http
              containerPort: 8080
          
          env:
            - name: IG_RUN_MODE
              value: "production"
            
            - name: AM_URL
              valueFrom:
                configMapKeyRef:
                  name: platform-config
                  key: AM_URL
          
          volumeMounts:
            # IG configuration
            - name: ig-config
              mountPath: /var/ig/config
      
      volumes:
        - name: ig-config
          configMap:
            name: ig-config
```

**How IG works:**
```
User → IG → Check if authenticated → 
  If yes: Forward to backend app
  If no: Redirect to AM for login
```

---

## 🎨 UI Component Templates {#ui-component-templates}

### **File: `admin-ui-deployment.yaml`**

**Purpose:** Deploy Admin UI (for administrators to manage the platform).

**Structure:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: admin-ui
spec:
  replicas: {{ .Values.adminUI.replicas | default 1 }}
  template:
    spec:
      containers:
        - name: admin-ui
          image: {{ .Values.adminUI.image.repository }}:{{ .Values.adminUI.image.tag }}
          
          ports:
            - name: http
              containerPort: 8080
          
          env:
            - name: VUE_APP_AM_URL
              valueFrom:
                configMapKeyRef:
                  name: platform-config
                  key: AM_URL
            
            - name: VUE_APP_IDM_URL
              valueFrom:
                configMapKeyRef:
                  name: platform-config
                  key: IDM_URL
```

**Other UI components:**
- `login-ui-deployment.yaml`: Login page
- `end-user-ui-deployment.yaml`: Self-service portal for end users

All follow similar pattern - lightweight web apps that call AM/IDM APIs.

---

## 🔧 Job Templates {#job-templates}

### **File: `amster-job.yaml`**

**What is a Job?**
Runs a task to completion (unlike Deployment which runs forever).

**What is Amster?**
ForgeRock's configuration tool. It configures AM after deployment.

**Purpose:** Configure AM with initial settings.

**Structure:**
```yaml
{{- if .Values.amster.enabled }}
apiVersion: batch/v1
kind: Job
metadata:
  name: amster
spec:
  backoffLimit: 3  # Retry 3 times if fails
  
  template:
    spec:
      restartPolicy: OnFailure
      
      initContainers:
        # Wait for AM to be ready
        - name: wait-for-am
          image: busybox
          command:
            - sh
            - -c
            - |
              until wget -q --spider http://am:80/am/json/health/ready; do
                echo "Waiting for AM..."
                sleep 10
              done
      
      containers:
        - name: amster
          image: {{ .Values.amster.image.repository }}:{{ .Values.amster.image.tag }}
          
          command:
            - /opt/amster/amster
          
          args:
            - /opt/amster/scripts/configure.amster
          
          env:
            - name: AM_URL
              value: "http://am:80/am"
            
            - name: AMADMIN_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: am-passwords
                  key: amadmin-password
          
          volumeMounts:
            # Amster configuration scripts
            - name: amster-scripts
              mountPath: /opt/amster/scripts
      
      volumes:
        - name: amster-scripts
          configMap:
            name: amster-files
{{- end }}
```

**How it works:**
```
1. Helm deploys AM
2. Job waits for AM to be ready (initContainer)
3. Job runs Amster to configure AM
4. Job completes
5. AM is now configured and ready to use
```

---

### **File: `ldif-importer-job.yaml`**

**Purpose:** Import initial data into DS.

**Structure:**
```yaml
{{- if .Values.ds.importLdif.enabled }}
apiVersion: batch/v1
kind: Job
metadata:
  name: ldif-importer
spec:
  template:
    spec:
      containers:
        - name: importer
          image: {{ .Values.ds.image.repository }}:{{ .Values.ds.image.tag }}
          
          command:
            - /bin/bash
            - -c
            - |
              # Wait for DS to be ready
              until /opt/opendj/bin/ldapsearch \
                --hostname ds-idrepo-0.ds-idrepo \
                --port 1389 \
                --bindDN "cn=Directory Manager" \
                --bindPassword "$DS_PASSWORD" \
                --baseDN "" \
                --searchScope base \
                "(objectClass=*)" > /dev/null 2>&1; do
                echo "Waiting for DS..."
                sleep 10
              done
              
              # Import LDIF
              /opt/opendj/bin/ldapmodify \
                --hostname ds-idrepo-0.ds-idrepo \
                --port 1389 \
                --bindDN "cn=Directory Manager" \
                --bindPassword "$DS_PASSWORD" \
                --filename /ldif/users.ldif
          
          env:
            - name: DS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: ds-passwords
                  key: dirmanager.pw
          
          volumeMounts:
            - name: ldif-files
              mountPath: /ldif
      
      volumes:
        - name: ldif-files
          configMap:
            name: ldif-data
      
      restartPolicy: OnFailure
{{- end }}
```

**Use case:**
- Import initial users
- Import organizational structure
- Seed test data

---

## 💾 Storage Templates {#storage-templates}

### **File: `platform-storage.yaml`**

**Purpose:** Define StorageClass for persistent volumes.

**Structure:**
```yaml
{{- if .Values.storage.createStorageClass }}
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: {{ .Values.storage.className }}
provisioner: disk.csi.azure.com
parameters:
  storageaccounttype: Premium_LRS  # Premium SSD
  kind: Managed
reclaimPolicy: Retain  # Don't delete data when PVC is deleted
volumeBindingMode: WaitForFirstConsumer  # Create disk in same zone as pod
allowVolumeExpansion: true  # Allow resizing
{{- end }}
```

**Storage Types:**
- `Premium_LRS`: Premium SSD (high performance)
- `Standard_LRS`: Standard HDD (low cost)
- `StandardSSD_LRS`: Standard SSD (balanced)

**Reclaim Policy:**
- `Retain`: Keep data when PVC deleted (safe)
- `Delete`: Delete data when PVC deleted (cleanup)

---

### **File: `platform-storage-snapshot.yaml`**

**Purpose:** Define VolumeSnapshotClass for backups.

**Structure:**
```yaml
{{- if .Values.storage.enableSnapshots }}
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: {{ .Values.storage.snapshotClassName }}
driver: disk.csi.azure.com
deletionPolicy: Retain
parameters:
  incremental: "true"  # Only backup changed blocks
{{- end }}
```

**How to use:**
```yaml
# Create snapshot
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: ds-backup-20260314
spec:
  volumeSnapshotClassName: azure-disk-snapshot
  source:
    persistentVolumeClaimName: data-ds-idrepo-0
```

---

## 🔐 RBAC Templates {#rbac-templates}

### **File: `serviceaccount.yaml`**

**What is a ServiceAccount?**
An identity for pods (like a user account, but for applications).

**Purpose:** Create identity for ForgeRock pods.

**Structure:**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ .Values.serviceAccount.name | default "forgerock" }}
  namespace: {{ .Release.Namespace }}
  annotations:
    # Azure Workload Identity (for Key Vault access)
    azure.workload.identity/client-id: {{ .Values.azure.managedIdentityClientId }}
```

**Why needed?**
- Pods need identity to access Azure Key Vault
- RBAC permissions assigned to ServiceAccount
- Audit trail (know which pod did what)

---

### **File: `ds-snapshot-rbac-*.yaml`**

**Purpose:** Give DS snapshot job permission to access Kubernetes API.

**Files:**
1. `ds-snapshot-rbac-serviceaccount.yaml`: Create identity
2. `ds-snapshot-rbac-clusterrole.yaml`: Define permissions
3. `ds-snapshot-rbac-rolebinding.yaml`: Assign permissions to identity

**ClusterRole:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: ds-snapshot
rules:
  # Can create volume snapshots
  - apiGroups: ["snapshot.storage.k8s.io"]
    resources: ["volumesnapshots"]
    verbs: ["create", "get", "list", "delete"]
  
  # Can read PVCs
  - apiGroups: [""]
    resources: ["persistentvolumeclaims"]
    verbs: ["get", "list"]
```

**RoleBinding:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: ds-snapshot
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: ds-snapshot
subjects:
  - kind: ServiceAccount
    name: ds-snapshot
    namespace: {{ .Release.Namespace }}
```

**How it works:**
```
1. Create ServiceAccount: ds-snapshot
2. Create ClusterRole: ds-snapshot (permissions)
3. Create RoleBinding: Assign permissions to ServiceAccount
4. CronJob uses ServiceAccount
5. CronJob can now create snapshots
```

---

## 📝 Summary

### **Template Categories**

| Category | Templates | Purpose |
|----------|-----------|---------|
| **Helpers** | `_helpers.tpl` | Reusable functions |
| **Config** | `*-configmap.yaml` | Non-sensitive configuration |
| **Secrets** | `platform-secrets.yaml`, `secret-agent-config.yaml` | Sensitive data |
| **Workloads** | `*-deployment.yaml`, `*-statefulset.yaml` | Running applications |
| **Networking** | `*-service.yaml`, `*-ingress.yaml` | Exposing applications |
| **Scaling** | `*-hpa.yaml` | Auto-scaling |
| **Jobs** | `*-job.yaml`, `*-cronjob.yaml` | One-time or scheduled tasks |
| **Storage** | `platform-storage*.yaml` | Persistent storage |
| **RBAC** | `serviceaccount.yaml`, `*-rbac-*.yaml` | Permissions |

### **Key Kubernetes Resources**

| Resource | Purpose | Example |
|----------|---------|---------|
| **Deployment** | Stateless apps | AM, IDM, UIs |
| **StatefulSet** | Stateful apps | DS (database) |
| **Service** | Network endpoint | am, idm, ds-idrepo |
| **Ingress** | External access | HTTPS routing |
| **ConfigMap** | Configuration | URLs, settings |
| **Secret** | Sensitive data | Passwords, keys |
| **Job** | One-time task | Amster config |
| **CronJob** | Scheduled task | DS backups |
| **HPA** | Auto-scaling | Scale based on CPU |
| **PVC** | Persistent storage | DS data |

### **Common Patterns**

**1. Configuration Injection:**
```yaml
env:
  - name: MY_CONFIG
    valueFrom:
      configMapKeyRef:
        name: my-config
        key: my-key
```

**2. Secret Injection:**
```yaml
env:
  - name: MY_PASSWORD
    valueFrom:
      secretKeyRef:
        name: my-secret
        key: password
```

**3. Volume Mounting:**
```yaml
volumeMounts:
  - name: my-volume
    mountPath: /path/in/container

volumes:
  - name: my-volume
    secret:
      secretName: my-secret
```

**4. Health Checks:**
```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 60
  periodSeconds: 30
```

**5. Resource Limits:**
```yaml
resources:
  requests:
    memory: "2Gi"
    cpu: "1000m"
  limits:
    memory: "4Gi"
    cpu: "2000m"
```

---

## 🎓 Learning Path

**For beginners, study in this order:**

1. **Start with simple resources:**
   - `serviceaccount.yaml`
   - `platform-config-configmap.yaml`
   - `platform-secrets.yaml`

2. **Understand workloads:**
   - `admin-ui-deployment.yaml` (simplest)
   - `am-deployment.yaml` (more complex)
   - `ds-idrepo-statefulset.yaml` (most complex)

3. **Learn networking:**
   - `am-service.yaml`
   - `am-ingress.yaml`

4. **Study advanced topics:**
   - `secret-agent-config.yaml`
   - `ds-snapshot-cronjob.yaml`
   - `am-hpa.yaml`

5. **Understand RBAC:**
   - `ds-snapshot-rbac-*.yaml`

---

## 🔍 Quick Reference

**Find a specific configuration:**

| What you need | File to check |
|---------------|---------------|
| AM password | `platform-secrets.yaml` |
| AM replicas | `am-deployment.yaml` |
| AM URL | `platform-config-configmap.yaml` |
| AM ingress path | `am-ingress.yaml` |
| DS storage size | `ds-idrepo-statefulset.yaml` |
| DS backup schedule | `ds-snapshot-cronjob.yaml` |
| Keystore generation | `secret-agent-config.yaml` |
| TLS certificate | `platform-issuer.yaml`, `ds-certificates.yaml` |
| Auto-scaling settings | `*-hpa.yaml` |
| Resource limits | `*-deployment.yaml` or `*-statefulset.yaml` |

---

## 💡 Pro Tips

1. **Use `kubectl explain` to learn about resources:**
   ```bash
   kubectl explain deployment
   kubectl explain deployment.spec.template.spec.containers
   ```

2. **Validate templates before deploying:**
   ```bash
   helm template ./chart -f values.yaml | kubectl apply --dry-run=client -f -
   ```

3. **See what Helm will create:**
   ```bash
   helm template my-release ./chart -f values.yaml > output.yaml
   ```

4. **Debug template rendering:**
   ```bash
   helm install --debug --dry-run my-release ./chart -f values.yaml
   ```

5. **Check actual values used:**
   ```bash
   helm get values my-release
   ```

This guide should help you understand every template in the ForgeRock Identity Platform Helm chart!
