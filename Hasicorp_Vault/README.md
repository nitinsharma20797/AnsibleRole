
# HashiCorp Vault High Level Design (HLD)

## 1. Overview

This document describes the **High Level Design (HLD)** for deploying **HashiCorp Vault** in a secure and scalable environment using **Ansible automation**. The solution is designed to support DevOps workloads running in cloud environments such as AWS.

Vault is used for:

* Secure storage of secrets
* Dynamic credentials management
* Encryption as a service
* Access control using policies

This design supports both **single-node deployment (for testing)** and **HA cluster deployment using Raft storage**.

---

# 2. Architecture Overview

The architecture consists of the following components:

1. Vault Server Nodes
2. Raft Storage Cluster
3. Vault UI and API
4. Authentication Methods
5. Secret Engines
6. Automation using Ansible

High level flow:

Client/Application -> Vault API -> Authentication -> Policy Validation -> Secret Engine -> Response

---

# 3. Deployment Architecture

## 3.1 Infrastructure Layer

Typical infrastructure layout:

* Cloud Provider: AWS
* Instances: EC2
* OS: Ubuntu / Amazon Linux
* Automation: Ansible

Example cluster:

| Node  | Role           |
| ----- | -------------- |
| node1 | Vault Leader   |
| node2 | Vault Follower |
| node3 | Vault Follower |

Ports used:

| Port | Purpose                     |
| ---- | --------------------------- |
| 8200 | Vault API + UI              |
| 8201 | Vault cluster communication |

---

# 4. Vault Components

## 4.1 Vault Server

Vault server is responsible for:

* Storing secrets
* Encrypting and decrypting data
* Managing access policies

Vault exposes:

* HTTP API
* Web UI
* CLI interface

---

## 4.2 Storage Backend

Vault requires a storage backend.

### Options

| Backend | Use Case            |
| ------- | ------------------- |
| File    | Local testing       |
| Raft    | Production HA       |
| Consul  | Distributed storage |

For modern deployments **Raft Integrated Storage** is recommended.

### Raft Advantages

* No external dependency
* Built-in HA
* Automatic leader election
* Simpler architecture

---

# 5. Vault Cluster Architecture (HA)

In HA mode:

* One node becomes **Leader**
* Other nodes become **Standby**

Leader handles:

* Writes
* Secret generation

Standby nodes:

* Replicate data
* Take over if leader fails

Cluster communication happens on:

Port **8201**.

---

# 6. Security Architecture

Vault is built on the principle of **zero trust**.

Key security features:

### 6.1 Encryption

Vault encrypts all data using:

* AES-256 GCM

Data encryption keys are protected by the **master key**.

---

### 6.2 Seal / Unseal

Vault starts in **sealed state**.

To operate, it must be **unsealed** using keys.

Default mechanism:

Shamir Secret Sharing.

Example:

* 5 key shares
* 3 required to unseal

---

### 6.3 Auto Unseal

In cloud environments Vault can auto-unseal using:

* AWS KMS
* Azure Key Vault
* Google KMS

Benefits:

* No manual unseal
* Faster recovery
* Automated restarts

---

# 7. Authentication Methods

Vault supports multiple authentication mechanisms.

Common ones:

| Auth Method | Use Case            |
| ----------- | ------------------- |
| Token       | Default             |
| AppRole     | Applications        |
| AWS IAM     | EC2 authentication  |
| Kubernetes  | Pods authentication |
| LDAP        | Enterprise users    |

Example DevOps workflow:

Application -> AppRole -> Vault -> Retrieve secrets

---

# 8. Secret Engines

Secret engines manage different types of secrets.

Examples:

| Engine   | Purpose                 |
| -------- | ----------------------- |
| KV       | Key-value secrets       |
| AWS      | Dynamic AWS credentials |
| Database | Dynamic DB users        |
| PKI      | Certificates            |

Example:

Application requests database credentials.

Vault generates **temporary credentials** with TTL.

---

# 9. Vault Configuration

Example configuration file:

```
storage "raft" {
  path = "/opt/vault/data"
  node_id = "node1"
}

listener "tcp" {
  address = "0.0.0.0:8200"
  tls_disable = 1
}

ui = true
```

Important parameters:

| Parameter | Description           |
| --------- | --------------------- |
| storage   | Backend configuration |
| listener  | Network interface     |
| ui        | Enables web UI        |

---

# 10. Automation Using Ansible

Vault installation and configuration is automated using **Ansible roles**.

Role structure:

```
hashicorp_vault/

  tasks/
    main.yml
    setup-Debian.yml
    setup-RedHat.yml
    setup-amazon.yml

  templates/
    vault.hcl.j2

  defaults/
    main.yml
```

Responsibilities of Ansible role:

* Install Vault
* Configure repositories
* Deploy configuration file
* Create storage directories
* Start systemd service

---

# 11. Service Management

Vault runs as a **systemd service**.

Example commands:

Start Vault

```
sudo systemctl start vault
```

Check status

```
sudo systemctl status vault
```

Enable on boot

```
sudo systemctl enable vault
```

---

# 12. Health Monitoring

Vault exposes a health endpoint.

Example:

```
curl http://localhost:8200/v1/sys/health
```

Possible states:

| State             | Meaning               |
| ----------------- | --------------------- |
| initialized=false | Vault not initialized |
| sealed=true       | Vault sealed          |
| standby=true      | Standby node          |
| standby=false     | Active leader         |

---

# 13. High Availability Workflow

1. Vault nodes start
2. Cluster elects leader
3. Clients connect via load balancer
4. Leader handles write operations
5. Standby nodes replicate data

If leader fails:

* New leader elected automatically

---

# 14. Security Best Practices

1. Enable TLS
2. Use Auto-Unseal with KMS
3. Restrict access using policies
4. Enable audit logging
5. Use short TTL secrets

---

# 15. Future Improvements

Possible enhancements:

* Integrate with Kubernetes
* Enable AWS auth method
* Implement dynamic database credentials
* Deploy using Terraform + Ansible
* Add monitoring using Prometheus

---

# 16. Conclusion

HashiCorp Vault provides a secure and scalable platform for managing secrets in modern cloud-native environments.

This design enables:

* Secure secret management
* High availability
* Automation through Ansible
* Cloud integration

Vault becomes a critical component in DevOps pipelines by protecting sensitive credentials and enabling dynamic secret generation.

