# HashiCorp Vault – High Level Design (HLD)

## 1. Overview

This document describes the High Level Design (HLD) for deploying **HashiCorp Vault** using **Ansible automation** across multiple Linux environments such as:

* Amazon Linux 2023
* Ubuntu / Debian
* RedHat / CentOS

The goal of this architecture is to provide a **secure, scalable, and automated secrets management platform** for infrastructure and applications.

Vault will be deployed using an **Ansible Role** which installs, configures, and manages the Vault service across nodes.

---

# 2. Objectives

Key objectives of this architecture:

* Centralized secrets management
* Secure storage of credentials
* Automated deployment via Ansible
* High availability using Vault HA
* Integration with cloud providers (AWS)
* Secure secret access for applications

---

# 3. Architecture Diagram

Example architecture of Vault deployed in AWS.

```mermaid
graph TD

User[DevOps / Admin] -->|API / CLI| LB

LB[Load Balancer]

LB --> V1[Vault Node 1]
LB --> V2[Vault Node 2]
LB --> V3[Vault Node 3]

V1 --> Raft
V2 --> Raft
V3 --> Raft

Raft[(Raft Storage Cluster)]

Apps[Applications / Microservices] -->|Read Secrets| LB

KMS[AWS KMS Auto Unseal]

V1 --> KMS
V2 --> KMS
V3 --> KMS
```

---

# 4. Vault Components

## 4.1 Vault Server

Vault server is responsible for:

* Storing secrets
* Encrypting data
* Handling authentication
* Authorizing requests

Vault exposes an **HTTP API** which applications and users interact with.

Default port:

```
8200
```

---

## 4.2 Storage Backend

Vault requires a backend to store encrypted secrets.

In production environments, the recommended backend is **Raft integrated storage**.

Advantages:

* Built-in clustering
* No external database required
* High availability
* Automatic leader election

Example configuration:

```
storage "raft" {
  path    = "/opt/vault/data"
  node_id = "vault-node-1"
}
```

---

# 5. Vault HA Cluster Design

Vault cluster typically consists of **3 or 5 nodes**.

Example cluster:

```
Vault Node 1 (Leader)
Vault Node 2 (Follower)
Vault Node 3 (Follower)
```

If the leader fails:

* Raft automatically elects a new leader
* Service remains available

---

## HA Cluster Diagram

```mermaid
graph LR

Client --> LB

LB --> V1
LB --> V2
LB --> V3

V1 -->|Raft| V2
V2 -->|Raft| V3
V3 -->|Raft| V1
```

---

# 6. Vault Security Model

Vault uses multiple security layers.

### 6.1 Encryption

Vault encrypts all secrets using:

* AES‑256 encryption

Encryption occurs before storing data in the backend.

---

### 6.2 Seal / Unseal

Vault starts in a **sealed state**.

Sealed Vault cannot:

* Access secrets
* Process requests

Unseal process requires **Shamir Secret Sharing keys**.

Example:

```
5 keys generated
3 required to unseal
```

---

# 7. Auto Unseal using AWS KMS

Instead of manual unseal, production systems use **AWS KMS Auto Unseal**.

Benefits:

* No manual key management
* Automatic startup
* Secure key storage

Architecture:

```mermaid
graph TD

Vault -->|Encrypt/Decrypt| AWSKMS

AWSKMS[(AWS KMS Key)]

Apps --> Vault
```

Example configuration:

```
seal "awskms" {
  region     = "ap-south-1"
  kms_key_id = "example-kms-key-id"
}
```

---

# 8. Authentication Methods

Vault supports multiple authentication methods.

Common methods used in DevOps environments:

| Method     | Use Case                   |
| ---------- | -------------------------- |
| Token      | CLI access                 |
| AppRole    | Application authentication |
| AWS IAM    | EC2 authentication         |
| Kubernetes | Pod authentication         |
| LDAP       | Enterprise user login      |

Example AppRole flow:

```
Application -> Vault
Send RoleID + SecretID
Vault returns client token
```

---

# 9. Secret Engines

Vault provides different secret engines.

| Engine   | Purpose                 |
| -------- | ----------------------- |
| KV       | Key value secrets       |
| AWS      | Dynamic AWS credentials |
| Database | Dynamic DB credentials  |
| PKI      | Certificate generation  |

Example:

```
kv/app/database
```

---

# 10. Application Secret Flow

Typical application flow:

```mermaid
sequenceDiagram

Application->>Vault: Authenticate (AppRole)
Vault-->>Application: Token

Application->>Vault: Request Secret
Vault-->>Application: Return Secret
```

Secrets are never stored in application code.

---

# 11. Ansible Automation Architecture

Vault is deployed using an **Ansible Role**.

Automation responsibilities:

* Install Vault
* Configure repositories
* Deploy configuration
* Start Vault service
* Enable systemd service

Project structure:

```
.
├── inventory
├── site.yml
└── roles
    └── hashicorp_vault
        ├── tasks
        ├── templates
        └── defaults
```

---

# 12. Deployment Flow

Deployment steps:

1. Ansible connects to servers
2. OS type detected
3. Repository configured
4. Vault package installed
5. Vault configuration deployed
6. Vault service started
7. Vault initialized

---

# 13. Health Monitoring

Vault provides health APIs.

Health endpoint:

```
/v1/sys/health
```

Example command:

```
curl http://localhost:8200/v1/sys/health
```

Example response:

```
{
 "initialized": true,
 "sealed": false
}
```

---

# 14. Accessing Vault UI

Vault UI runs on:

```
http://SERVER_IP:8200/ui
```

Used for:

* Managing secrets
* Viewing policies
* Managing authentication

---

# 15. Security Best Practices

Recommended production practices:

* Enable TLS for Vault
* Use Auto Unseal with KMS
* Use HA cluster (3 nodes)
* Restrict network access
* Enable audit logging

---

# 16. Future Improvements

Possible enhancements:

* Multi‑region Vault clusters
* Kubernetes authentication
* Dynamic secrets for databases
* CI/CD integration
* Vault Agent for applications

---

# 17. Summary

This design provides a **secure, scalable, and automated Vault deployment** using Ansible.

Key benefits:

* Automated installation
* Cross‑platform support
* High availability architecture
* Secure secret storage
* Cloud integration

Vault becomes the **central security layer for infrastructure and applications**.

---

**End of HLD Document**
