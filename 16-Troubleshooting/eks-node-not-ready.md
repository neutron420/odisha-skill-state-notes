# Troubleshooting: Amazon EKS Node `NotReady` & Unreachable Pods/Services

- **Symptom**: `kubectl get nodes` displays status `NotReady`, `aws-node` or `coredns` pods fail, or LoadBalancer/Ingress URLs (`2048` game in WSC2024 Day 3 Challenge 7) return timeout/`503`.
- **Diagnosis**: Inspect Node Conditions (`Ready`, `NetworkUnavailable`, `MemoryPressure`, `DiskPressure`), `kube-system` DaemonSets (`aws-node`, `kube-proxy`), EC2 IAM Node Role, Security Groups, and `kubelet` logs via SSM.
- **Diagnostic Commands**:
  ```bash
  aws eks update-kubeconfig --name <CLUSTER> --region us-east-1
  kubectl get nodes -o wide
  kubectl describe node <NODE_NAME>
  kubectl get pods -n kube-system -o wide
  kubectl logs -n kube-system -l k8s-app=aws-node --tail=50
  ```
- **Root Causes & Fixes**:
  1. **`aws-node` (VPC CNI) CrashLoopBackOff**: Node IAM Role missing **`AmazonEKS_CNI_Policy`**, **`AmazonEKSWorkerNodePolicy`**, or **`AmazonEC2ContainerRegistryReadOnly`** -> attach policies and restart `aws-node` DaemonSet (`kubectl rollout restart ds/aws-node -n kube-system`).
  2. **Subnet IP Exhaustion**: Subnet `AvailableIpAddressCount` hit `0` (VPC CNI pre-allocates secondary IPs!) -> free IPs, add secondary CIDR, or enable prefix delegation.
  3. **Broken Node <-> Control Plane Security Groups**: Node SG must permit TCP `443` and `10250` with Cluster SG AND self-referencing all-traffic rule (`Node-SG -> Node-SG`)!
  4. **Missing VPC Endpoints / NAT in Private Subnets**: Nodes cannot register with EKS API or pull `602401143452.dkr.ecr...` images -> add NAT or `eks`, `ec2`, `ecr.api`, `ecr.dkr`, `sts`, `s3` endpoints.
  5. **`kubelet` / `containerd` Stopped**: SSM into EC2 node -> `sudo systemctl status kubelet containerd` -> fix disk/config -> `sudo systemctl restart containerd kubelet`.
  6. **Unreachable Service / Ingress (`2048` game)**: Check `kubectl get svc,ingress -A`, ensure `Service.spec.selector` matches Pod labels, `targetPort` matches `containerPort`, and subnets carry `kubernetes.io/role/elb=1`!
- **Verification**: `kubectl get nodes` shows `Ready` across all nodes, `kube-system` pods are `Running` (`1/1`), and `curl` to Ingress/LoadBalancer returns `200 OK`.
