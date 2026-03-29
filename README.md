<div align="center">

# Kubernetes on AWS with Terraform

Fully automated infrastructure for a **kubeadm** Kubernetes cluster on EC2

[![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.0-7B42BC?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![AWS](https://img.shields.io/badge/AWS-EC2%20%2B%20VPC-FF9900?logo=amazon-web-services&logoColor=white)](https://aws.amazon.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.33-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![containerd](https://img.shields.io/badge/containerd-CRI-575757?logo=containerd&logoColor=white)](https://containerd.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[Quick Start](#quick-start) &bull; [Architecture](#architecture) &bull; [Configuration](#configuration) &bull; [Security](#security) &bull; [Cleanup](#cleanup)

</div>

---

## Overview

One `terraform apply` creates a ready-to-initialize **1 master + 2 worker** Kubernetes cluster.
Every node is bootstrapped via **cloud-init** with:

- **containerd** (SystemdCgroup enabled)
- **CNI plugins** v1.3.0
- **crictl** v1.31.0
- **kubeadm / kubelet / kubectl** v1.33

After provisioning you run `kubeadm init` on the master and `kubeadm join` on workers &mdash; cluster is up.

## Architecture

```mermaid
graph TB
    Internet((Internet)) --> IGW

    subgraph VPC ["VPC &nbsp; 10.0.0.0/16"]
        IGW[Internet Gateway] --> RT[Route Table]
        RT --> Subnet

        subgraph Subnet ["Public Subnet &nbsp; 10.0.0.0/24"]
            Master["<b>master-01</b><br/>t3.medium<br/>control plane"]
            W1["<b>worker-01</b><br/>t3.medium"]
            W2["<b>worker-02</b><br/>t3.medium"]
        end

        SG["Security Group<br/>SSH · K8s API · etcd<br/>kubelet · NodePort"]
    end

    Master --- W1
    Master --- W2
    SG -.-> Master
    SG -.-> W1
    SG -.-> W2
```

## Project structure

```
├── provider.tf               # AWS provider & version constraints
├── vpc.tf                    # VPC
├── subnet.tf                 # Public subnet
├── gateway.tf                # Internet gateway
├── routes.tf                 # Route table & subnet association
├── sec-group.tf              # Security group (K8s-specific rules)
├── keypair.tf                # SSH key pair data source
├── ec2.tf                    # EC2 instances + cloud-init + outputs
├── var.tf                    # Input variables
├── terraform.tfvars.example  # Example values (copy to terraform.tfvars)
└── LICENSE
```

## Quick Start

### Prerequisites

| Tool | Version |
|------|---------|
| [Terraform](https://www.terraform.io/downloads) | >= 1.0 |
| [AWS CLI](https://aws.amazon.com/cli/) | >= 2.0 |
| [An EC2 Key Pair](https://console.aws.amazon.com/ec2/home#KeyPairs:) | &mdash; |

### 1. Clone & configure

```bash
git clone https://github.com/kharaazyan/k8s-IaC-AWS.git
cd k8s-IaC-AWS

cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars — set aws_access_key, aws_secret_key, key_pair_name
```

### 2. Deploy infrastructure

```bash
terraform init
terraform plan          # review what will be created
terraform apply         # type "yes" to confirm
```

Terraform outputs the public/private IPs of all three nodes when done.

### 3. Initialize Kubernetes

```bash
# SSH into the master node
ssh -i your-key.pem ubuntu@$(terraform output -raw public-ip-master-01)

# Initialize the control plane
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

# Set up kubectl
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Deploy Flannel CNI
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml
```

### 4. Join worker nodes

```bash
# On the master — generate a join command:
sudo kubeadm token create --print-join-command

# SSH into each worker and run it:
ssh -i your-key.pem ubuntu@$(terraform output -raw public-ip-worker-01)
sudo kubeadm join <master-private-ip>:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>

# Repeat for worker-02
```

### 5. Verify

```bash
kubectl get nodes -o wide

# NAME        STATUS   ROLES           AGE   VERSION
# master-01   Ready    control-plane   5m    v1.33.x
# worker-01   Ready    <none>          2m    v1.33.x
# worker-02   Ready    <none>          1m    v1.33.x
```

## Configuration

All variables live in `var.tf` with sensible defaults. Override them in `terraform.tfvars`:

| Variable | Default | Description |
|----------|---------|-------------|
| `aws_region` | `eu-central-1` | AWS region |
| `instance_type` | `t3.medium` | EC2 instance type for all nodes |
| `ami_id` | `ami-02003f9f0fde924ea` | Ubuntu 22.04 LTS (eu-central-1) |
| `key_pair_name` | `secret-key` | Your EC2 key pair name |
| `volume_size` | `10` | Root EBS volume size (GB) |
| `volume_type` | `gp3` | Root EBS volume type |
| `vpc_cidr` | `10.0.0.0/16` | VPC CIDR block |
| `pub_subnet_cidr` | `10.0.0.0/24` | Public subnet CIDR |
| `allowed_ssh_ips` | `["0.0.0.0/0"]` | CIDRs allowed to SSH (port 22) |
| `allowed_api_ips` | `["0.0.0.0/0"]` | CIDRs allowed to K8s API (port 6443) |
| `environment` | `development` | Environment tag |

> **Changing `ami_id`?** The cloud-init script assumes Ubuntu/Debian (uses `apt-get`). Pick an Ubuntu AMI for your target region from the [Ubuntu Cloud Images](https://cloud-images.ubuntu.com/locator/ec2/) page.

## Security

> **Defaults are for development.** Before going to production, lock down the access.

### What's already in place

- AWS credentials marked `sensitive = true` &mdash; never stored in state output
- `.gitignore` excludes `*.tfvars`, `*.tfstate*`, `.terraform/`
- Internal K8s ports (etcd 2379-2380, kubelet 10250, kube-proxy 10256) restricted to cluster nodes (`self = true`)
- A commented-out production security group template in `sec-group.tf`

### Security group ports

| Port | Protocol | Source | Purpose |
|------|----------|--------|---------|
| 22 | TCP | `allowed_ssh_ips` | SSH |
| 6443 | TCP | `allowed_api_ips` | Kubernetes API |
| 2379-2380 | TCP | self | etcd |
| 8472 | UDP | self | Flannel VXLAN (cross-node pod networking) |
| 10250 | TCP | self | Kubelet API |
| 10256 | TCP | self | kube-proxy health |
| 10257 | TCP | self | kube-controller-manager |
| 10259 | TCP | self | kube-scheduler |
| 30000-32767 | TCP/UDP | `0.0.0.0/0` | NodePort services |
| ICMP | ICMP | `0.0.0.0/0` | Ping / diagnostics |

### Production hardening checklist

- [ ] Set `allowed_ssh_ips` and `allowed_api_ips` to your own CIDRs
- [ ] Use IAM instance roles instead of access keys
- [ ] Move workers to a private subnet with a NAT gateway
- [ ] Enable VPC Flow Logs and CloudTrail
- [ ] Enable EBS encryption at rest
- [ ] Restrict or remove NodePort range if using a load balancer

## Adding more workers

Copy any worker block in `ec2.tf`, change the hostname and resource name, add an output, then:

```bash
terraform plan    # verify only 1 new instance
terraform apply

# SSH in, run the kubeadm join command
```

## Cleanup

```bash
terraform destroy   # removes all AWS resources
```

## License

[MIT](LICENSE)
