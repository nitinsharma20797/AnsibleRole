# HashiCorp Vault – High Level Design (HLD) A detailed documents

## Author Information


| Created by | Created on | Version | Last updated ON | Reviewer    |
|------------|------------|---------|-----------------|-----------------|
| Nitin Sharma    | 10-03-2026 | V 1.0   | 11-03-2026     | Komal Jaiswal    |


---


## 1. Introduction

### What is HashiCorp Vault

**HashiCorp Vault** is a secrets management tool used to securely store and control access to sensitive data such as:

* API keys
* passwords
* certificates
* tokens
* encryption keys

Vault helps organizations centralize secret management and enforce strict access control policies.

Vault follows a **Zero Trust security model**, ensuring that secrets are only accessible by authenticated and authorized users or applications.

---

# 2. Key Components of HashiCorp Vault

Vault architecture consists of several core components.

### 1. Storage Backend

The storage backend is responsible for storing encrypted data.

Common storage backends:

* File storage (for testing)
* Integrated Raft storage
* Consul
* Cloud storage backends

For modern deployments, **Raft integrated storage** is recommended.

---

### 2. Vault Server

The Vault server provides:

* HTTP API
* CLI access
* Web UI
* secret management services

Vault servers can run in:

* **Standalone mode**
* **High Availability (HA) mode**

---

### 3. Secret Engines

Secret engines store and generate secrets.

Common secret engines:

| Engine   | Purpose                      |
| -------- | ---------------------------- |
| KV       | Key value storage            |
| Database | Dynamic database credentials |
| AWS      | Temporary AWS credentials    |
| PKI      | Certificate generation       |

---

### 4. Authentication Methods

Vault supports multiple authentication mechanisms.

Examples:

| Method     | Use case                       |
| ---------- | ------------------------------ |
| Token      | Default authentication         |
| AppRole    | Application authentication     |
| AWS IAM    | EC2 authentication             |
| Kubernetes | Pod authentication             |
| LDAP       | Enterprise user authentication |

---

### 5. Policies

Policies define **access control rules**.

Example:

* Which users can read secrets
* Which applications can write secrets

Vault uses **HCL policy language**.

---

# 3. Uses of HashiCorp Vault

Vault is widely used in DevOps environments for:

### Secret Management

Secure storage of credentials.

Example:

```
Database passwords
API tokens
SSH keys
```

---

### Dynamic Secrets

Vault can generate **temporary credentials**.

Example:

```
Database user created dynamically
Automatically expires after TTL
```

---

### Encryption as a Service

Vault provides APIs for:

* Data encryption
* Data decryption

Applications do not need to manage encryption keys.

---

### Secure CI/CD pipelines

Vault integrates with:

* Kubernetes
* Jenkins
* GitLab CI/CD
* Terraform

---

# 4. Vault Architecture

Vault architecture usually consists of the following components.

```
Client / Application
        |
        |
    Load Balancer
        |
-------------------------
|        |              |
Vault1   Vault2        Vault3
Leader   Standby       Standby
        |
     Raft Storage
```

### Components

* Client / Applications
* Load Balancer
* Vault Cluster
* Storage Backend

---

# 5. Prerequisites for HashiCorp Vault

Before deploying Vault the following requirements must be met.

### Infrastructure Requirements

* Linux servers (Ubuntu / Amazon Linux / RHEL)
* Minimum 2 GB RAM
* Network connectivity between nodes
* Root or sudo access

---

### Software Requirements

Required tools:

```
Ansible
Terraform (optional)
Helm (for Kubernetes deployment)
kubectl
```

---

### Cloud Requirements (AWS)

Required resources:

* VPC
* Private Subnets
* Security Groups
* Load Balancer
* EC2 instances

---

# 6. Installing HashiCorp Vault using Ansible

Vault installation can be automated using **Ansible roles**.

Your role supports:

* Ubuntu
* Amazon Linux

---

## Installation Steps

### Step 1: Create inventory

Example inventory:

```
[vault_nodes]

node1 ansible_host=10.0.1.10
node2 ansible_host=10.0.1.11
node3 ansible_host=10.0.2.12
```

---
### Step 2: Clone the Ansible role 

[Ansible Role for Hashicorp Vault](https://github.com/nitinsharma20797/AnsibleRole/tree/main/Hasicorp_Vault)
### Step 3: Run Ansible Playbook

Run:

```
ansible-playbook -i inventory site.yml
```

This role performs:

* OS detection
* repository setup
* Vault installation
* configuration deployment
* service start

---

### Step 3: Verify Vault

```
vault status
```

Example output:

```
Initialized false
Sealed true
Version 1.x
```

---

# 7. Installing Vault on Kubernetes

Vault can also run inside Kubernetes.

Two common methods are used.

---

## Helm Chart Installation

HashiCorp provides an official Helm chart.

### Add Helm repository

```
helm repo add hashicorp https://helm.releases.hashicorp.com
```

Update repo:

```
helm repo update
```

---

### Install Vault

```
helm install vault hashicorp/vault
```

Verify pods:

```
kubectl get pods
```


---

# 8. When Vault Works Best

Vault performance depends on the environment.

Two main deployment environments:

* Virtual Machines
* Kubernetes

---

# 9. Vault Deployment on VM

VM based deployment is suitable when:

* infrastructure is VM based
* Kubernetes is not used
* simpler architecture required

Example:

```
EC2 instances
Bare metal servers
Private data centers
```

Advantages:

* easier debugging
* stable networking
* simpler setup

---

# 10. Vault Deployment on Kubernetes

Vault is often deployed in Kubernetes environments.

Best suited when:

* microservices architecture
* container based infrastructure
* CI/CD automation

Vault integrates with:

* Kubernetes authentication
* sidecar injection
* dynamic secrets

---

# 11. Comparison: VM vs Kubernetes Deployment


| Category                      | Vault on Virtual Machines (VM)                                                             | Vault on Kubernetes                                                            |
| ----------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| **Deployment Model**          | Installed directly on EC2 or Linux servers using packages or automation tools like Ansible | Deployed as containers inside Kubernetes using Helm charts or operators        |
| **Infrastructure Type**       | Traditional infrastructure (VM / Bare Metal)                                               | Cloud-native containerized infrastructure                                      |
| **Setup Complexity**          | Simple to deploy and configure                                                             | More complex due to Kubernetes dependencies                                    |
| **Operational Overhead**      | Requires manual management of servers, scaling, and upgrades                               | Kubernetes automates scaling, pod recovery, and rolling updates                |
| **Scalability**               | Horizontal scaling requires provisioning additional VMs manually                           | Kubernetes provides automatic scaling with ReplicaSets and StatefulSets        |
| **High Availability (HA)**    | Requires manual configuration using Raft cluster or Consul                                 | Kubernetes manages pod scheduling and can distribute Vault nodes automatically |
| **Networking**                | Traditional networking (Security Groups, VPC, Load Balancer)                               | Kubernetes networking (Services, Ingress, Network Policies)                    |
| **Secret Injection**          | Applications fetch secrets via Vault API or CLI                                            | Secrets can be injected directly into pods via sidecar injector                |
| **Auto Recovery**             | Node failure requires manual recovery or automation scripts                                | Kubernetes automatically recreates failed pods                                 |
| **Load Balancing**            | External load balancer (AWS ALB / NLB / HAProxy)                                           | Kubernetes Service or Ingress controller                                       |
| **Infrastructure Automation** | Managed using tools like Terraform + Ansible                                               | Managed using Helm charts, Operators, and Kubernetes manifests                 |
| **Security Integration**      | Integrated with IAM, LDAP, or other auth systems                                           | Deep integration with Kubernetes service accounts                              |
| **Secret Rotation**           | Fully supported                                                                            | Fully supported                                                                |
| **Maintenance**               | OS patching and upgrades must be handled manually                                          | Kubernetes handles container lifecycle management                              |
| **Resource Utilization**      | Dedicated VM resources                                                                     | Shared cluster resources                                                       |
| **Best Use Case**             | Traditional infrastructure environments                                                    | Microservices and cloud-native platforms                                       |
| **Learning Curve**            | Easier for teams familiar with Linux servers                                               | Requires Kubernetes knowledge                                                  |
| **Cost Efficiency**           | Can be higher due to dedicated VM usage                                                    | More efficient if Kubernetes cluster already exists                            |


---

# 12. Recommended Architecture

Production Vault deployment should include:

* 3 or 5 Vault nodes
* Raft storage
* Load balancer
* TLS encryption
* Auto Unseal (AWS KMS)

---

Example production architecture:

```
ALB
 |
Vault Cluster
 |
Raft Storage
 |
AWS KMS
```

---

# 13. Additional Best Practices

Recommended practices:

* Enable TLS
* Enable audit logging
* Use short TTL tokens
* Implement RBAC policies
* Use Auto Unseal

---

# 14. Conclusion

HashiCorp Vault provides a secure and scalable solution for managing secrets in modern infrastructure environments.

It enables organizations to:

* centralize secrets management
* secure sensitive credentials
* automate access control
* integrate with cloud and container platforms

Vault can be deployed on both **virtual machines and Kubernetes**, making it flexible for various infrastructure architectures.

When properly implemented with **HA clusters, secure networking, and automation tools**, Vault becomes a critical component of enterprise security and DevOps workflows.

---

# 15. References


[HashiCorp Vault Official Documentation](https://developer.hashicorp.com/vault/docs)


[HashiCorp Vault Helm Chart](https://developer.hashicorp.com/vault/docs/platform/k8s/helm)


[HashiCorp Vault GitHub](https://github.com/hashicorp/vault)

[Ansible Role for insatallation of Hashicorp vault](https://github.com/nitinsharma20797/AnsibleRole/tree/main/Hasicorp_Vault)

---

