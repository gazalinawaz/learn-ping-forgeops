# Architecture Discovery Questionnaire
## Understanding Existing ForgeRock Identity Platform Deployments

This comprehensive questionnaire will help you understand every aspect of an existing ForgeRock deployment. Use this when joining a new team, conducting architecture reviews, or documenting undocumented systems.

---

## 📋 How to Use This Document

1. **Schedule sessions** with different team members (DevOps, Security, Developers, Operations)
2. **Take detailed notes** - reference actual configuration files and values
3. **Request access** to repositories, dashboards, and documentation
4. **Verify answers** by checking actual deployed resources
5. **Document gaps** where answers are unknown or unclear

---

## 🎯 Table of Contents

1. [Infrastructure & Cloud Platform](#infrastructure)
2. [Kubernetes & Container Orchestration](#kubernetes)
3. [ForgeRock Components & Configuration](#forgerock-components)
4. [Secret Management & Security](#secret-management)
5. [Certificate Management](#certificate-management)
6. [Networking & Service Mesh](#networking)
7. [Storage & Persistence](#storage)
8. [Deployment & CI/CD](#deployment)
9. [Monitoring & Observability](#monitoring)
10. [Backup & Disaster Recovery](#backup)
11. [Performance & Scaling](#performance)
12. [Operations & Maintenance](#operations)
13. [Security & Compliance](#security)
14. [Documentation & Knowledge](#documentation)

---

## 🏗️ Infrastructure & Cloud Platform {#infrastructure}

### **Cloud Provider**

**Q1.1:** Which cloud provider are you using?
- [ ] Azure (AKS)
- [ ] AWS (EKS)
- [ ] GCP (GKE)
- [ ] On-premises Kubernetes
- [ ] Other: ___________

**Q1.2:** What is the Azure subscription ID / AWS account ID / GCP project ID?
- **Answer:** ___________
- **How to verify:** `az account show` or check Azure Portal

**Q1.3:** Which region(s) is the platform deployed in?
- **Primary region:** ___________
- **Secondary region (DR):** ___________
- **Reason for region choice:** ___________

**Q1.4:** What resource group / resource hierarchy is used?
- **Resource group name:** ___________
- **Naming convention:** ___________
- **Tags applied:** ___________

### **Virtual Network Architecture**

**Q1.5:** What is the VNet/VPC CIDR range?
- **VNet name:** ___________
- **CIDR:** ___________ (e.g., 10.0.0.0/16)
- **Reference:** Check Azure VNet or `kubectl get nodes -o wide`

**Q1.6:** What subnets exist and what are they used for?
- **AKS/EKS subnet:** ___________ (CIDR: ___________)
- **Private endpoint subnet:** ___________ (CIDR: ___________)
- **Application Gateway subnet:** ___________ (CIDR: ___________)
- **Other subnets:** ___________

**Q1.7:** What Network Security Groups (NSGs) / Security Groups are configured?
- **NSG names:** ___________
- **Inbound rules:** ___________
- **Outbound rules:** ___________
- **Reference:** Azure Portal → NSGs or AWS Security Groups

**Q1.8:** Is there a firewall or network virtual appliance?
- [ ] Azure Firewall
- [ ] AWS Network Firewall
- [ ] Third-party (Palo Alto, Fortinet, etc.)
- [ ] None
- **Configuration:** ___________

**Q1.9:** How is DNS configured?
- **DNS zone:** ___________
- **DNS records for ForgeRock:** ___________
- **Private DNS zones:** ___________
- **Reference:** Azure DNS or Route53

**Q1.10:** Are there any VNet peerings or VPN connections?
- **Peered VNets:** ___________
- **VPN/ExpressRoute:** ___________
- **Purpose:** ___________

---

## ☸️ Kubernetes & Container Orchestration {#kubernetes}

### **Cluster Configuration**

**Q2.1:** What is the Kubernetes cluster name?
- **Cluster name:** ___________
- **How to verify:** `kubectl config current-context`

**Q2.2:** What Kubernetes version is running?
- **Version:** ___________
- **How to verify:** `kubectl version --short`

**Q2.3:** What is the cluster upgrade strategy?
- **Frequency:** ___________
- **Process:** ___________
- **Last upgrade date:** ___________

**Q2.4:** How many node pools exist?
- **Node pool 1:** ___________ (VM size: ___________, count: ___________)
- **Node pool 2:** ___________ (VM size: ___________, count: ___________)
- **How to verify:** `kubectl get nodes` or `az aks nodepool list`

**Q2.5:** What VM sizes are used for nodes?
- **System node pool:** ___________ (e.g., Standard_D4s_v3)
- **User node pool:** ___________ (e.g., Standard_D8s_v3)
- **Reason for choice:** ___________

**Q2.6:** Is cluster autoscaling enabled?
- [ ] Yes
- [ ] No
- **Min nodes:** ___________
- **Max nodes:** ___________
- **Reference:** `az aks show --query agentPoolProfiles[].enableAutoScaling`

**Q2.7:** What CNI plugin is used?
- [ ] Azure CNI
- [ ] Kubenet
- [ ] Calico
- [ ] Cilium
- [ ] Other: ___________
- **How to verify:** `kubectl get pods -n kube-system | grep -i cni`

**Q2.8:** What network policy engine is used?
- [ ] Calico
- [ ] Azure Network Policy
- [ ] Cilium
- [ ] None
- **How to verify:** `kubectl get networkpolicies --all-namespaces`

**Q2.9:** Is a service mesh deployed?
- [ ] Istio
- [ ] Linkerd
- [ ] Consul
- [ ] None
- **Version:** ___________
- **How to verify:** `kubectl get pods -n istio-system`

**Q2.10:** What ingress controller is used?
- [ ] NGINX Ingress Controller
- [ ] Istio Ingress Gateway
- [ ] Azure Application Gateway
- [ ] Traefik
- [ ] Other: ___________
- **How to verify:** `kubectl get ingressclass`

### **Namespaces & Organization**

**Q2.11:** What namespaces are used for ForgeRock?
- **Production:** ___________
- **Staging:** ___________
- **Development:** ___________
- **How to verify:** `kubectl get namespaces`

**Q2.12:** Are there resource quotas on namespaces?
- [ ] Yes
- [ ] No
- **Quotas configured:** ___________
- **How to verify:** `kubectl get resourcequota -n <namespace>`

**Q2.13:** Are there limit ranges configured?
- [ ] Yes
- [ ] No
- **Limits:** ___________
- **How to verify:** `kubectl get limitrange -n <namespace>`

### **RBAC & Access Control**

**Q2.14:** How is Kubernetes RBAC configured?
- **Service accounts used:** ___________
- **Roles/ClusterRoles:** ___________
- **How to verify:** `kubectl get serviceaccounts,roles,rolebindings -n <namespace>`

**Q2.15:** Is Azure AD / AWS IAM integrated with Kubernetes?
- [ ] Yes
- [ ] No
- **Integration method:** ___________
- **Groups mapped:** ___________

**Q2.16:** What permissions do ForgeRock pods have?
- **Service account name:** ___________
- **Permissions:** ___________
- **Reference:** Check `serviceAccountName` in deployments

---

## 🔧 ForgeRock Components & Configuration {#forgerock-components}

### **Deployment Method**

**Q3.1:** How is ForgeRock deployed?
- [ ] Helm charts (ForgeOps)
- [ ] Kustomize
- [ ] Plain YAML manifests
- [ ] Operator
- [ ] Other: ___________

**Q3.2:** If using ForgeOps, which version/branch?
- **ForgeOps version:** ___________
- **Git repository:** ___________
- **Branch/tag:** ___________
- **Reference:** Check `charts/identity-platform/Chart.yaml` for version

**Q3.3:** Where are the Helm charts / manifests stored?
- **Repository URL:** ___________
- **Path:** ___________
- **Access:** ___________

**Q3.4:** What is the Helm release name?
- **Release name:** ___________
- **How to verify:** `helm list -n <namespace>`

**Q3.5:** Where is the `values.yaml` file stored?
- **Location:** ___________
- **Is it in Git?** [ ] Yes [ ] No
- **Sensitive values handling:** ___________

### **ForgeRock Version & Components**

**Q3.6:** What ForgeRock version is deployed?
- **Version:** ___________ (e.g., 7.5.0, 7.4.0)
- **How to verify:** Check image tags in deployments or `Chart.yaml`

**Q3.7:** Which ForgeRock components are deployed?
- [ ] Access Manager (AM)
- [ ] Identity Manager (IDM)
- [ ] Directory Services (DS)
- [ ] Identity Gateway (IG)
- [ ] Admin UI
- [ ] End User UI
- [ ] Login UI
- [ ] Other: ___________

**Q3.8:** How many replicas of each component?
- **AM replicas:** ___________
- **IDM replicas:** ___________
- **DS-IDRepo replicas:** ___________
- **DS-CTS replicas:** ___________
- **IG replicas:** ___________
- **How to verify:** `kubectl get deployments,statefulsets -n <namespace>`

### **Access Manager (AM) Configuration**

**Q3.9:** What is the AM admin URL?
- **URL:** ___________
- **How to access:** ___________

**Q3.10:** What is the AM FQDN (Fully Qualified Domain Name)?
- **FQDN:** ___________
- **Reference:** Check `platform-config` ConfigMap or `values.yaml`

**Q3.11:** What authentication methods are configured in AM?
- [ ] Username/Password
- [ ] OAuth 2.0
- [ ] SAML
- [ ] Social login (Google, Facebook, etc.)
- [ ] Multi-factor authentication (MFA)
- [ ] Other: ___________

**Q3.12:** What session storage is used for AM?
- [ ] DS-CTS (Core Token Service)
- [ ] Client-side sessions
- [ ] Other: ___________

**Q3.13:** What is the AM session timeout?
- **Timeout:** ___________ minutes
- **Where configured:** ___________

**Q3.14:** Are there any custom authentication trees/journeys?
- [ ] Yes
- [ ] No
- **Journey names:** ___________
- **Where stored:** ___________

**Q3.15:** What resource limits are set for AM pods?
- **CPU request:** ___________
- **CPU limit:** ___________
- **Memory request:** ___________
- **Memory limit:** ___________
- **Reference:** Check `am-deployment.yaml` or `kubectl describe pod`

**Q3.16:** What environment variables are set for AM?
- **CATALINA_OPTS:** ___________
- **JAVA_OPTS:** ___________
- **Other:** ___________
- **Reference:** Check deployment YAML or `kubectl describe pod`

**Q3.17:** Is Amster used for configuration?
- [ ] Yes
- [ ] No
- **Amster scripts location:** ___________
- **When does it run:** ___________
- **Reference:** Check `amster-job.yaml`

### **Identity Manager (IDM) Configuration**

**Q3.18:** What is the IDM admin URL?
- **URL:** ___________

**Q3.19:** What is the IDM FQDN?
- **FQDN:** ___________

**Q3.20:** What repository does IDM use?
- [ ] DS (Directory Services)
- [ ] PostgreSQL
- [ ] MySQL
- [ ] Other: ___________

**Q3.21:** What IDM connectors are configured?
- [ ] LDAP connector
- [ ] Database connector
- [ ] REST connector
- [ ] Active Directory connector
- [ ] Other: ___________

**Q3.22:** Are there custom IDM scripts?
- [ ] Yes
- [ ] No
- **Script types:** ___________
- **Where stored:** ___________

**Q3.23:** What is the IDM cluster configuration?
- **Cluster ID:** ___________
- **Clustering enabled:** [ ] Yes [ ] No
- **Reference:** Check `idm-configmap.yaml` → `cluster.json`

### **Directory Services (DS) Configuration**

**Q3.24:** How many DS instances are deployed?
- **DS-IDRepo replicas:** ___________
- **DS-CTS replicas:** ___________
- **How to verify:** `kubectl get statefulset -n <namespace>`

**Q3.25:** What storage size is allocated per DS pod?
- **DS-IDRepo storage:** ___________ GB
- **DS-CTS storage:** ___________ GB
- **How to verify:** `kubectl get pvc -n <namespace>`

**Q3.26:** What storage class is used for DS?
- **Storage class:** ___________
- **Disk type:** ___________ (e.g., Premium SSD, Standard SSD)
- **Reference:** Check `platform-storage.yaml` or PVC spec

**Q3.27:** Is DS replication configured?
- [ ] Yes
- [ ] No
- **Replication topology:** ___________
- **Replication port:** ___________ (default: 8989)

**Q3.28:** What base DNs are configured in DS?
- **User data:** ___________
- **Config data:** ___________
- **Reference:** Check DS pod logs or `ldapsearch`

**Q3.29:** Is LDAPS (LDAP over SSL) enabled?
- [ ] Yes
- [ ] No
- **Certificate source:** ___________
- **Port:** ___________ (default: 1636)

**Q3.30:** What DS backup strategy is used?
- [ ] LDIF export
- [ ] Volume snapshots
- [ ] Both
- [ ] None
- **Backup frequency:** ___________
- **Reference:** Check `ds-snapshot-cronjob.yaml`

**Q3.31:** Are there any DS indexes configured?
- **Custom indexes:** ___________
- **How to verify:** Check DS configuration or `dsconfig list-indexes`

### **Identity Gateway (IG) Configuration**

**Q3.32:** Is Identity Gateway deployed?
- [ ] Yes
- [ ] No

**Q3.33:** What applications does IG protect?
- **Application 1:** ___________
- **Application 2:** ___________
- **Reference:** Check IG configuration files

**Q3.34:** What IG routes are configured?
- **Routes:** ___________
- **Where stored:** ___________

### **UI Components**

**Q3.35:** Which UI components are deployed?
- [ ] Admin UI
- [ ] End User UI
- [ ] Login UI
- [ ] Custom UI
- **Replicas for each:** ___________

**Q3.36:** Are the UIs customized?
- [ ] Yes
- [ ] No
- **Customizations:** ___________
- **Theme location:** ___________

---

## 🔐 Secret Management & Security {#secret-management}

### **Secret Storage Strategy**

**Q4.1:** Where are secrets stored?
- [ ] Azure Key Vault
- [ ] AWS Secrets Manager
- [ ] HashiCorp Vault
- [ ] Kubernetes Secrets only
- [ ] Other: ___________

**Q4.2:** If using Azure Key Vault, what is the vault name?
- **Vault name:** ___________
- **Resource group:** ___________
- **How to verify:** `az keyvault list`

**Q4.3:** How do pods access Key Vault secrets?
- [ ] Secrets Store CSI Driver
- [ ] Azure Key Vault Provider for Secrets Store CSI Driver
- [ ] Managed Identity
- [ ] Service Principal
- [ ] Other: ___________

**Q4.4:** Is the Secrets Store CSI Driver installed?
- [ ] Yes
- [ ] No
- **Version:** ___________
- **How to verify:** `kubectl get pods -n kube-system | grep secrets-store`

**Q4.5:** What Managed Identity is used for Key Vault access?
- **Managed Identity name:** ___________
- **Client ID:** ___________
- **Reference:** Check pod annotations or `SecretProviderClass`

**Q4.6:** What SecretProviderClass resources exist?
- **Names:** ___________
- **Secrets mounted:** ___________
- **How to verify:** `kubectl get secretproviderclass -n <namespace>`

### **ForgeRock Secret Agent**

**Q4.7:** Is ForgeRock Secret Agent deployed?
- [ ] Yes
- [ ] No
- **Version:** ___________
- **How to verify:** `kubectl get pods -n <namespace> | grep secret-agent`

**Q4.8:** Where is the SecretAgentConfiguration defined?
- **File:** ___________
- **Reference:** Check `secret-agent-config.yaml`

**Q4.9:** What secrets does Secret Agent generate?
- [ ] Platform CA
- [ ] Keystores (AM, IDM)
- [ ] Truststores
- [ ] DS passwords
- [ ] Other: ___________
- **Reference:** Check `SecretAgentConfiguration` spec

**Q4.10:** Does Secret Agent sync to Key Vault?
- [ ] Yes
- [ ] No
- **Configuration:** ___________
- **Reference:** Check `appConfig.secretsManager` in SAC

**Q4.11:** What is the Secret Agent Azure vault configuration?
- **Vault name:** ___________
- **Reference:** Check `appConfig.azureVaultName` in SAC

### **Secret Inventory**

**Q4.12:** What Kubernetes Secrets exist for ForgeRock?
- **Secret names:** ___________
- **How to verify:** `kubectl get secrets -n <namespace>`

**Q4.13:** What secrets are in Azure Key Vault?
- **Secret names:** ___________
- **How to verify:** `az keyvault secret list --vault-name <vault-name>`

**Q4.14:** What are the critical passwords/secrets?
- **AM admin password:** ___________ (secret name)
- **DS Directory Manager password:** ___________ (secret name)
- **IDM admin password:** ___________ (secret name)
- **Keystore passwords:** ___________ (secret name)
- **Reference:** Check Key Vault or Kubernetes Secrets

**Q4.15:** What keystores are used?
- **AM keystore:** ___________ (type: ___________)
- **IDM keystore:** ___________ (type: ___________)
- **Reference:** Check `secret-agent-config.yaml`

**Q4.16:** What truststores are configured?
- **Truststore name:** ___________
- **Format:** ___________ (JKS, PEM, etc.)
- **CAs included:** ___________
- **Reference:** Check `secret-agent-config.yaml` → `truststoreImportPaths`

### **Secret Rotation**

**Q4.17:** What is the secret rotation policy?
- **Password rotation frequency:** ___________ days
- **Certificate rotation frequency:** ___________ days
- **Process:** ___________

**Q4.18:** When were secrets last rotated?
- **Last rotation date:** ___________
- **Next scheduled rotation:** ___________

**Q4.19:** What is the process for rotating secrets?
- **Step 1:** ___________
- **Step 2:** ___________
- **Downtime required:** [ ] Yes [ ] No

**Q4.20:** Are there any automated secret rotation jobs?
- [ ] Yes
- [ ] No
- **CronJob names:** ___________
- **How to verify:** `kubectl get cronjobs -n <namespace>`

---

## 🔒 Certificate Management {#certificate-management}

### **Certificate Strategy**

**Q5.1:** What certificate management solution is used?
- [ ] cert-manager
- [ ] Venafi
- [ ] Manual certificate management
- [ ] Let's Encrypt
- [ ] Internal CA
- [ ] Other: ___________

**Q5.2:** Is cert-manager installed?
- [ ] Yes
- [ ] No
- **Version:** ___________
- **How to verify:** `kubectl get pods -n cert-manager`

**Q5.3:** What certificate issuers are configured?
- **Issuer names:** ___________
- **Issuer types:** ___________ (ClusterIssuer, Issuer)
- **How to verify:** `kubectl get clusterissuer,issuer --all-namespaces`

**Q5.4:** If using Venafi, what is the configuration?
- **Venafi TPP URL:** ___________
- **Venafi zone:** ___________
- **Authentication method:** ___________
- **Reference:** Check `platform-issuer.yaml` or ClusterIssuer spec

**Q5.5:** What Certificate resources exist?
- **Certificate names:** ___________
- **How to verify:** `kubectl get certificate -n <namespace>`

### **TLS Certificates**

**Q5.6:** What TLS certificate is used for ingress?
- **Certificate name:** ___________
- **Secret name:** ___________
- **Issuer:** ___________
- **Validity period:** ___________ days
- **Reference:** Check Certificate resource or `kubectl get certificate`

**Q5.7:** What domains are in the TLS certificate?
- **Common Name (CN):** ___________
- **Subject Alternative Names (SANs):** ___________
- **Reference:** Check Certificate spec or `openssl x509 -in cert.pem -text`

**Q5.8:** When does the current certificate expire?
- **Expiry date:** ___________
- **How to verify:** `kubectl describe certificate <name>` or check cert-manager logs

**Q5.9:** What is the certificate renewal process?
- **Automated:** [ ] Yes [ ] No
- **Renewal window:** ___________ days before expiry
- **Reference:** Check Certificate `renewBefore` field

**Q5.10:** Is there a certificate for DS LDAPS?
- [ ] Yes
- [ ] No
- **Certificate name:** ___________
- **Issuer:** ___________
- **Reference:** Check `ds-certificates.yaml`

**Q5.11:** What CA certificates are trusted?
- **Platform CA:** ___________
- **Public CAs:** ___________
- **Reference:** Check truststore configuration

### **Certificate Monitoring**

**Q5.12:** How are certificate expiries monitored?
- [ ] Prometheus alerts
- [ ] Venafi dashboard
- [ ] Manual checks
- [ ] Other: ___________

**Q5.13:** What alerts are configured for certificates?
- **Alert names:** ___________
- **Threshold:** ___________ days before expiry
- **Reference:** Check PrometheusRule or alerting config

---

## 🌐 Networking & Service Mesh {#networking}

### **Ingress Configuration**

**Q6.1:** What ingress resources exist?
- **Ingress names:** ___________
- **How to verify:** `kubectl get ingress -n <namespace>`

**Q6.2:** What is the external IP / DNS for ForgeRock?
- **External IP:** ___________
- **DNS name:** ___________
- **How to verify:** `kubectl get ingress` or `kubectl get svc -n istio-system`

**Q6.3:** What ingress class is used?
- **Ingress class:** ___________
- **Reference:** Check Ingress `spec.ingressClassName`

**Q6.4:** What TLS configuration is on the ingress?
- **TLS enabled:** [ ] Yes [ ] No
- **Secret name:** ___________
- **Reference:** Check Ingress `spec.tls`

**Q6.5:** What ingress annotations are used?
- **Annotations:** ___________
- **Purpose:** ___________
- **Reference:** Check Ingress metadata

### **Service Mesh (Istio)**

**Q6.6:** Is Istio deployed?
- [ ] Yes
- [ ] No
- **Version:** ___________
- **How to verify:** `istioctl version` or `kubectl get pods -n istio-system`

**Q6.7:** What Istio profile is used?
- [ ] default
- [ ] production
- [ ] demo
- [ ] minimal
- [ ] Custom
- **Reference:** Check IstioOperator resource

**Q6.8:** Is automatic sidecar injection enabled?
- [ ] Yes
- [ ] No
- **Namespaces with injection:** ___________
- **How to verify:** `kubectl get namespace -L istio-injection`

**Q6.9:** What Gateway resources are configured?
- **Gateway names:** ___________
- **Hosts:** ___________
- **How to verify:** `kubectl get gateway -n <namespace>`

**Q6.10:** What VirtualService resources exist?
- **VirtualService names:** ___________
- **Routes:** ___________
- **How to verify:** `kubectl get virtualservice -n <namespace>`

**Q6.11:** What DestinationRule resources are configured?
- **DestinationRule names:** ___________
- **Traffic policies:** ___________
- **How to verify:** `kubectl get destinationrule -n <namespace>`

**Q6.12:** Is mTLS enabled in Istio?
- [ ] Yes
- [ ] No
- **Mode:** ___________ (STRICT, PERMISSIVE, DISABLE)
- **Reference:** Check PeerAuthentication resources

**Q6.13:** What PeerAuthentication policies exist?
- **Policy names:** ___________
- **mTLS mode:** ___________
- **How to verify:** `kubectl get peerauthentication -n <namespace>`

**Q6.14:** Are there any AuthorizationPolicy resources?
- [ ] Yes
- [ ] No
- **Policy names:** ___________
- **Rules:** ___________
- **How to verify:** `kubectl get authorizationpolicy -n <namespace>`

**Q6.15:** What is the Istio ingress gateway service type?
- [ ] LoadBalancer
- [ ] NodePort
- [ ] ClusterIP
- **External IP:** ___________
- **How to verify:** `kubectl get svc -n istio-system`

### **Network Policies (Calico)**

**Q6.16:** Are Calico network policies deployed?
- [ ] Yes
- [ ] No
- **How to verify:** `kubectl get networkpolicy --all-namespaces`

**Q6.17:** What is the default network policy?
- [ ] Deny all ingress
- [ ] Deny all egress
- [ ] Allow all
- [ ] Custom
- **Reference:** Check GlobalNetworkPolicy or NetworkPolicy

**Q6.18:** What network policies are configured for ForgeRock?
- **Policy names:** ___________
- **Rules:** ___________
- **How to verify:** `kubectl get networkpolicy -n <namespace>`

**Q6.19:** Are there GlobalNetworkPolicy resources?
- [ ] Yes
- [ ] No
- **Policy names:** ___________
- **How to verify:** `kubectl get globalnetworkpolicy`

**Q6.20:** What traffic is allowed between components?
- **AM → DS:** [ ] Allowed [ ] Denied
- **IDM → DS:** [ ] Allowed [ ] Denied
- **AM → IDM:** [ ] Allowed [ ] Denied
- **Ingress → AM:** [ ] Allowed [ ] Denied
- **Reference:** Check NetworkPolicy rules

### **Service Configuration**

**Q6.21:** What Kubernetes Services exist for ForgeRock?
- **Service names:** ___________
- **Service types:** ___________
- **How to verify:** `kubectl get svc -n <namespace>`

**Q6.22:** What are the service ports?
- **AM service:** Port ___________ → TargetPort ___________
- **IDM service:** Port ___________ → TargetPort ___________
- **DS service:** Port ___________ → TargetPort ___________
- **Reference:** Check Service specs

**Q6.23:** Are any services headless?
- [ ] Yes
- [ ] No
- **Headless services:** ___________
- **Purpose:** ___________
- **Reference:** Check Service `spec.clusterIP: None`

---

## 💾 Storage & Persistence {#storage}

### **Storage Classes**

**Q7.1:** What storage classes are available?
- **Storage class names:** ___________
- **How to verify:** `kubectl get storageclass`

**Q7.2:** What storage class is used for DS?
- **Storage class:** ___________
- **Provisioner:** ___________
- **Disk type:** ___________
- **Reference:** Check PVC or `platform-storage.yaml`

**Q7.3:** What is the reclaim policy?
- [ ] Retain
- [ ] Delete
- **Reference:** Check StorageClass `reclaimPolicy`

**Q7.4:** Is volume expansion allowed?
- [ ] Yes
- [ ] No
- **Reference:** Check StorageClass `allowVolumeExpansion`

### **Persistent Volumes**

**Q7.5:** What Persistent Volume Claims (PVCs) exist?
- **PVC names:** ___________
- **Size:** ___________
- **How to verify:** `kubectl get pvc -n <namespace>`

**Q7.6:** What is the storage size for each DS pod?
- **DS-IDRepo-0:** ___________ GB
- **DS-IDRepo-1:** ___________ GB
- **DS-IDRepo-2:** ___________ GB
- **DS-CTS-0:** ___________ GB
- **How to verify:** `kubectl get pvc -n <namespace>`

**Q7.7:** What is the current storage usage?
- **DS-IDRepo usage:** ___________
- **DS-CTS usage:** ___________
- **How to check:** `kubectl exec <ds-pod> -- df -h /opt/opendj/data`

**Q7.8:** Is there a storage growth plan?
- [ ] Yes
- [ ] No
- **Growth rate:** ___________ GB/month
- **Expansion process:** ___________

### **Volume Snapshots**

**Q7.9:** Is volume snapshot capability enabled?
- [ ] Yes
- [ ] No
- **VolumeSnapshotClass:** ___________
- **How to verify:** `kubectl get volumesnapshotclass`

**Q7.10:** Are there any volume snapshots?
- [ ] Yes
- [ ] No
- **Snapshot names:** ___________
- **How to verify:** `kubectl get volumesnapshot -n <namespace>`

**Q7.11:** What is the snapshot schedule?
- **Frequency:** ___________
- **Retention:** ___________
- **Reference:** Check CronJob or backup configuration

---

## 🚀 Deployment & CI/CD {#deployment}

### **Deployment Process**

**Q8.1:** What CI/CD tool is used?
- [ ] Azure DevOps
- [ ] GitHub Actions
- [ ] GitLab CI
- [ ] Jenkins
- [ ] ArgoCD
- [ ] Flux
- [ ] Other: ___________

**Q8.2:** Where is the CI/CD pipeline defined?
- **Repository:** ___________
- **Pipeline file:** ___________
- **Access:** ___________

**Q8.3:** What are the deployment stages?
- **Stage 1:** ___________
- **Stage 2:** ___________
- **Stage 3:** ___________

**Q8.4:** What environments exist?
- [ ] Development
- [ ] Staging
- [ ] Production
- [ ] Other: ___________

**Q8.5:** What is the deployment frequency?
- **Production:** ___________
- **Staging:** ___________
- **Development:** ___________

**Q8.6:** What is the deployment approval process?
- **Approvers:** ___________
- **Approval gates:** ___________

**Q8.7:** Is GitOps used?
- [ ] Yes
- [ ] No
- **GitOps tool:** ___________
- **Git repository:** ___________

### **Container Images**

**Q8.8:** Where are container images stored?
- [ ] Azure Container Registry (ACR)
- [ ] Docker Hub
- [ ] AWS ECR
- [ ] GCP GCR
- [ ] Other: ___________
- **Registry URL:** ___________

**Q8.9:** What are the image repositories?
- **AM image:** ___________
- **IDM image:** ___________
- **DS image:** ___________
- **Reference:** Check deployment image fields

**Q8.10:** What image tags are used?
- **AM tag:** ___________
- **IDM tag:** ___________
- **DS tag:** ___________
- **Tagging strategy:** ___________

**Q8.11:** Is image scanning enabled?
- [ ] Yes
- [ ] No
- **Scanning tool:** ___________
- **Scan frequency:** ___________

**Q8.12:** Are there any custom images?
- [ ] Yes
- [ ] No
- **Custom images:** ___________
- **Dockerfile location:** ___________

### **Helm Management**

**Q8.13:** What Helm version is used?
- **Version:** ___________
- **How to verify:** `helm version`

**Q8.14:** Where are Helm values files stored?
- **Repository:** ___________
- **Files:** ___________

**Q8.15:** Are there environment-specific values files?
- [ ] Yes
- [ ] No
- **Dev values:** ___________
- **Staging values:** ___________
- **Prod values:** ___________

**Q8.16:** What is the Helm upgrade command used?
- **Command:** ___________
- **Flags:** ___________
- **Reference:** Check CI/CD pipeline or runbook

**Q8.17:** Is Helm diff used before upgrades?
- [ ] Yes
- [ ] No
- **Tool:** ___________

---

## 📊 Monitoring & Observability {#monitoring}

### **Monitoring Stack**

**Q9.1:** What monitoring solution is used?
- [ ] Prometheus + Grafana
- [ ] Azure Monitor
- [ ] AWS CloudWatch
- [ ] Datadog
- [ ] New Relic
- [ ] Other: ___________

**Q9.2:** Is Prometheus deployed?
- [ ] Yes
- [ ] No
- **Namespace:** ___________
- **How to verify:** `kubectl get pods -n <namespace> | grep prometheus`

**Q9.3:** What Prometheus exporters are configured?
- [ ] Node exporter
- [ ] Kube-state-metrics
- [ ] Blackbox exporter
- [ ] Custom exporters
- **How to verify:** `kubectl get servicemonitor,podmonitor --all-namespaces`

**Q9.4:** What ServiceMonitor / PodMonitor resources exist?
- **Names:** ___________
- **Targets:** ___________
- **How to verify:** `kubectl get servicemonitor -n <namespace>`

**Q9.5:** Is Grafana deployed?
- [ ] Yes
- [ ] No
- **URL:** ___________
- **How to access:** ___________

**Q9.6:** What Grafana dashboards exist for ForgeRock?
- **Dashboard names:** ___________
- **Metrics displayed:** ___________

**Q9.7:** Is Azure Monitor / CloudWatch integrated?
- [ ] Yes
- [ ] No
- **Container Insights enabled:** [ ] Yes [ ] No
- **Log Analytics workspace:** ___________

### **Logging**

**Q9.8:** What logging solution is used?
- [ ] Azure Monitor Logs
- [ ] ELK Stack (Elasticsearch, Logstash, Kibana)
- [ ] Loki
- [ ] Splunk
- [ ] Fluentd
- [ ] Other: ___________

**Q9.9:** Where are application logs stored?
- **Storage location:** ___________
- **Retention period:** ___________ days

**Q9.10:** What log aggregation tool is used?
- **Tool:** ___________
- **Configuration:** ___________

**Q9.11:** Are Istio access logs enabled?
- [ ] Yes
- [ ] No
- **Format:** ___________
- **Reference:** Check Istio mesh config

**Q9.12:** What log queries are commonly used?
- **Query 1:** ___________
- **Query 2:** ___________

### **Distributed Tracing**

**Q9.13:** Is distributed tracing enabled?
- [ ] Yes
- [ ] No
- **Tool:** ___________ (Jaeger, Zipkin, etc.)

**Q9.14:** What is the trace sampling rate?
- **Sampling rate:** ___________
- **Reference:** Check Istio mesh config

**Q9.15:** Where are traces stored?
- **Storage:** ___________
- **Retention:** ___________ days

### **Alerting**

**Q9.16:** What alerting tool is used?
- [ ] Prometheus Alertmanager
- [ ] Azure Monitor Alerts
- [ ] PagerDuty
- [ ] Opsgenie
- [ ] Other: ___________

**Q9.17:** What PrometheusRule resources exist?
- **Rule names:** ___________
- **How to verify:** `kubectl get prometheusrule -n <namespace>`

**Q9.18:** What alerts are configured for ForgeRock?
- **Alert 1:** ___________
- **Alert 2:** ___________
- **Alert 3:** ___________

**Q9.19:** What are the alert thresholds?
- **CPU usage:** ___________
- **Memory usage:** ___________
- **Pod restarts:** ___________
- **Certificate expiry:** ___________ days

**Q9.20:** Who receives alerts?
- **Notification channels:** ___________
- **On-call rotation:** ___________

### **Performance Metrics**

**Q9.21:** What are the key performance metrics tracked?
- **Request rate:** ___________
- **Response time:** ___________
- **Error rate:** ___________
- **Availability:** ___________

**Q9.22:** What are the current performance baselines?
- **AM response time:** ___________ ms
- **IDM response time:** ___________ ms
- **DS query time:** ___________ ms

---

## 💾 Backup & Disaster Recovery {#backup}

### **Backup Strategy**

**Q10.1:** What is the backup strategy?
- [ ] LDIF exports
- [ ] Volume snapshots
- [ ] Both
- [ ] None

**Q10.2:** How often are DS backups taken?
- **Frequency:** ___________
- **Reference:** Check CronJob schedule

**Q10.3:** Where are backups stored?
- [ ] Azure Blob Storage
- [ ] AWS S3
- [ ] GCP Cloud Storage
- [ ] On-premises
- [ ] Other: ___________
- **Storage account / bucket:** ___________

**Q10.4:** What is the backup retention policy?
- **Daily backups:** ___________ days
- **Weekly backups:** ___________ weeks
- **Monthly backups:** ___________ months

**Q10.5:** Are backups encrypted?
- [ ] Yes
- [ ] No
- **Encryption method:** ___________

**Q10.6:** What CronJobs exist for backups?
- **CronJob names:** ___________
- **Schedule:** ___________
- **How to verify:** `kubectl get cronjob -n <namespace>`

**Q10.7:** When was the last successful backup?
- **Date:** ___________
- **How to verify:** Check CronJob logs or storage

**Q10.8:** Has a backup restore been tested?
- [ ] Yes
- [ ] No
- **Last test date:** ___________
- **Result:** ___________

### **Disaster Recovery**

**Q10.9:** What is the RTO (Recovery Time Objective)?
- **RTO:** ___________ hours

**Q10.10:** What is the RPO (Recovery Point Objective)?
- **RPO:** ___________ hours

**Q10.11:** Is there a DR site / region?
- [ ] Yes
- [ ] No
- **DR region:** ___________
- **Replication method:** ___________

**Q10.12:** What is the DR failover process?
- **Step 1:** ___________
- **Step 2:** ___________
- **Step 3:** ___________

**Q10.13:** When was the last DR drill?
- **Date:** ___________
- **Result:** ___________

**Q10.14:** Are Kubernetes manifests backed up?
- [ ] Yes
- [ ] No
- **Backup method:** ___________
- **Location:** ___________

**Q10.15:** Is there a runbook for disaster recovery?
- [ ] Yes
- [ ] No
- **Location:** ___________

---

## ⚡ Performance & Scaling {#performance}

### **Auto-scaling**

**Q11.1:** Is Horizontal Pod Autoscaler (HPA) configured?
- [ ] Yes
- [ ] No
- **Components with HPA:** ___________
- **How to verify:** `kubectl get hpa -n <namespace>`

**Q11.2:** What are the HPA settings for AM?
- **Min replicas:** ___________
- **Max replicas:** ___________
- **Target CPU:** ___________
- **Target memory:** ___________
- **Reference:** Check `am-hpa.yaml`

**Q11.3:** What are the HPA settings for IDM?
- **Min replicas:** ___________
- **Max replicas:** ___________
- **Target CPU:** ___________

**Q11.4:** Has auto-scaling been triggered recently?
- [ ] Yes
- [ ] No
- **When:** ___________
- **Reason:** ___________

**Q11.5:** Is Vertical Pod Autoscaler (VPA) used?
- [ ] Yes
- [ ] No
- **Components:** ___________

**Q11.6:** Is cluster autoscaling enabled?
- [ ] Yes
- [ ] No
- **Min nodes:** ___________
- **Max nodes:** ___________

### **Resource Allocation**

**Q11.7:** What are the resource requests for AM?
- **CPU request:** ___________
- **Memory request:** ___________
- **Reference:** Check deployment spec

**Q11.8:** What are the resource limits for AM?
- **CPU limit:** ___________
- **Memory limit:** ___________

**Q11.9:** What are the resource requests/limits for IDM?
- **CPU request/limit:** ___________
- **Memory request/limit:** ___________

**Q11.10:** What are the resource requests/limits for DS?
- **CPU request/limit:** ___________
- **Memory request/limit:** ___________

**Q11.11:** Are there any resource quotas?
- [ ] Yes
- [ ] No
- **Quota values:** ___________

### **Performance Tuning**

**Q11.12:** What JVM settings are used for AM?
- **Heap size:** ___________
- **GC settings:** ___________
- **Reference:** Check `CATALINA_OPTS` or `JAVA_OPTS`

**Q11.13:** What JVM settings are used for IDM?
- **Heap size:** ___________
- **GC settings:** ___________

**Q11.14:** Are there any performance-related ConfigMaps?
- [ ] Yes
- [ ] No
- **ConfigMap names:** ___________
- **Settings:** ___________

**Q11.15:** What connection pool settings are configured?
- **AM → DS connection pool:** ___________
- **IDM → DS connection pool:** ___________

**Q11.16:** Are there any rate limits configured?
- [ ] Yes
- [ ] No
- **Limits:** ___________
- **Where:** ___________

### **Load Testing**

**Q11.17:** Has load testing been performed?
- [ ] Yes
- [ ] No
- **Last test date:** ___________

**Q11.18:** What are the load test results?
- **Peak RPS:** ___________
- **Average response time:** ___________
- **95th percentile:** ___________

**Q11.19:** What is the expected production load?
- **Daily active users:** ___________
- **Peak RPS:** ___________
- **Average RPS:** ___________

---

## 🔧 Operations & Maintenance {#operations}

### **Operational Procedures**

**Q12.1:** Is there a runbook for common operations?
- [ ] Yes
- [ ] No
- **Location:** ___________

**Q12.2:** What is the process for restarting a component?
- **AM restart:** ___________
- **IDM restart:** ___________
- **DS restart:** ___________

**Q12.3:** What is the process for scaling components?
- **Manual scaling:** ___________
- **Automated scaling:** ___________

**Q12.4:** How are configuration changes deployed?
- **Process:** ___________
- **Approval required:** [ ] Yes [ ] No

**Q12.5:** What is the change management process?
- **Change request:** ___________
- **Testing:** ___________
- **Deployment window:** ___________

### **Maintenance Windows**

**Q12.6:** Are there scheduled maintenance windows?
- [ ] Yes
- [ ] No
- **Frequency:** ___________
- **Day/time:** ___________

**Q12.7:** What activities are performed during maintenance?
- **Activity 1:** ___________
- **Activity 2:** ___________

**Q12.8:** How are users notified of maintenance?
- **Notification method:** ___________
- **Advance notice:** ___________ days

### **Troubleshooting**

**Q12.9:** What are the most common issues?
- **Issue 1:** ___________
- **Issue 2:** ___________
- **Issue 3:** ___________

**Q12.10:** What troubleshooting tools are available?
- [ ] kubectl
- [ ] Lens
- [ ] k9s
- [ ] Istioctl
- [ ] Other: ___________

**Q12.11:** Where are troubleshooting guides documented?
- **Location:** ___________

**Q12.12:** What is the escalation process?
- **L1 support:** ___________
- **L2 support:** ___________
- **L3 support:** ___________

### **Health Checks**

**Q12.13:** What health check endpoints exist?
- **AM health:** ___________
- **IDM health:** ___________
- **DS health:** ___________

**Q12.14:** Are there synthetic monitors?
- [ ] Yes
- [ ] No
- **Monitor endpoints:** ___________
- **Frequency:** ___________

**Q12.15:** What is the uptime SLA?
- **SLA:** ___________
- **Current uptime:** ___________

---

## 🛡️ Security & Compliance {#security}

### **Security Posture**

**Q13.1:** What security scanning tools are used?
- [ ] Trivy
- [ ] Aqua Security
- [ ] Twistlock
- [ ] Snyk
- [ ] Other: ___________

**Q13.2:** Are container images scanned for vulnerabilities?
- [ ] Yes
- [ ] No
- **Scan frequency:** ___________
- **Critical vulnerabilities:** ___________

**Q13.3:** Are there any Pod Security Policies / Pod Security Standards?
- [ ] Yes
- [ ] No
- **Policy names:** ___________
- **How to verify:** `kubectl get psp` or check namespace labels

**Q13.4:** What security contexts are used?
- **Run as non-root:** [ ] Yes [ ] No
- **Read-only root filesystem:** [ ] Yes [ ] No
- **Reference:** Check pod security context in deployments

**Q13.5:** Are there any Security Context Constraints (OpenShift)?
- [ ] Yes
- [ ] No
- **SCC names:** ___________

### **Access Control**

**Q13.6:** Who has access to the Kubernetes cluster?
- **Administrators:** ___________
- **Developers:** ___________
- **Operators:** ___________

**Q13.7:** What authentication method is used for kubectl?
- [ ] Azure AD
- [ ] AWS IAM
- [ ] Certificate-based
- [ ] Token-based
- [ ] Other: ___________

**Q13.8:** Are there any privileged pods?
- [ ] Yes
- [ ] No
- **Pod names:** ___________
- **Justification:** ___________

**Q13.9:** What service accounts have elevated permissions?
- **Service account names:** ___________
- **Permissions:** ___________

### **Audit & Compliance**

**Q13.10:** Is Kubernetes audit logging enabled?
- [ ] Yes
- [ ] No
- **Log location:** ___________

**Q13.11:** Is Azure Key Vault audit logging enabled?
- [ ] Yes
- [ ] No
- **Log Analytics workspace:** ___________

**Q13.12:** What compliance frameworks apply?
- [ ] GDPR
- [ ] HIPAA
- [ ] PCI-DSS
- [ ] SOC 2
- [ ] Other: ___________

**Q13.13:** Are there compliance scanning tools?
- [ ] Yes
- [ ] No
- **Tools:** ___________

**Q13.14:** When was the last security audit?
- **Date:** ___________
- **Findings:** ___________

**Q13.15:** Are there any known security issues?
- [ ] Yes
- [ ] No
- **Issues:** ___________
- **Remediation plan:** ___________

### **Data Protection**

**Q13.16:** Is data encrypted at rest?
- [ ] Yes
- [ ] No
- **Encryption method:** ___________

**Q13.17:** Is data encrypted in transit?
- [ ] Yes
- [ ] No
- **TLS version:** ___________

**Q13.18:** Are there data retention policies?
- [ ] Yes
- [ ] No
- **Retention period:** ___________

**Q13.19:** How is PII (Personally Identifiable Information) handled?
- **Storage:** ___________
- **Encryption:** ___________
- **Access control:** ___________

---

## 📚 Documentation & Knowledge {#documentation}

### **Documentation Availability**

**Q14.1:** Where is the architecture documentation?
- **Location:** ___________
- **Last updated:** ___________

**Q14.2:** Is there a network diagram?
- [ ] Yes
- [ ] No
- **Location:** ___________

**Q14.3:** Is there a data flow diagram?
- [ ] Yes
- [ ] No
- **Location:** ___________

**Q14.4:** Are deployment procedures documented?
- [ ] Yes
- [ ] No
- **Location:** ___________

**Q14.5:** Are there runbooks for common tasks?
- [ ] Yes
- [ ] No
- **Location:** ___________

**Q14.6:** Is there an incident response plan?
- [ ] Yes
- [ ] No
- **Location:** ___________

### **Knowledge Transfer**

**Q14.7:** Who are the subject matter experts (SMEs)?
- **Infrastructure:** ___________
- **ForgeRock:** ___________
- **Security:** ___________
- **Operations:** ___________

**Q14.8:** Is there a knowledge base / wiki?
- [ ] Yes
- [ ] No
- **Platform:** ___________
- **URL:** ___________

**Q14.9:** Are there training materials?
- [ ] Yes
- [ ] No
- **Location:** ___________

**Q14.10:** What communication channels are used?
- [ ] Slack
- [ ] Microsoft Teams
- [ ] Email
- [ ] Other: ___________
- **Channels:** ___________

### **Configuration Management**

**Q14.11:** Is infrastructure as code (IaC) used?
- [ ] Yes
- [ ] No
- **Tool:** ___________ (Terraform, ARM, Bicep, etc.)
- **Repository:** ___________

**Q14.12:** Are all configurations in version control?
- [ ] Yes
- [ ] No
- **Git repository:** ___________

**Q14.13:** Is there a configuration management database (CMDB)?
- [ ] Yes
- [ ] No
- **Tool:** ___________

---

## 🔍 ForgeOps-Specific Questions

### **ForgeOps Repository**

**Q15.1:** Which ForgeOps repository version is used?
- **Repository:** https://github.com/ForgeRock/forgeops
- **Branch/Tag:** ___________
- **Commit hash:** ___________
- **Reference:** Check `git log` in forgeops directory

**Q15.2:** Have any ForgeOps templates been customized?
- [ ] Yes
- [ ] No
- **Customized files:** ___________
- **Reason:** ___________

**Q15.3:** What values from `values.yaml` have been overridden?
- **platform.fqdn:** ___________
- **am.replicas:** ___________
- **ds.idrepo.storageSize:** ___________
- **secretAgent.azureVaultName:** ___________
- **Reference:** Check your custom values file

**Q15.4:** Are you using the default ForgeOps images?
- [ ] Yes
- [ ] No
- **Custom images:** ___________

**Q15.5:** What ForgeOps scripts are being used?
- **bin/forgeops:** [ ] Yes [ ] No
- **Custom scripts:** ___________

### **ForgeOps Configuration**

**Q15.6:** What is in the `platform-config` ConfigMap?
- **FQDN:** ___________
- **AM_URL:** ___________
- **IDM_URL:** ___________
- **How to verify:** `kubectl get configmap platform-config -n <namespace> -o yaml`

**Q15.7:** What secrets are defined in `platform-secrets.yaml`?
- **Secret names:** ___________
- **Reference:** Check template file

**Q15.8:** What is configured in `secret-agent-config.yaml`?
- **Secrets generated:** ___________
- **Azure vault name:** ___________
- **Reference:** Check SecretAgentConfiguration

**Q15.9:** Are there any custom ConfigMaps beyond ForgeOps defaults?
- [ ] Yes
- [ ] No
- **ConfigMap names:** ___________

**Q15.10:** Are there any custom init containers?
- [ ] Yes
- [ ] No
- **Purpose:** ___________
- **Reference:** Check deployment specs

---

## ✅ Verification Checklist

After gathering all information, verify the following:

- [ ] Can access Kubernetes cluster (`kubectl get nodes`)
- [ ] Can access ForgeRock UIs (AM, IDM, Admin UI)
- [ ] Can view logs (`kubectl logs`)
- [ ] Can access monitoring dashboards
- [ ] Can access Git repositories
- [ ] Can access Azure Portal / AWS Console
- [ ] Can access Key Vault / Secrets Manager
- [ ] Have documentation access
- [ ] Know who to contact for each area
- [ ] Understand the deployment process
- [ ] Understand the incident response process
- [ ] Know where backups are stored
- [ ] Know the DR procedure

---

## 📊 Summary Template

After completing the questionnaire, create a summary document:

```markdown
# ForgeRock Architecture Summary

## Environment
- **Cloud:** ___________
- **Region:** ___________
- **Kubernetes:** ___________
- **ForgeRock Version:** ___________

## Key URLs
- **AM:** ___________
- **IDM:** ___________
- **Admin UI:** ___________

## Infrastructure
- **Cluster:** ___________
- **Node pools:** ___________
- **Storage:** ___________

## Security
- **Secret storage:** ___________
- **Certificate management:** ___________
- **Network policies:** ___________

## Operations
- **Monitoring:** ___________
- **Logging:** ___________
- **Backup:** ___________

## Contacts
- **Team lead:** ___________
- **On-call:** ___________
- **Escalation:** ___________
```

---

## 🎯 Next Steps

1. **Schedule sessions** with team members to answer questions
2. **Document answers** in this questionnaire
3. **Verify information** by checking actual resources
4. **Create architecture diagrams** based on findings
5. **Identify gaps** in documentation or knowledge
6. **Create action items** for improvements
7. **Share findings** with the team
8. **Keep documentation updated** as changes occur

---

## 📞 Tips for Effective Discovery

1. **Be thorough** - Don't skip questions even if they seem obvious
2. **Verify everything** - Check actual configurations, don't just trust verbal answers
3. **Take screenshots** - Capture important configurations and dashboards
4. **Document assumptions** - Note where information is assumed vs. verified
5. **Ask "why"** - Understand the reasoning behind architectural decisions
6. **Look for inconsistencies** - Flag differences between documentation and reality
7. **Check multiple sources** - Cross-reference information from different team members
8. **Test access** - Ensure you can actually access systems, not just know they exist
9. **Request examples** - Ask for sample commands, queries, or procedures
10. **Follow the data** - Trace how data flows through the system

---

**Last Updated:** March 2026  
**Version:** 1.0  
**Purpose:** Architecture discovery and documentation for ForgeRock Identity Platform deployments
