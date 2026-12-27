# Bonus Lab 9: Complete Amazon EKS & Kubernetes Setup

> **End-to-End EKS Deployment Guide**: Provisioning an **Amazon EKS Control Plane**, adding **Managed Node Groups** in private subnets, configuring `kubectl`, deploying an application with `Deployment` + `Service`, exposing HTTP traffic, diagnosing **`NotReady` worker nodes** (WSC2024 Day 3 Challenge 7!), and enabling **Karpenter** autoscaling (Challenge 11). *(Note: Remember EKS is explicitly prohibited in WSC2024 Day 2, while heavily tested on Day 3!)*

---

## 1. Architecture Diagram

```mermaid
flowchart TB
    Admin["Admin CLI (kubectl / eksctl)"] -->|"HTTPS 443"| CP["Amazon EKS Control Plane (AWS-Managed Multi-AZ)"]
    CP <-->|"ENI Cross-Account + Port 443 / 10250"| Nodes
    subgraph VPC["VPC (Private Subnets 1a & 1b)"]
        Nodes["EKS Managed Node Group / Karpenter EC2 Nodes"]
        Pods["Kubernetes Pods (App + CoreDNS + vpc-cni aws-node + kube-proxy)"]
        Nodes --> Pods
    end
    Ingress["ALB (AWS Load Balancer Controller)"] -->|"Target IP -> Pods"| Pods
    Nodes -->|"Pull Images"| ECR["Amazon ECR"]
```

---

## 2. Step-by-Step Implementation (AWS CLI + `eksctl` + `kubectl`)

### Prerequisites
- Local tools: `aws` CLI v2, `kubectl`, and `eksctl` (or Terraform/CloudFormation).
- VPC with Public + Private Subnets tagged cleanly for Kubernetes ELB discovery:
  - Public subnets: `kubernetes.io/role/elb = 1`
  - Private subnets: `kubernetes.io/role/internal-elb = 1`
  - Shared/Owned cluster tag: `kubernetes.io/cluster/<CLUSTER_NAME> = shared` (or `owned`).

### Step 1: Create IAM Roles (EKS Cluster Role & Node Group Role)
```bash
# 1. EKS Cluster Service Role
cat > eks-cluster-trust.json << 'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"eks.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name EksClusterRole --assume-role-policy-document file://eks-cluster-trust.json
aws iam attach-role-policy --role-name EksClusterRole --policy-arn arn:aws:iam::aws:policy/AmazonEKSClusterPolicy

# 2. EKS Worker Node Role (Missing ANY of these 3 causes NotReady or ImagePullBackOff!)
cat > eks-node-trust.json << 'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name EksNodeRole --assume-role-policy-document file://eks-node-trust.json
aws iam attach-role-policy --role-name EksNodeRole --policy-arn arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy
aws iam attach-role-policy --role-name EksNodeRole --policy-arn arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
aws iam attach-role-policy --role-name EksNodeRole --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
aws iam attach-role-policy --role-name EksNodeRole --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
```

### Step 2: Create EKS Cluster & Managed Node Group
```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)

aws eks create-cluster \
  --name odisha-eks-cluster \
  --kubernetes-version 1.30 \
  --role-arn arn:aws:iam::${ACCOUNT_ID}:role/EksClusterRole \
  --resources-vpc-config subnetIds=${PRIV_SUB_A},${PRIV_SUB_B},${PUB_SUB_A},${PUB_SUB_B},endpointPublicAccess=true,endpointPrivateAccess=true \
  --logging '{"clusterLogging":[{"types":["api","audit","authenticator","controllerManager","scheduler"],"enabled":true}]}' \
  --region $AWS_REGION

aws eks wait cluster-active --name odisha-eks-cluster --region $AWS_REGION

aws eks create-nodegroup \
  --cluster-name odisha-eks-cluster \
  --nodegroup-name primary-ng \
  --node-role arn:aws:iam::${ACCOUNT_ID}:role/EksNodeRole \
  --subnets $PRIV_SUB_A $PRIV_SUB_B \
  --instance-types t3.medium \
  --scaling-config minSize=2,maxSize=4,desiredSize=2 \
  --region $AWS_REGION

aws eks wait nodegroup-active --cluster-name odisha-eks-cluster --nodegroup-name primary-ng --region $AWS_REGION
```

### Step 3: Update `kubeconfig` & Deploy Workload
```bash
aws eks update-kubeconfig --name odisha-eks-cluster --region $AWS_REGION
kubectl get nodes -o wide
kubectl get pods -A

# Deploy sample 2048/nginx app & LoadBalancer Service
cat > app-deploy.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "250m"
            memory: "256Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: web-app-svc
spec:
  type: LoadBalancer
  selector:
    app: web-app
  ports:
  - port: 80
    targetPort: 80
EOF
kubectl apply -f app-deploy.yaml
kubectl get svc web-app-svc -w
```

---

## 3. Diagnosing `NotReady` Nodes & Broken Services (WSC2024 Day 3 Challenge 7)
```bash
kubectl get nodes
kubectl describe node <NODE_NAME>        # Look at Conditions (Ready=False, NetworkUnavailable, MemoryPressure)
kubectl get pods -n kube-system -o wide  # Check aws-node (VPC CNI), coredns, kube-proxy!
kubectl logs -n kube-system -l k8s-app=aws-node
```
Common root causes of `NotReady` in AWS EKS:
1. **`aws-node` (VPC CNI) CrashLoopBackOff**: Missing `AmazonEKS_CNI_Policy` on Node IAM Role OR subnet ran out of free IPv4 addresses!
2. **Broken SG / NACL between Nodes and Control Plane**: Node SG must allow inbound/outbound TCP `443` and `10250` with the Cluster Security Group, and self-referencing all traffic between worker nodes!
3. **`kubelet` / `containerd` stopped on EC2**: Connect via SSM Session Manager (`aws ssm start-session`) and check `sudo systemctl status kubelet` + `journalctl -u kubelet -xe`.
4. **No NAT Gateway / VPC Endpoints in Private Subnet**: Nodes cannot call `eks` / `ec2` / `ecr` / `sts` APIs.
