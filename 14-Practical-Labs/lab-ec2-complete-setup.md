# Practical 1: Complete EC2 Setup and Terminal Connection

> **End-to-End Implementation Guide**: From an empty AWS account in `us-east-1` to a custom VPC, public subnet, Internet Gateway, route table, least-privilege Security Group, key pair, running EC2 instance with User Data, and verified SSH (Windows PowerShell + Linux/macOS), EC2 Instance Connect, and AWS Systems Manager Session Manager connections.

---

## 1. Architecture & Network Path

```mermaid
flowchart LR
    Admin["Operator Workstation (Windows / Linux / macOS)"] -->|"TCP 22 (SSH) from <MY_IP>/32 OR HTTPS 443 (SSM)"| IGW["Internet Gateway (IGW)"]
    IGW -->|"Public Route Table: 0.0.0.0/0 -> IGW"| PubSub["Public Subnet (10.20.1.0/24, us-east-1a)"]
    PubSub -->|"Security Group: Inbound TCP 22 from <MY_IP>/32"| ENI["EC2 Primary ENI + Public IP"]
    ENI --> EC2["Amazon EC2 Instance (Amazon Linux 2023 / Ubuntu) + EBS gp3"]
    EC2 -.->|"SSM Agent Outbound TCP 443"| SSM["AWS Systems Manager Session Manager (No Port 22 Needed)"]
```

### Key Architectural Concepts Explained
- **Why `ec2-user` vs `ubuntu`?**
  - **Amazon Linux 2 / Amazon Linux 2023** official AMIs provision the default administrative user `ec2-user`.
  - **Ubuntu** official AMIs provision `ubuntu`.
  - **RHEL** uses `ec2-user` or `cloud-user`; **Debian** uses `admin`; **CentOS** uses `centos`.
  - Connecting with the wrong username immediately triggers `Permission denied (publickey)` even if your `.pem` key is completely valid!
- **What does the `.pem` file do?**
  - AWS uses asymmetric RSA or ED25519 key pairs. AWS injects the **public key** into `/home/<user>/.ssh/authorized_keys` during first boot (via `cloud-init` reading Instance Metadata).
  - You keep the **private key (`.pem`)** locally. During SSH handshake, your SSH client proves possession of the private key by signing a server challenge—never transmitting the private key across the wire.
- **What does the Public IP do?**
  - Every EC2 instance has a **Private IPv4** inside the subnet CIDR (e.g., `10.20.1.15`). If launched in a public subnet with auto-assign public IP (or attached Elastic IP), AWS maps a **Public IPv4** at the **Internet Gateway** via stateless 1:1 NAT. Inside the OS (`ip addr`), the Linux kernel only sees the private IP!
- **Why a Private Subnet EC2 CANNOT be directly SSH-connected from the internet**:
  1. It has no public IPv4 address (and even if assigned one, its subnet's Route Table lacks a `0.0.0.0/0 -> igw-<id>` route, so return packets cannot route back through the IGW).
  2. To reach a private EC2 instance, use **AWS Systems Manager Session Manager** (outbound HTTPS `443` via NAT Gateway or SSM VPC Endpoints—no public IP, no port 22!) or a **Bastion Host / EC2 Instance Connect Endpoint**.

---

## 2. Step-by-Step AWS Console Implementation (Steps 1–17)

### Step 1–5: Create VPC, Public Subnet, IGW, Route Table & Association
1. Sign in to AWS Management Console and verify top-right region is **`N. Virginia (us-east-1)`**.
2. Search **VPC** -> click **Your VPCs** -> **Create VPC**:
   - Select **VPC only**, Name tag: `lab1-vpc`, IPv4 CIDR: `10.20.0.0/16` -> **Create VPC**.
   - Select `lab1-vpc` -> **Actions** -> **Edit VPC settings** -> check **Enable DNS hostnames** and **Enable DNS resolution** -> **Save**.
3. Navigate to **Subnets** -> **Create subnet**:
   - VPC ID: `lab1-vpc`, Subnet name: `lab1-public-1a`, AZ: `us-east-1a`, IPv4 CIDR: `10.20.1.0/24` -> **Create subnet**.
   - Select `lab1-public-1a` -> **Actions** -> **Edit subnet settings** -> enable **Auto-assign public IPv4 address** -> **Save**.
4. Navigate to **Internet gateways** -> **Create internet gateway** (`lab1-igw`) -> **Actions** -> **Attach to VPC** -> select `lab1-vpc`.
5. Navigate to **Route tables** -> **Create route table** (`lab1-public-rt`, VPC `lab1-vpc`):
   - Open **Routes** tab -> **Edit routes** -> **Add route**: Destination `0.0.0.0/0`, Target **Internet Gateway** -> select `lab1-igw` -> **Save changes**.
   - Open **Subnet associations** tab -> **Edit subnet associations** -> check `lab1-public-1a` -> **Save associations**.

### Step 6–7: Create Security Group (Port 22 from Your IP Only)
6. In **VPC** (or **EC2**) -> **Security Groups** -> **Create security group**:
   - Name: `lab1-ec2-sg`, Description: `Allow SSH from admin IP and HTTP test`, VPC: `lab1-vpc`.
   - **Inbound rules**:
     - Type: `SSH` (TCP `22`), Source: **My IP** (populates `<YOUR_PUBLIC_IP>/32`).
     - *(Optional web test)* Type: `HTTP` (TCP `80`), Source: **My IP** (or `0.0.0.0/0` only if intentionally hosting public web page).
   - **Outbound rules**: Keep default `All traffic` (`0.0.0.0/0`) so `dnf`/`apt` updates work.
   - Click **Create security group**.

### Step 8–9: Create Key Pair
7. Search **EC2** -> **Network & Security** -> **Key Pairs** -> **Create key pair**:
   - Name: `lab1-key`, Key pair type: `RSA` (or `ED25519`), Private key file format: **`.pem`** (for OpenSSH on Windows 10/11 PowerShell, Linux, macOS; use `.ppk` only for legacy PuTTY).
   - Save `lab1-key.pem` into a secure private folder (e.g., `C:\Users\<USER>\Documents\pem-aws\lab1-key.pem` or `~/.ssh/lab1-key.pem`). **NEVER put `.pem` files inside a GitHub repo!**

### Step 10–17: Launch EC2 Instance & Verify Status Checks
8. Navigate to **EC2** -> **Instances** -> **Launch instances**.
9. **Name and tags**: `lab1-web-ec2`.
10. **Application and OS Images (AMI)**: Choose **Amazon Linux 2023 AMI** (64-bit x86).
11. **Instance type**: Choose `t3.micro` or `t2.micro` (Free Tier eligible / low Cost Ratio `[CR]`).
12. **Key pair (login)**: Select `lab1-key`.
13. **Network settings** -> click **Edit**:
    - VPC: `lab1-vpc`, Subnet: `lab1-public-1a`, Auto-assign public IP: **Enable**.
    - Firewall (security groups): **Select existing security group** -> choose `lab1-ec2-sg`.
14. **Configure storage**: Keep `8 GiB` `gp3` Root Volume (3,000 IOPS baseline; click **Advanced** -> **Encrypted: Yes** using `aws/ebs` KMS key!).
15. **Advanced details**:
    - Expand **Metadata accessible**: Enabled, **IMDSv2**: Required (recommended security).
    - Expand **User data** (runs once as `root` at first boot) and paste:
      ```bash
      #!/bin/bash
      dnf update -y
      dnf install -y httpd
      systemctl enable --now httpd
      echo "<h1>Odisha Skill Lab 1 EC2 Healthy</h1>" > /var/www/html/index.html
      ```
16. Click **Launch instance** -> click **View all instances**.
17. Wait until **Instance state** = `Running` AND **Status check** = **`2/2 checks passed`** (System status check + Instance status check). Note the **Public IPv4 address** (`<PUBLIC_IP>`).

---

## 3. Complete AWS CLI v2 Implementation (Steps 1–17)

```bash
export AWS_REGION="us-east-1"

# 1-5. Create VPC, Public Subnet, IGW, Route Table
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.20.0.0/16 --region $AWS_REGION \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab1-vpc}]' --query 'Vpc.VpcId' --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-support '{"Value":true}' --region $AWS_REGION
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}' --region $AWS_REGION

IGW_ID=$(aws ec2 create-internet-gateway --region $AWS_REGION \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=lab1-igw}]' --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID --region $AWS_REGION

PUB_SUB_ID=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.20.1.0/24 --availability-zone us-east-1a --region $AWS_REGION \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab1-public-1a}]' --query 'Subnet.SubnetId' --output text)
aws ec2 modify-subnet-attribute --subnet-id $PUB_SUB_ID --map-public-ip-on-launch --region $AWS_REGION

RT_ID=$(aws ec2 create-route-table --vpc-id $VPC_ID --region $AWS_REGION \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab1-public-rt}]' --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $RT_ID --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID --region $AWS_REGION
aws ec2 associate-route-table --route-table-id $RT_ID --subnet-id $PUB_SUB_ID --region $AWS_REGION

# 6-7. Create Security Group allowing SSH only from your current public IP
MY_IP=$(curl -s https://checkip.amazonaws.com)
SG_ID=$(aws ec2 create-security-group --group-name lab1-ec2-sg --description "Lab1 SSH from admin IP" --vpc-id $VPC_ID --region $AWS_REGION --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr "${MY_IP}/32" --region $AWS_REGION

# 8-9. Create Key Pair and lock down file permissions (Linux/macOS example)
aws ec2 create-key-pair --key-name lab1-key --key-type rsa --query 'KeyMaterial' --output text --region $AWS_REGION > lab1-key.pem
chmod 400 lab1-key.pem

# 10-15. Fetch latest Amazon Linux 2023 AMI ID via SSM Public Parameter and Launch EC2
AMI_ID=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --region $AWS_REGION --query 'Parameter.Value' --output text)

INSTANCE_ID=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t3.micro \
  --key-name lab1-key \
  --subnet-id $PUB_SUB_ID \
  --security-group-ids $SG_ID \
  --associate-public-ip-address \
  --metadata-options "HttpTokens=required,HttpEndpoint=enabled" \
  --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":8,"VolumeType":"gp3","Encrypted":true}}]' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab1-web-ec2}]' \
  --region $AWS_REGION --query 'Instances[0].InstanceId' --output text)

# 16-17. Wait for Running + 2/2 Status Checks and fetch Public IP
aws ec2 wait instance-status-ok --instance-ids $INSTANCE_ID --region $AWS_REGION
PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID --region $AWS_REGION --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "Ready! Connect using: ssh -i lab1-key.pem ec2-user@${PUBLIC_IP}"
```

---

## 4. Connecting via Terminal (Steps 18–20)

### A. Linux / macOS Terminal
1. OpenSSH refuses private keys readable by group/others (`UNPROTECTED PRIVATE KEY FILE!`). Lock permissions to owner read-only (`400`):
   ```bash
   chmod 400 ~/keys/lab1-key.pem
   ssh -i ~/keys/lab1-key.pem ec2-user@<PUBLIC_IP>
   ```
   *(For Ubuntu AMIs, replace `ec2-user` with `ubuntu`.)*

### B. Windows PowerShell (Built-in OpenSSH Client)
Windows NTFS does NOT use `chmod 400`. You must remove inherited permissions and grant Read (`R`) ONLY to your own Windows user via `icacls`:

```powershell
$KeyPath = "C:\Users\R.K Singh\Documents\pem-aws\lab1-key.pem"

# 1. Disable inheritance and remove all existing inherited permissions
icacls $KeyPath /inheritance:r

# 2. Grant Read-only permission exclusively to the current Windows user
icacls $KeyPath /grant:r "$($env:USERNAME):(R)"

# 3. Verify permissions (ONLY your username should appear!)
icacls $KeyPath

# 4. Connect via SSH
ssh -i $KeyPath ec2-user@<PUBLIC_IP>
```

> **Windows SSH Troubleshooting**:
> - *Error `Permissions for 'lab1-key.pem' are too open`*: `SYSTEM` or `Administrators` still has access in `icacls`. Run `icacls $KeyPath /remove "NT AUTHORITY\SYSTEM" "BUILTIN\Administrators" "BUILTIN\Users"` after `/inheritance:r`.
> - *Error `ssh: not recognized`*: Install Windows Optional Feature **OpenSSH Client** (`Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0`).
> - *Path with spaces*: Always wrap `$KeyPath` in quotes: `ssh -i "C:\Users\R.K Singh\Documents\pem-aws\lab1-key.pem" ec2-user@<PUBLIC_IP>`.

---

## 5. Troubleshooting SSH Connection Failures (Steps 21–22)

### Failure 1: `ssh: connect to host <PUBLIC_IP> port 22: Connection timed out`
The TCP SYN packet never received a SYN-ACK. Check in order:
1. **Instance State**: Is instance `running` and `2/2` status checks passed?
2. **Public IP**: Does the instance actually have a Public IPv4 (note: **Stopping and Starting** an EC2 without an Elastic IP changes its Public IP!)?
3. **Security Group**: Does inbound allow TCP `22` from **your current public IP** (`curl -s https://checkip.amazonaws.com`)? Home/mobile ISPs rotate IPs!
4. **Route Table**: Does the subnet's Route Table contain `0.0.0.0/0 -> igw-<id>`?
5. **Network ACL**: Does the subnet NACL allow **Inbound TCP `22`** AND **Outbound TCP `1024-65535`**?
6. **Local Corporate/College Wi-Fi Firewall**: Some campus networks block outbound TCP `22`. Test via **EC2 Instance Connect** or **SSM Session Manager** (HTTPS `443`)!

### Failure 2: `Permission denied (publickey,gssapi-keyex,gssapi-with-mic)`
TCP `22` reached `sshd` on the instance, which rejected the user/key:
1. **Wrong Username**: Using `root` or `ubuntu` on Amazon Linux (`ec2-user`), or `ec2-user` on Ubuntu (`ubuntu`).
2. **Wrong `.pem` Key**: Check key pair name in EC2 Console (`Key pair name` detail) matches your `-i` file. Check fingerprint match: `ssh-keygen -yf lab1-key.pem` vs EC2 Console key fingerprint.
3. **Broken `/home/ec2-user/.ssh/authorized_keys` permissions**: Inspect via EC2 Serial Console or SSM Session Manager (`chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`).

---

## 6. Alternative Access: EC2 Instance Connect & SSM Session Manager (Steps 23–24)

### A. EC2 Instance Connect (Browser / CLI — Ephemeral 60-sec Key)
Supported natively on Amazon Linux 2 / 2023 and Ubuntu 20.04+:
1. **Console**: Select Instance -> **Connect** -> **EC2 Instance Connect** tab -> Verify username `ec2-user` -> **Connect**.
2. **CLI**:
   ```bash
   aws ec2-instance-connect send-ssh-public-key \
     --instance-id $INSTANCE_ID --availability-zone us-east-1a \
     --instance-os-user ec2-user --ssh-public-key file://~/.ssh/id_rsa.pub
   ```
   *(For private subnets without public IP, AWS provides **EC2 Instance Connect Endpoint** so even private instances can be SSH-tunneled without a Bastion or public IP!)*

### B. AWS Systems Manager (SSM) Session Manager (Competition Best Practice — Zero Port 22!)
Required by **WSC2024 Day 2** (which deducts marks if any SG opens SSH port `22`!):
1. Attach an IAM Instance Profile containing managed policy **`AmazonSSMManagedInstanceCore`** (`game-ec2-profile` in WSC2024).
2. Ensure the EC2 instance has outbound TCP `443` access to SSM (via IGW/NAT OR Interface Endpoints `ssm`, `ssmmessages`, `ec2messages`).
3. Verify SSM Agent is preinstalled (default on Amazon Linux 2, AL2023, Ubuntu Snap).
4. Connect from browser (**EC2 -> Connect -> Session Manager**) or terminal:
   ```bash
   # Requires Session Manager plugin installed locally
   aws ssm start-session --target $INSTANCE_ID --region us-east-1
   ```

---

## 7. EC2 Operational Lifecycle (Step 25)

| Action | CLI Command | Private IP | Public IP (Non-EIP) | Elastic IP | EBS Root Volume | Instance Store | Billing |
|---|---|---|---|---|---|---|---|
| **Run / Launch** | `aws ec2 run-instances` | Assigned | Assigned (if enabled) | Attached manually | Created | Allocated | Compute + EBS |
| **Stop** | `aws ec2 stop-instances --instance-ids $INSTANCE_ID` | **Kept** | **RELEASED!** (Changes on Start) | Kept (disassociated unless VPC kept) | **Kept** | **WIPED!** | **EBS only (No EC2 hourly compute)** |
| **Start** | `aws ec2 start-instances --instance-ids $INSTANCE_ID` | **Kept** | **NEW IP assigned** | Kept | **Kept** | Fresh empty | Compute + EBS |
| **Reboot** | `aws ec2 reboot-instances --instance-ids $INSTANCE_ID` | **Kept** | **Kept** | Kept | **Kept** | **Kept** | Uninterrupted |
| **Terminate** | `aws ec2 terminate-instances --instance-ids $INSTANCE_ID` | Released | Released | Detached (charged if idle!) | Deleted (if `DeleteOnTermination=true`) | Wiped | Stops EC2 billing |

---

## 8. Safe Cleanup Order
```bash
aws ec2 terminate-instances --instance-ids $INSTANCE_ID --region $AWS_REGION
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID --region $AWS_REGION
aws ec2 delete-security-group --group-id $SG_ID --region $AWS_REGION
aws ec2 disassociate-route-table --association-id <ASSOC_ID> --region $AWS_REGION
aws ec2 delete-route-table --route-table-id $RT_ID --region $AWS_REGION
aws ec2 delete-subnet --subnet-id $PUB_SUB_ID --region $AWS_REGION
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID --region $AWS_REGION
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID --region $AWS_REGION
aws ec2 delete-vpc --vpc-id $VPC_ID --region $AWS_REGION
aws ec2 delete-key-pair --key-name lab1-key --region $AWS_REGION
```
