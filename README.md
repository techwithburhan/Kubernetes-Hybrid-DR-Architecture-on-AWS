<img width="1672" height="941" alt="new-working" src="https://github.com/user-attachments/assets/bbdfdffd-a3f2-4b56-b69a-10f2e8e8604e" />

# 🚀 Hybrid Kubernetes Architecture with Automatic Failover (On-Premises → AWS)

> **High Availability | Disaster Recovery | Automatic Failover | Near-Zero Downtime**

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Architecture Components](#-architecture-components)
- [Prerequisites](#-prerequisites)
- [Part 1: On-Premises Kubernetes Cluster Setup](#-part-1-on-premises-kubernetes-cluster-setup)
- [Part 2: AWS EKS DR Cluster Setup](#-part-2-aws-eks-dr-cluster-setup)
- [Part 3: VPN / Direct Connect Setup](#-part-3-vpn--direct-connect-setup)
- [Part 4: Data Replication Strategy](#-part-4-data-replication-strategy)
- [Part 5: Backup & Restore with Velero/Kasten](#-part-5-backup--restore-with-velerokasten)
- [Part 6: Monitoring & Alerting Stack](#-part-6-monitoring--alerting-stack)
- [Part 7: Route 53 DNS Failover](#-part-7-route-53-dns-failover)
- [Part 8: Automatic Failover Flow](#-part-8-automatic-failover-flow)
- [Part 9: CI/CD with ArgoCD GitOps](#-part-9-cicd-with-argocd-gitops)
- [Part 10: Terraform IaC for AWS](#-part-10-terraform-iac-for-aws)
- [Part 11: Security Best Practices](#-part-11-security-best-practices)
- [Part 12: Cost Optimization](#-part-12-cost-optimization)
- [RTO & RPO Considerations](#-rto--rpo-considerations)
- [Failover Workflow Step-by-Step](#-failover-workflow-step-by-step)
- [Active-Passive vs Active-Active](#-active-passive-vs-active-active)

---

## 🌐 Overview

Ye architecture **On-Premises primary Kubernetes cluster** ko **AWS EKS DR (Disaster Recovery) cluster** ke saath connect karti hai. Agar on-prem cluster fail ho jata hai, to Route 53 automatically traffic AWS par route kar deta hai — **near-zero downtime** ke saath.

### Key Benefits
| Feature | Details |
|---|---|
| ✅ High Availability | Primary + DR cluster always ready |
| ✅ Automatic Failover | Route 53 DNS-based automatic switching |
| ✅ Data Protection | Cross-region S3 + PostgreSQL/MySQL replication |
| ✅ Centralized Monitoring | Prometheus + Grafana + CloudWatch |
| ✅ Cost Optimized | DR cluster uses Spot Instances + small nodes |

---

## 🏗️ Architecture Components

### On-Premises (Primary)
| Tool | Purpose |
|---|---|
| **Rancher** | Multi-cluster Kubernetes management |
| **ArgoCD** | GitOps deployments |
| **Velero** | Backup & Disaster Recovery |
| **Kasten K10** | Data Management |
| **Prometheus + Grafana + Loki** | Monitoring & Logging |
| **Alertmanager** | Alerts & Notifications |
| **NGINX Ingress** | Traffic routing |

### AWS (DR - Standby)
| Service | Purpose |
|---|---|
| **Amazon EKS** | Managed Kubernetes (DR cluster) |
| **Route 53** | DNS Failover |
| **CloudWatch** | Monitoring |
| **EBS / EFS** | Storage |
| **S3** | Backups |
| **ALB (Application Load Balancer)** | Traffic distribution |
| **IAM** | Access Control |
| **AWS Backup** | Backup Management |

---

## ✅ Prerequisites

```bash
# Tools jo aapke machine par install hone chahiye:

# 1. kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# 2. Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# 3. AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install
aws configure  # AWS Access Key + Secret Key daalo

# 4. Terraform
wget https://releases.hashicorp.com/terraform/1.7.0/terraform_1.7.0_linux_amd64.zip
unzip terraform_1.7.0_linux_amd64.zip && sudo mv terraform /usr/local/bin/

# 5. eksctl
curl --silent --location "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin/

# 6. ArgoCD CLI
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd-linux-amd64 && sudo mv argocd-linux-amd64 /usr/local/bin/argocd

# 7. Velero CLI
wget https://github.com/vmware-tanzu/velero/releases/download/v1.12.0/velero-v1.12.0-linux-amd64.tar.gz
tar -xvf velero-v1.12.0-linux-amd64.tar.gz
sudo mv velero-v1.12.0-linux-amd64/velero /usr/local/bin/
```

---

## 🖥️ Part 1: On-Premises Kubernetes Cluster Setup

### Step 1.1 — Rancher Install Karo (Multi-Cluster Management)

```bash
# Rancher ko Docker se install karo (quick setup ke liye)
docker run -d --restart=unless-stopped \
  -p 80:80 -p 443:443 \
  --privileged \
  rancher/rancher:latest

# Ya Helm se Kubernetes par:
helm repo add rancher-latest https://releases.rancher.com/server-charts/latest
helm repo update

kubectl create namespace cattle-system

helm install rancher rancher-latest/rancher \
  --namespace cattle-system \
  --set hostname=rancher.yourdomain.com \
  --set bootstrapPassword=admin
```

### Step 1.2 — Kubernetes Cluster Create Karo (kubeadm)

```bash
# Control Plane Node par:
sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-advertise-address=<YOUR_SERVER_IP>

# kubeconfig set karo
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Flannel CNI install karo
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

# Worker nodes join kare (kubeadm init ke output se token lo)
sudo kubeadm join <CONTROL_PLANE_IP>:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>
```

### Step 1.3 — Storage Class Setup (Longhorn)

```bash
# Longhorn install karo (CSI Driver ke saath)
helm repo add longhorn https://charts.longhorn.io
helm repo update

helm install longhorn longhorn/longhorn \
  --namespace longhorn-system \
  --create-namespace \
  --set defaultSettings.defaultReplicaCount=3

# Default storage class verify karo
kubectl get storageclass
```

### Step 1.4 — NGINX Ingress Controller

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.replicaCount=2 \
  --set controller.nodeSelector."kubernetes\.io/os"=linux

# Verify karo
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

### Step 1.5 — Sample App Deploy Karo

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: web-app
        image: nginx:1.25
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: web-app-service
spec:
  selector:
    app: web-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: ClusterIP
```

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: nginx
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-app-service
            port:
              number: 80
```

```bash
kubectl apply -f deployment.yaml
kubectl apply -f ingress.yaml
```

---

## ☁️ Part 2: AWS EKS DR Cluster Setup

### Step 2.1 — EKS Cluster Create Karo

```bash
# eksctl se cluster create karo (DR region mein — ap-south-1 ya us-east-1)
eksctl create cluster \
  --name eks-dr-cluster \
  --region ap-south-1 \
  --nodegroup-name dr-workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 5 \
  --managed \
  --spot   # Cost optimize karne ke liye Spot instances

# kubeconfig update karo
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name eks-dr-cluster

# Verify karo
kubectl get nodes
kubectl get namespaces
```

### Step 2.2 — AWS Load Balancer Controller Install Karo

```bash
# IAM Policy create karo
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.7.1/docs/install/iam_policy.json

aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json

# OIDC provider associate karo
eksctl utils associate-iam-oidc-provider \
  --region ap-south-1 \
  --cluster eks-dr-cluster \
  --approve

# Service Account create karo
eksctl create iamserviceaccount \
  --cluster=eks-dr-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve

# Helm se install karo
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=eks-dr-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller

kubectl get deployment -n kube-system aws-load-balancer-controller
```

### Step 2.3 — EBS CSI Driver Install Karo

```bash
# EBS CSI Driver ke liye IAM role
eksctl create iamserviceaccount \
  --name ebs-csi-controller-sa \
  --namespace kube-system \
  --cluster eks-dr-cluster \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --approve \
  --role-only \
  --role-name AmazonEKS_EBS_CSI_DriverRole

# EBS CSI addon enable karo
aws eks create-addon \
  --cluster-name eks-dr-cluster \
  --addon-name aws-ebs-csi-driver \
  --service-account-role-arn arn:aws:iam::<ACCOUNT_ID>:role/AmazonEKS_EBS_CSI_DriverRole

# Storage Class create karo
cat <<EOF | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
  encrypted: "true"
EOF
```

---

## 🔒 Part 3: VPN / Direct Connect Setup

### Option A — AWS Site-to-Site VPN (Recommended for beginners)

```bash
# Step 1: Customer Gateway create karo (On-Prem IP)
aws ec2 create-customer-gateway \
  --type ipsec.1 \
  --public-ip <YOUR_ONPREM_PUBLIC_IP> \
  --bgp-asn 65000 \
  --region ap-south-1

# Step 2: Virtual Private Gateway create karo
aws ec2 create-vpn-gateway \
  --type ipsec.1 \
  --region ap-south-1

# VGW ko VPC se attach karo
aws ec2 attach-vpn-gateway \
  --vpn-gateway-id <VGW_ID> \
  --vpc-id <VPC_ID>

# Step 3: VPN Connection create karo
aws ec2 create-vpn-connection \
  --type ipsec.1 \
  --customer-gateway-id <CGW_ID> \
  --vpn-gateway-id <VGW_ID> \
  --options '{"StaticRoutesOnly":true}'

# Step 4: On-Prem Router par VPN configure karo
# (Downloaded configuration file use karo from AWS Console)
```

### Option B — AWS Direct Connect (Production ke liye)

```bash
# Direct Connect ke liye AWS Console ya partner portal use karo
# Minimum 1 Gbps dedicated connection

# Direct Connect Gateway create karo
aws directconnect create-direct-connect-gateway \
  --direct-connect-gateway-name "onprem-to-aws-dcgw" \
  --amazon-side-asn 64512

# VIF (Virtual Interface) create karo — via Console or partner
```

---

## 🗄️ Part 4: Data Replication Strategy

### Step 4.1 — PostgreSQL Streaming Replication

```yaml
# postgresql-primary.yaml (On-Prem)
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-primary
spec:
  serviceName: postgres-primary
  replicas: 1
  selector:
    matchLabels:
      app: postgres-primary
  template:
    metadata:
      labels:
        app: postgres-primary
    spec:
      containers:
      - name: postgres
        image: postgres:15
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        - name: POSTGRES_DB
          value: myapp
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-data
          mountPath: /var/lib/postgresql/data
        - name: postgres-config
          mountPath: /etc/postgresql/postgresql.conf
          subPath: postgresql.conf
  volumeClaimTemplates:
  - metadata:
      name: postgres-data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: longhorn
      resources:
        requests:
          storage: 20Gi
```

```bash
# postgresql.conf mein replication settings add karo
cat >> /etc/postgresql/15/main/postgresql.conf << 'EOF'
wal_level = replica
max_wal_senders = 5
wal_keep_size = 1GB
hot_standby = on
synchronous_commit = local
EOF

# pg_hba.conf mein replica user allow karo
echo "host replication replicator <AWS_VPC_CIDR>/24 md5" >> /etc/postgresql/15/main/pg_hba.conf
```

```bash
# AWS RDS Replica create karo (via CLI)
aws rds create-db-instance-read-replica \
  --db-instance-identifier myapp-rds-replica \
  --source-db-instance-identifier <SOURCE_ARN> \
  --db-instance-class db.t3.medium \
  --availability-zone ap-south-1a \
  --region ap-south-1
```

### Step 4.2 — File Storage with EFS + DataSync

```bash
# EFS File System create karo
aws efs create-file-system \
  --creation-token myapp-efs \
  --encrypted \
  --performance-mode generalPurpose \
  --throughput-mode bursting \
  --region ap-south-1

# DataSync agent on-prem par install karo
# AWS Console → DataSync → Agents → Create Agent
# Agent AMI download karo aur on-prem par deploy karo

# DataSync task create karo
aws datasync create-task \
  --source-location-arn <SOURCE_LOCATION_ARN> \
  --destination-location-arn <EFS_LOCATION_ARN> \
  --name "onprem-to-efs-sync" \
  --options '{"Atime":"BEST_EFFORT","Mtime":"PRESERVE","Uid":"PRESERVE","Gid":"PRESERVE"}'
```

---

## 💾 Part 5: Backup & Restore with Velero/Kasten

### Step 5.1 — S3 Bucket Create Karo (Backups ke liye)

```bash
# Backup ke liye S3 bucket create karo
aws s3 mb s3://myapp-k8s-backups-$(date +%s) --region ap-south-1

# Bucket versioning enable karo
aws s3api put-bucket-versioning \
  --bucket myapp-k8s-backups \
  --versioning-configuration Status=Enabled

# Cross-region replication enable karo (optional but recommended)
aws s3api put-bucket-replication \
  --bucket myapp-k8s-backups \
  --replication-configuration file://replication.json
```

### Step 5.2 — Velero Install Karo (Both Clusters Par)

```bash
# IAM Policy create karo Velero ke liye
cat > velero-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeVolumes",
        "ec2:DescribeSnapshots",
        "ec2:CreateTags",
        "ec2:CreateVolume",
        "ec2:CreateSnapshot",
        "ec2:DeleteSnapshot"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:PutObject",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts"
      ],
      "Resource": ["arn:aws:s3:::myapp-k8s-backups/*"]
    },
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": ["arn:aws:s3:::myapp-k8s-backups"]
    }
  ]
}
EOF

aws iam create-policy \
  --policy-name VeleroPolicy \
  --policy-document file://velero-policy.json

# Velero credentials file create karo
cat > credentials-velero << EOF
[default]
aws_access_key_id=<YOUR_ACCESS_KEY>
aws_secret_access_key=<YOUR_SECRET_KEY>
EOF

# On-Prem cluster par Velero install karo
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.8.0 \
  --bucket myapp-k8s-backups \
  --backup-location-config region=ap-south-1 \
  --snapshot-location-config region=ap-south-1 \
  --secret-file ./credentials-velero

# AWS EKS cluster par bhi same command run karo
# (kubeconfig switch karo pehle)
kubectl config use-context <EKS_CONTEXT>
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.8.0 \
  --bucket myapp-k8s-backups \
  --backup-location-config region=ap-south-1 \
  --snapshot-location-config region=ap-south-1 \
  --secret-file ./credentials-velero
```

### Step 5.3 — Scheduled Backups Configure Karo

```bash
# Har 6 ghante mein backup schedule karo
velero schedule create daily-backup \
  --schedule="0 */6 * * *" \
  --ttl 720h \
  --include-namespaces default,monitoring,ingress-nginx

# Manual backup lena
velero backup create manual-backup-$(date +%Y%m%d) \
  --include-namespaces default

# Backup verify karo
velero backup get
velero backup describe daily-backup-<TIMESTAMP>

# Restore karna ho to:
velero restore create --from-backup daily-backup-<TIMESTAMP>
```

---

## 📊 Part 6: Monitoring & Alerting Stack

### Step 6.1 — Prometheus + Grafana + Loki Install Karo

```bash
# kube-prometheus-stack install karo (Prometheus + Grafana + Alertmanager)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=15d \
  --set alertmanager.enabled=true

# Loki install karo (Logs ke liye)
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set grafana.enabled=false \
  --set prometheus.enabled=false

# Pods verify karo
kubectl get pods -n monitoring
```

### Step 6.2 — Alertmanager Configure Karo

```yaml
# alertmanager-config.yaml
apiVersion: v1
kind: Secret
metadata:
  name: alertmanager-monitoring-kube-prometheus-alertmanager
  namespace: monitoring
stringData:
  alertmanager.yaml: |
    global:
      smtp_smarthost: 'smtp.gmail.com:587'
      smtp_from: 'alerts@yourdomain.com'
      smtp_auth_username: 'alerts@yourdomain.com'
      smtp_auth_password: '<YOUR_EMAIL_PASSWORD>'
    
    route:
      group_by: ['alertname', 'cluster', 'service']
      group_wait: 10s
      group_interval: 10m
      repeat_interval: 12h
      receiver: 'critical-alerts'
      routes:
      - match:
          severity: critical
        receiver: 'critical-alerts'
    
    receivers:
    - name: 'critical-alerts'
      email_configs:
      - to: 'devops-team@yourdomain.com'
        subject: '🚨 ALERT: {{ .GroupLabels.alertname }}'
        body: |
          Alert: {{ .GroupLabels.alertname }}
          Cluster: {{ .GroupLabels.cluster }}
          Details: {{ range .Alerts }}{{ .Annotations.description }}{{ end }}
      slack_configs:
      - api_url: '<YOUR_SLACK_WEBHOOK_URL>'
        channel: '#alerts'
        title: '🚨 {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
```

```bash
kubectl apply -f alertmanager-config.yaml
```

### Step 6.3 — AWS CloudWatch Integration

```bash
# CloudWatch Container Insights enable karo
aws eks create-addon \
  --cluster-name eks-dr-cluster \
  --addon-name amazon-cloudwatch-observability \
  --region ap-south-1

# CloudWatch Agent configure karo
cat > cwagent-configmap.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: cwagentconfig
  namespace: amazon-cloudwatch
data:
  cwagentconfig.json: |
    {
      "logs": {
        "metrics_collected": {
          "kubernetes": {
            "cluster_name": "eks-dr-cluster",
            "metrics_collection_interval": 60
          }
        },
        "force_flush_interval": 5
      }
    }
EOF
kubectl apply -f cwagent-configmap.yaml
```

---

## 🌍 Part 7: Route 53 DNS Failover

### Step 7.1 — Health Check Create Karo

```bash
# On-Prem endpoint ke liye Health Check create karo
aws route53 create-health-check \
  --caller-reference "onprem-health-$(date +%s)" \
  --health-check-config '{
    "IPAddress": "<YOUR_ONPREM_PUBLIC_IP>",
    "Port": 443,
    "Type": "HTTPS",
    "ResourcePath": "/health",
    "FullyQualifiedDomainName": "app.yourdomain.com",
    "RequestInterval": 10,
    "FailureThreshold": 3,
    "MeasureLatency": true
  }'

# Health Check ID note kar lo
```

### Step 7.2 — Failover DNS Records Create Karo

```bash
# Primary Record (On-Prem) — Failover: PRIMARY
aws route53 change-resource-record-sets \
  --hosted-zone-id <YOUR_HOSTED_ZONE_ID> \
  --change-batch '{
    "Changes": [
      {
        "Action": "CREATE",
        "ResourceRecordSet": {
          "Name": "app.yourdomain.com",
          "Type": "A",
          "SetIdentifier": "Primary-OnPrem",
          "Failover": "PRIMARY",
          "TTL": 60,
          "ResourceRecords": [{"Value": "<ONPREM_PUBLIC_IP>"}],
          "HealthCheckId": "<HEALTH_CHECK_ID>"
        }
      }
    ]
  }'

# Secondary Record (AWS EKS) — Failover: SECONDARY
aws route53 change-resource-record-sets \
  --hosted-zone-id <YOUR_HOSTED_ZONE_ID> \
  --change-batch '{
    "Changes": [
      {
        "Action": "CREATE",
        "ResourceRecordSet": {
          "Name": "app.yourdomain.com",
          "Type": "A",
          "SetIdentifier": "Secondary-AWS",
          "Failover": "SECONDARY",
          "AliasTarget": {
            "HostedZoneId": "<ALB_HOSTED_ZONE_ID>",
            "DNSName": "<ALB_DNS_NAME>",
            "EvaluateTargetHealth": true
          }
        }
      }
    ]
  }'
```

### Step 7.3 — Failover Test Karo

```bash
# Health Check status check karo
aws route53 get-health-check-status \
  --health-check-id <HEALTH_CHECK_ID>

# DNS resolution test karo
nslookup app.yourdomain.com 8.8.8.8

# Simulate failure — on-prem service band karo
kubectl scale deployment web-app --replicas=0

# Wait 30 seconds, phir check karo
sleep 30
nslookup app.yourdomain.com 8.8.8.8
# Ab AWS IP resolve hona chahiye
```

---

## ⚡ Part 8: Automatic Failover Flow

Failover exactly is tarah kaam karta hai:

```
1. HEALTH CHECK (Continuous)
   Route 53 har 10 seconds mein on-prem cluster ko check karta hai
   → GET https://app.yourdomain.com/health

2. FAILURE DETECTED
   3 consecutive failures ke baad Route 53 alarm trigger karta hai

3. DNS FAILOVER (Automatic)
   Route 53 automatically DNS → AWS ALB/EKS par switch kar deta hai
   TTL = 60 seconds, isliye propagation fast hota hai

4. TRAFFIC ROUTED TO AWS
   Users automatically AWS ALB par redirect ho jate hain

5. WORKLOADS ACTIVE ON AWS
   EKS cluster workloads start hote hain (Velero se restore ya pre-deployed)

6. DATA AVAILABLE
   Replicated data S3/RDS/EFS se available hota hai
```

### Failover Health Endpoint Create Karo

```yaml
# health-endpoint.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-health-config
data:
  nginx.conf: |
    server {
      listen 80;
      location /health {
        access_log off;
        return 200 '{"status":"healthy","cluster":"onprem"}';
        add_header Content-Type application/json;
      }
    }
```

```bash
kubectl apply -f health-endpoint.yaml
```

---

## 🔄 Part 9: CI/CD with ArgoCD GitOps

### Step 9.1 — ArgoCD Install Karo (Both Clusters)

```bash
# ArgoCD namespace create karo
kubectl create namespace argocd

# ArgoCD install karo
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# ArgoCD UI access karo
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Initial password get karo
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d

# ArgoCD CLI se login karo
argocd login localhost:8080 --username admin --password <PASSWORD>
```

### Step 9.2 — Application Create Karo

```yaml
# argocd-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/yourusername/your-k8s-configs.git
    targetRevision: main
    path: manifests/web-app
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

```bash
kubectl apply -f argocd-app.yaml

# Sync status check karo
argocd app sync web-app
argocd app get web-app
```

### Step 9.3 — Both Clusters par Sync Karo

```bash
# AWS EKS cluster ko ArgoCD mein add karo
argocd cluster add <EKS_CONTEXT_NAME>

# EKS ke liye separate application create karo
argocd app create web-app-eks \
  --repo https://github.com/yourusername/your-k8s-configs.git \
  --path manifests/web-app \
  --dest-server <EKS_SERVER_URL> \
  --dest-namespace default \
  --sync-policy automated
```

---

## 🏗️ Part 10: Terraform IaC for AWS

### Step 10.1 — Project Structure

```
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── modules/
│   ├── eks/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── networking/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── route53/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── terraform.tfvars
```

### Step 10.2 — Main Terraform Files

```hcl
# main.tf
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.23"
    }
  }
  backend "s3" {
    bucket         = "myapp-terraform-state"
    key            = "dr-infrastructure/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraform-state-lock"
    encrypt        = true
  }
}

provider "aws" {
  region = var.aws_region
}

# VPC Module
module "networking" {
  source = "./modules/networking"
  
  vpc_cidr           = "10.1.0.0/16"
  availability_zones = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]
  private_subnets    = ["10.1.1.0/24", "10.1.2.0/24", "10.1.3.0/24"]
  public_subnets     = ["10.1.101.0/24", "10.1.102.0/24", "10.1.103.0/24"]
  
  tags = {
    Environment = "dr"
    Project     = "hybrid-k8s"
  }
}

# EKS Module
module "eks" {
  source = "./modules/eks"
  
  cluster_name    = "eks-dr-cluster"
  cluster_version = "1.29"
  
  vpc_id          = module.networking.vpc_id
  subnet_ids      = module.networking.private_subnet_ids
  
  node_groups = {
    general = {
      instance_types = ["t3.medium"]
      capacity_type  = "SPOT"
      min_size       = 1
      max_size       = 5
      desired_size   = 2
    }
  }
}

# Route53 Module
module "route53" {
  source = "./modules/route53"
  
  domain_name        = var.domain_name
  onprem_ip          = var.onprem_public_ip
  aws_alb_dns        = module.eks.alb_dns_name
  aws_alb_zone_id    = module.eks.alb_zone_id
}
```

```hcl
# modules/networking/main.tf
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = merge(var.tags, { Name = "dr-vpc" })
}

resource "aws_subnet" "private" {
  count             = length(var.private_subnets)
  vpc_id            = aws_vpc.main.id
  cidr_block        = var.private_subnets[count.index]
  availability_zone = var.availability_zones[count.index]
  
  tags = merge(var.tags, {
    Name                              = "private-subnet-${count.index}"
    "kubernetes.io/role/internal-elb" = "1"
  })
}

resource "aws_subnet" "public" {
  count                   = length(var.public_subnets)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnets[count.index]
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true
  
  tags = merge(var.tags, {
    Name                     = "public-subnet-${count.index}"
    "kubernetes.io/role/elb" = "1"
  })
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags   = merge(var.tags, { Name = "dr-igw" })
}

resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id
  tags          = merge(var.tags, { Name = "dr-nat" })
}
```

```hcl
# modules/eks/main.tf
resource "aws_eks_cluster" "main" {
  name     = var.cluster_name
  version  = var.cluster_version
  role_arn = aws_iam_role.cluster.arn
  
  vpc_config {
    subnet_ids              = var.subnet_ids
    endpoint_private_access = true
    endpoint_public_access  = true
    public_access_cidrs     = ["0.0.0.0/0"]
  }
  
  enabled_cluster_log_types = ["api", "audit", "authenticator", "controllerManager", "scheduler"]
  
  encryption_config {
    resources = ["secrets"]
    provider {
      key_arn = aws_kms_key.eks.arn
    }
  }
  
  depends_on = [aws_iam_role_policy_attachment.cluster_AmazonEKSClusterPolicy]
}

resource "aws_eks_node_group" "main" {
  for_each = var.node_groups
  
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = each.key
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = var.subnet_ids
  
  instance_types = each.value.instance_types
  capacity_type  = each.value.capacity_type
  
  scaling_config {
    min_size     = each.value.min_size
    max_size     = each.value.max_size
    desired_size = each.value.desired_size
  }
  
  update_config {
    max_unavailable = 1
  }
  
  labels = {
    role = each.key
  }
}
```

### Step 10.3 — Terraform Commands

```bash
cd terraform/

# Initialize karo
terraform init

# Plan check karo
terraform plan -var-file="terraform.tfvars"

# Apply karo
terraform apply -var-file="terraform.tfvars" -auto-approve

# Specific resource apply karo
terraform apply -target=module.eks -var-file="terraform.tfvars"

# Destroy karna ho to
terraform destroy -var-file="terraform.tfvars"
```

---

## 🛡️ Part 11: Security Best Practices

### Step 11.1 — IAM Roles for Service Accounts (IRSA)

```bash
# IRSA enable karo
eksctl create iamserviceaccount \
  --cluster=eks-dr-cluster \
  --namespace=default \
  --name=app-service-account \
  --attach-policy-arn=arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess \
  --approve

# Service Account verify karo
kubectl get serviceaccount app-service-account -o yaml
```

### Step 11.2 — Network Policies

```yaml
# network-policy.yaml — Default deny all
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: default
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
# Web app ko sirf specific ports allow karo
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-app
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: web-app
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress-nginx
    ports:
    - protocol: TCP
      port: 80
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 5432
```

### Step 11.3 — Secrets Management

```bash
# AWS Secrets Manager mein secrets store karo
aws secretsmanager create-secret \
  --name "myapp/database/password" \
  --description "Database password" \
  --secret-string '{"username":"dbuser","password":"SecurePassword123!"}'

# External Secrets Operator install karo
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
  --namespace external-secrets \
  --create-namespace

# SecretStore create karo
cat <<EOF | kubectl apply -f -
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-secretsmanager
  namespace: default
spec:
  provider:
    aws:
      service: SecretsManager
      region: ap-south-1
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets-sa
EOF
```

### Step 11.4 — TLS Encryption (cert-manager)

```bash
# cert-manager install karo
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true

# Let's Encrypt ClusterIssuer create karo
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@yourdomain.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
EOF
```

---

## 💰 Part 12: Cost Optimization

### Strategy
```
✅ DR Cluster mein small nodes use karo (t3.small/t3.medium)
✅ Non-critical workloads ke liye Spot Instances
✅ Workloads sirf failover par start hote hain (scale to zero normally)
✅ S3 backups ke liye lifecycle policies use karo
✅ Right-size EBS/EFS volumes
✅ Graviton instances EKS mein use karo (cost-performance ratio better)
```

```bash
# S3 Lifecycle Policy (30 din baad Glacier mein move karo)
aws s3api put-bucket-lifecycle-configuration \
  --bucket myapp-k8s-backups \
  --lifecycle-configuration '{
    "Rules": [
      {
        "ID": "move-to-glacier",
        "Status": "Enabled",
        "Filter": {"Prefix": "backups/"},
        "Transitions": [
          {"Days": 30, "StorageClass": "STANDARD_IA"},
          {"Days": 90, "StorageClass": "GLACIER"}
        ],
        "Expiration": {"Days": 365}
      }
    ]
  }'

# EKS Cluster Auto-scaler install karo
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  --namespace kube-system \
  --set autoDiscovery.clusterName=eks-dr-cluster \
  --set awsRegion=ap-south-1
```

---

## ⏱️ RTO & RPO Considerations

| Metric | Target | How Achieved |
|---|---|---|
| **RTO** (Recovery Time Objective) | 5–15 minutes | Route 53 auto-failover + pre-deployed EKS workloads |
| **RPO** (Recovery Point Objective) | 0–5 minutes | Async replication + frequent Velero backups |

```
RTO Breakdown:
- Route 53 Health Check failure detect: ~30 seconds (3 x 10s intervals)
- DNS propagation: ~60 seconds (TTL=60)
- EKS workload start: ~2-5 minutes (if not pre-deployed)
- Total: ~5-7 minutes typically
```

---

## 🔁 Failover Workflow Step-by-Step

```
Step 1:  Route 53 continuously on-prem endpoints monitor karta hai
Step 2:  On-prem server/cluster failure hoti hai
Step 3:  Health check fail hota hai (3 consecutive failures)
Step 4:  Route 53 alert trigger hota hai
Step 5:  DNS failover automatic hota hai → AWS ALB/EKS DNS
Step 6:  Traffic AWS ALB/EKS cluster par route hota hai
Step 7:  EKS par workloads start hote hain (Velero restore ya pre-deployed)
Step 8:  Applications healthy aur available ho jati hain
Step 9:  Users minimal downtime ke saath access karte rehte hain
Step 10: On-prem recover hone par Route 53 manually ya automatically wapas switch karo
```

---

## 🔵🟠 Active-Passive vs Active-Active

| Feature | Active-Passive (Ye Design) | Active-Active (Optional) |
|---|---|---|
| Cost | ✅ Low — DR standby mein hai | ❌ High — dono sides active |
| Complexity | ✅ Simple | ❌ Complex |
| Failover | Automatic via Route 53 | Load balanced by default |
| Near Zero Downtime | ✅ Yes (5-15 min) | ✅ Yes (instant) |
| Data Consistency | Async replication | Global load balancing needed |
| Best For | DR/Backup scenarios | High-traffic, global apps |

---

## 🗂️ Repository Structure

```
hybrid-k8s-failover/
├── README.md
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── terraform.tfvars.example
│   └── modules/
│       ├── eks/
│       ├── networking/
│       └── route53/
├── kubernetes/
│   ├── apps/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── ingress.yaml
│   ├── monitoring/
│   │   ├── prometheus-values.yaml
│   │   └── alertmanager-config.yaml
│   ├── velero/
│   │   └── backup-schedule.yaml
│   └── argocd/
│       └── application.yaml
├── scripts/
│   ├── setup-onprem.sh
│   ├── setup-eks.sh
│   ├── test-failover.sh
│   └── restore.sh
└── docs/
    ├── architecture.png
    ├── failover-runbook.md
    └── cost-estimate.md
```

---

## 🚀 Quick Start (End-to-End)

```bash
# 1. Repo clone karo
git clone https://github.com/yourusername/hybrid-k8s-failover.git
cd hybrid-k8s-failover

# 2. AWS credentials configure karo
aws configure

# 3. Terraform se AWS infra deploy karo
cd terraform/
cp terraform.tfvars.example terraform.tfvars
# terraform.tfvars edit karo apni values ke saath
terraform init && terraform apply

# 4. EKS kubeconfig setup karo
aws eks update-kubeconfig --name eks-dr-cluster --region ap-south-1

# 5. Velero dono clusters par install karo
bash ../scripts/setup-velero.sh

# 6. ArgoCD install karo aur apps sync karo
bash ../scripts/setup-argocd.sh

# 7. Monitoring stack install karo
bash ../scripts/setup-monitoring.sh

# 8. Failover test karo
bash ../scripts/test-failover.sh
```

---

## 📚 Resources & References

- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Velero Documentation](https://velero.io/docs/)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Prometheus Operator](https://prometheus-operator.dev/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/)
- [Route 53 Health Checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-creating.html)

---

## 🤝 Contributing

Pull requests welcome hain! Pehle ek issue open karo changes discuss karne ke liye.

---

## 👨‍💻 Author

Created with ❤️ for learners who want to build production-grade Kubernetes architectures.

> ⭐ **Agar ye helpful laga to star do aur share karo!**

---

*Goal: Achieve Near-Zero Downtime with Automatic Failover and Fast Recovery* 🎯
