# Architecture

> Simplicity by Design, Extensibility by Intent.

## 1. Overview

SangkuriangLabs is a personal production homelab designed to provide a secure, reproducible, maintainable, and extensible platform for self-hosted services.

The platform prioritizes operational simplicity, resource efficiency, and infrastructure automation while remaining manageable by a single operator.

Infrastructure is provisioned through Terraform, configured through Ansible, and operated using Docker Compose with Arcane as the container management platform.

This document describes the target architecture, design principles, architectural decisions, and operational constraints.

The architecture represents the desired state. Infrastructure and services have not yet been provisioned.

## 2. Design Principles

### 2.1. Keep It Simple

Prefer the simplest solution that satisfies current requirements.

Avoid unnecessary abstractions, distributed systems, additional dependencies, and operational complexity.

### 2.2. Extensibility by Intent

Maintain clear component boundaries and allow future expansion without implementing capabilities that are not currently required.

Introduce complexity only when justified by actual requirements.

### 2.3. Infrastructure as Code

Infrastructure resources and system configurations should be declarative, version-controlled, and reproducible.

Manual changes should be minimized and reconciled with their respective sources of truth.

### 2.4. Native Tooling First

Prefer native capabilities of existing tools and platforms before introducing additional software or custom implementations.

### 2.5. Separation of Concerns

Separate infrastructure provisioning, host configuration, application operations, and documentation into clearly defined responsibilities.

### 2.6. Secure by Default

Restrict access by default, apply least privilege, and protect sensitive information throughout the infrastructure lifecycle.

### 2.7. Cost-Conscious Design

Prioritize eligible free-tier resources and avoid unnecessary recurring infrastructure costs.

Any resource that introduces recurring costs requires explicit approval.

### 2.8. Reproducible Infrastructure, Recoverable Data

Infrastructure and configuration should be replaceable through automation.

Persistent data and sensitive operational state must be recoverable through appropriate backup mechanisms.

### 2.9. Platform First, Applications on Demand

Establish a reliable operational foundation before deploying personal applications.

Shared services and application dependencies should be introduced when justified by actual workloads.

## 3. Architecture Constraints

| Constraint | Description |
|---|---|
| Operator | Single operator |
| Environment | Personal production homelab |
| Infrastructure status | Greenfield |
| Cloud provider | Oracle Cloud Infrastructure |
| Account type | Pay As You Go |
| Region | Batam, Indonesia |
| CPU architecture | ARM64 |
| Compute capacity | 4 OCPUs |
| Memory capacity | 24 GB |
| Block storage capacity | 200 GB |
| Monthly infrastructure cost target | Zero recurring cost |
| Repository visibility | Private |
| Engineering language | English |

The infrastructure is designed around the intended allocation of eligible OCI free resources.

Resource availability, service limits, free-tier eligibility, and actual billing implications must be verified before provisioning.

The zero-cost target is a design constraint, not a guarantee of zero billing.

## 4. Repository Architecture

SangkuriangLabs maintains four repositories with distinct responsibilities.

| Repository | Responsibility |
|---|---|
| `infrastructure` | Cloud resource provisioning and infrastructure lifecycle management using Terraform |
| `playbooks` | Operating system configuration, host provisioning, and security hardening using Ansible |
| `operations` | Containerized workload definitions and operational configuration using Docker Compose and Arcane |
| `hub` | Project identity, architecture, inventory, engineering guidelines, and documentation |

### 4.1. Ownership Boundaries

Each managed resource or configuration must have a clearly defined source of truth.

- Terraform manages cloud infrastructure resources.
- Ansible manages operating system and host-level configuration.
- Docker Compose defines containerized workloads.
- Arcane manages workload deployment and operational lifecycle.
- The hub documents architectural intent and infrastructure inventory.

Repositories should remain loosely coupled.

Cross-repository dependencies should be explicit and limited to necessary configuration, resource identifiers, and operational interfaces.

Runtime changes must not silently diverge from version-controlled desired state.

## 5. Architecture Overview

The platform consists of five logical layers.

| Layer | Technology |
|---|---|
| Infrastructure | OCI and Terraform |
| Host configuration | Ubuntu Server and Ansible |
| Container runtime | Docker Engine and Docker Compose |
| Service management | Arcane |
| Application workloads | Platform, shared, and personal services |

Documentation and engineering governance apply across all layers through the hub repository.

### 5.1. Logical Topology

```mermaid
flowchart TD
    Internet[Internet]
    Operator[Operator Devices]
    DNS[Cloudflare DNS]
    Tailnet[Tailscale]

    Internet --> DNS
    Operator --> Tailnet

    subgraph OCI["OCI - Batam Region"]
        subgraph VCN["Virtual Cloud Network"]
            Ciremai["Ciremai<br/>Application Node<br/>Caddy and Arcane Manager"]
            Malabar["Malabar<br/>Data Node<br/>Shared Data Services"]
            Puntang["Puntang<br/>Observability Node<br/>Prometheus, Loki, Grafana"]

            Ciremai <-->|Private Network| Malabar
            Ciremai <-->|Private Network| Puntang
            Malabar <-->|Private Network| Puntang
        end
    end

    DNS -->|Public Ingress| Ciremai

    Tailnet --> Ciremai
    Tailnet --> Malabar
    Tailnet --> Puntang

    Ciremai -.-> Backup["S3-Compatible Backup Storage"]
    Malabar -.-> Backup
    Puntang -.-> Backup
```

The topology represents logical relationships rather than physical packet flows or finalized network configuration.

## 6. Compute Architecture

The infrastructure uses three ARM64 virtual machines within a single OCI region.

The intended compute shape is `VM.Standard.A1.Flex`, subject to availability and eligibility verification.

### 6.1. Node Responsibilities

| Node | Role | OCPU | Memory | Boot Volume | Data Volume |
|---|---|---:|---:|---:|---:|
| `ciremai` | Application | 2 | 12 GB | 50 GB | — |
| `malabar` | Data | 1 | 6 GB | 50 GB | 50 GB |
| `puntang` | Observability | 1 | 6 GB | 50 GB | — |
| **Total** | | **4** | **24 GB** | **150 GB** | **50 GB** |

### 6.2. Ciremai

Ciremai is responsible for application workloads, public ingress, and centralized container management.

It receives the largest compute and memory allocation to accommodate personal applications and platform services.

### 6.3. Malabar

Malabar is responsible for shared data services, including relational databases and object storage when required.

A dedicated block volume separates centralized persistent data from the operating system lifecycle.

### 6.4. Puntang

Puntang is responsible for centralized observability, including metrics, logs, visualization, and alerting.

Observability workloads must operate within defined resource and retention limits.

### 6.5. Availability Model

The platform uses a single-region, non-clustered architecture.

Each node represents a single point of failure for its assigned responsibilities.

High availability, automatic failover, and multi-region replication are not part of the initial architecture.

Recovery is prioritized over redundancy.

## 7. Networking Architecture

The platform uses a hybrid networking model combining OCI native networking, Tailscale, Cloudflare DNS, and Caddy.

### 7.1. Network Components

| Component | Responsibility |
|---|---|
| OCI VCN | Native infrastructure networking |
| Regional subnet | Shared network placement |
| Internet Gateway | Internet connectivity |
| Route table | Network routing |
| Network Security Groups | Cloud-level access control |
| Tailscale | Private remote connectivity |
| Cloudflare | Public DNS management |
| Caddy | Reverse proxy and TLS termination |
| UFW | Host-level access control |

The initial topology uses one VCN and one regional subnet.

Network Security Groups provide role-based access isolation.

Dedicated NAT gateways, load balancers, and VPN servers are not part of the initial design.

### 7.2. Traffic Separation

| Traffic | Network Path |
|---|---|
| Public application access | Internet through Caddy |
| Private application access | Tailscale |
| Administrative access | Tailscale |
| Ansible provisioning | Tailscale after bootstrap |
| Inter-server workloads | OCI private network |
| Database connectivity | OCI private network |
| Telemetry ingestion | OCI private network |
| External updates | Internet outbound |

OCI native networking is preferred for inter-server workload communication.

Tailscale provides private administrative and application access without requiring a self-managed VPN server.

### 7.3. Public Ingress

Ciremai acts as the public ingress node through Caddy.

Only explicitly approved application endpoints may be exposed publicly.

Database services, observability interfaces, container management interfaces, and administrative endpoints must remain private.

Permanent public SSH access is prohibited.

A secure bootstrap mechanism must be established before private administrative access becomes available.

### 7.4. Domain Management

The platform uses `sangkurianglabs.com` as its primary domain.

Cloudflare manages public DNS records.

Private hostname resolution may use Tailscale MagicDNS.

Additional private DNS namespaces and internal TLS mechanisms may be introduced when required.

## 8. Storage Architecture

The platform uses OCI boot volumes and a dedicated block volume for centralized persistent data.

### 8.1. Storage Allocation

| Node | Boot Volume | Dedicated Data Volume |
|---|---:|---:|
| Ciremai | 50 GB | — |
| Malabar | 50 GB | 50 GB |
| Puntang | 50 GB | — |
| **Total** | **150 GB** | **50 GB** |

### 8.2. Filesystem Conventions

| Path | Purpose |
|---|---|
| `/srv/apps` | Application-related host files when required |
| `/srv/data` | Dedicated persistent data volume on Malabar |
| `/var/lib/docker` | Default Docker data root |

Malabar's dedicated data volume uses ext4 and is mounted persistently using its filesystem UUID.

Terraform manages block volume provisioning and attachment.

Ansible manages filesystem initialization and persistent mounting.

Filesystem initialization must be idempotent and non-destructive.

Data services must not start when their required dedicated storage is unavailable.

### 8.3. Application Persistence

Local persistence is permitted when appropriate for application requirements.

Centralized data services should be introduced when they provide a concrete operational benefit.

Docker named volumes are preferred for application persistence when compatible with workload requirements and Arcane backup capabilities.

Bind mounts and custom volume configurations may be used when necessary.

Their backup coverage must be explicitly verified.

### 8.4. Data Lifecycle

Malabar's dedicated data volume must have a lifecycle independent of its compute instance.

Instance replacement must not unintentionally destroy persistent data.

Persistent storage is not a substitute for backup.

Distributed storage, storage clustering, and unnecessary storage abstraction are excluded from the initial architecture.

## 9. Security Architecture

The security model applies secure defaults, least privilege, defense in depth, and operational simplicity.

### 9.1. Operating System

All nodes use Ubuntu Server 24.04 LTS ARM64.

A consistent operating system reduces configuration differences and simplifies automation.

### 9.2. Identity and Access

Administrative access uses OpenSSH over Tailscale.

The SSH baseline includes:

- Ed25519 public key authentication.
- Disabled password authentication.
- Disabled direct root login.
- Non-root administrative users with sudo privileges.
- No permanent public SSH exposure.

External control-plane accounts must use multi-factor authentication.

Dedicated identity management infrastructure is not required for the initial platform.

### 9.3. Host Security

Host security is managed through Ansible.

The baseline includes:

- UFW firewall configuration.
- AppArmor enforcement where applicable.
- Automatic security updates.
- Disabled automatic reboot.
- Removal or disabling of unnecessary services.
- Bounded system and container log retention.

Docker networking behavior must be considered when implementing host firewall rules.

Published container ports must not unintentionally bypass the intended access policy.

### 9.4. Secrets Management

Sensitive information must not be committed to Git in plaintext.

| Secret Category | Management Approach |
|---|---|
| Infrastructure credentials | Protected local credentials, environment variables, or CI secrets |
| Provisioning secrets | Ansible Vault |
| Runtime secrets | Protected environment files or mounted secret files outside Git |
| Operator credentials | Secure key storage and password management |
| Terraform state | Protected state storage and recovery mechanism |
| Backup recovery credentials | Independent secure storage |

A private repository is not a secrets manager.

Dedicated secrets management infrastructure is deferred until justified by operational requirements.

### 9.5. Container Security

Containerized workloads must follow least-privilege principles.

Privileged containers, host networking, elevated capabilities, and Docker socket access require explicit operational justification.

Container images should originate from trusted sources and use explicit versions or digests.

Published ports must be limited to required endpoints.

Automatic container image updates are disabled by default.

Arcane management interfaces must remain private due to their elevated access to managed Docker environments.

## 10. Workload Architecture

Workloads are categorized according to their responsibilities.

| Category | Description |
|---|---|
| Platform services | Foundational operational capabilities |
| Shared services | Reusable application dependencies |
| Personal applications | User-facing workloads |

Workloads are introduced according to actual requirements rather than speculative demand.

### 10.1. Platform Services

The platform baseline consists of:

- Docker Engine and Docker Compose on all nodes.
- Tailscale on all nodes.
- Caddy on Ciremai.
- Arcane for centralized container management.
- Grafana Alloy on all nodes.
- Prometheus, Loki, and Grafana on Puntang.

The intended Arcane topology uses a manager on Ciremai and agents on Malabar and Puntang.

Deployment compatibility and bootstrap requirements must be verified before implementation.

### 10.2. Shared Data Services

Malabar provides capacity for centralized databases and object storage.

Specific database engines, object storage implementations, caching services, and other shared dependencies remain undecided.

These services are deployed only when required by actual applications.

### 10.3. Personal Applications

Personal applications have not yet been selected.

Applications will be introduced incrementally after the platform foundation is operational.

Each application must have an identified purpose, resource requirements, access policy, persistence requirements, and recovery strategy.

### 10.4. Service Lifecycle Management

Docker Compose definitions represent the desired state of containerized workloads.

Arcane manages deployment and operational lifecycle.

The platform must retain an independent bootstrap and recovery mechanism for Arcane itself.

Operational changes made through Arcane must be reconciled with the version-controlled desired state where applicable.

## 11. Observability Architecture

The platform uses a centralized observability stack hosted on Puntang.

### 11.1. Components

| Component | Responsibility |
|---|---|
| Grafana Alloy | Telemetry collection and forwarding |
| Prometheus | Metrics storage and querying |
| Loki | Centralized log storage and querying |
| Grafana | Visualization and alerting |

Grafana Alloy is deployed on all nodes as the unified telemetry collector.

Prometheus, Loki, and Grafana are deployed on Puntang.

### 11.2. Telemetry Flow

```mermaid
flowchart TD
    C["Ciremai - Grafana Alloy"]
    M["Malabar - Grafana Alloy"]
    P["Puntang - Grafana Alloy"]

    C -->|Metrics| Prometheus
    M -->|Metrics| Prometheus
    P -->|Metrics| Prometheus

    C -->|Logs| Loki
    M -->|Logs| Loki
    P -->|Logs| Loki

    subgraph Puntang["Observability Backend"]
        Prometheus
        Loki
        Grafana
    end

    Grafana -->|Query Metrics| Prometheus
    Grafana -->|Query Logs| Loki
```

Telemetry ingestion endpoints must remain private.

The implementation should prefer native collection capabilities provided by Grafana Alloy before introducing separate collectors.

### 11.3. Resource Management

Observability services must operate within Puntang's available compute, memory, and storage capacity.

Metrics retention, log retention, collection intervals, and ingestion limits must be explicitly configured.

Storage consumption must be monitored to prevent observability workloads from exhausting available disk capacity.

Distributed tracing is deferred.

Single-node deployment modes and local storage are preferred initially, subject to implementation validation.

## 12. Backup and Recovery Architecture

The platform prioritizes reproducibility and recoverability over infrastructure redundancy.

### 12.1. Recovery Objectives

| Objective | Target |
|---|---|
| Recovery Point Objective | 24 hours |
| Recovery Time Objective | 4 hours |

These objectives are design targets and must be validated through restore testing.

They do not represent guaranteed service-level commitments.

### 12.2. Backup Strategy

Arcane is the preferred application-level backup management platform.

Native Arcane backup capabilities should be used for eligible persistent Docker volumes and supported application state.

The intended backup destination is S3-compatible object storage.

The backup provider, storage capacity, retention policy, and exact implementation remain deferred.

Additional backup tooling should only be introduced when native capabilities cannot satisfy recovery requirements.

### 12.3. Recovery Responsibilities

| Asset | Recovery Mechanism |
|---|---|
| Cloud infrastructure | Terraform |
| Operating system configuration | Ansible |
| Container definitions | Version-controlled Docker Compose |
| Eligible application volumes | Arcane backup and restore |
| Database contents | Application-consistent backup mechanisms |
| Terraform state | Protected independent backup |
| Runtime secrets | Secure encrypted backup |
| Arcane state | Supported Arcane recovery mechanisms |
| Recovery credentials | Independent secure storage |
| Observability history | Optional backup based on requirements |

### 12.4. Backup Requirements

Backup implementation must satisfy the following requirements:

- Critical persistent data must have explicit backup coverage.
- Backup data must be encrypted.
- Backup destinations must not rely solely on the infrastructure being protected.
- Backup frequency must support the intended RPO.
- Backup failures must be observable.
- Restore procedures must be documented and tested.
- Recovery credentials must remain accessible independently of the failed environment.
- Database backups must provide appropriate application consistency.

Arcane backup coverage for bind mounts, custom Docker volumes, remote environments, and dedicated storage must be validated before relying on it.

An independent recovery path must exist for Arcane itself.

## 13. Operational Model

The platform follows a declarative operational model.

### 13.1. Provisioning

Terraform provisions cloud resources and manages their lifecycle.

Ansible configures operating systems, networking clients, container runtimes, storage mounts, and host security.

Provisioning must be reproducible and avoid destructive changes to persistent data.

### 13.2. Deployment

Containerized services are defined using Docker Compose.

Arcane provides deployment and operational management.

Service configuration should remain version-controlled where appropriate.

Secrets and generated runtime state must remain outside version control.

### 13.3. Maintenance

Maintenance activities include:

- Operating system security updates.
- Controlled container image updates.
- Resource utilization monitoring.
- Backup verification.
- Restore testing.
- Documentation updates.
- Cost and resource eligibility verification.

Changes should remain small, reviewable, and reversible where practical.

### 13.4. Cost Management

The infrastructure targets zero recurring cost.

Cloud resource consumption and billing must be monitored.

Resources with uncertain eligibility or potential recurring charges must be reviewed before creation.

Budget notifications are informational safeguards and must not be treated as guaranteed spending limits.

## 14. Architectural Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Single cloud provider | Reduced operational complexity | Provider dependency |
| Single region | Simple networking and management | Regional failure exposure |
| Three specialized nodes | Clear workload separation | Fixed resource allocation |
| ARM64 architecture | Resource efficiency | Image compatibility requirements |
| Single VCN and subnet | Simple network topology | Greater reliance on access controls |
| Centralized ingress | Consistent public access | Ciremai ingress dependency |
| Centralized data services | Shared data management | Malabar dependency |
| Centralized observability | Unified operational visibility | Puntang dependency |
| Docker Compose | Simple container orchestration | No automatic cross-node scheduling |
| Arcane-first management | Reduced tooling overhead | Platform capability dependency |
| Recovery over redundancy | Lower resource consumption | Recovery-related downtime |
| Zero-cost target | Minimal recurring expenses | Limited capacity and flexibility |

These trade-offs are intentional and appropriate for the current scope of the platform.

They should be reconsidered when operational requirements materially change.

## 15. Architecture Decision Register

The following decisions establish the architectural baseline.

| ID | Decision | Status |
|---|---|---|
| 001 | Private repository visibility | Accepted |
| 002 | English engineering artifacts | Accepted |
| 003 | Three-node, single-region ARM64 compute topology | Accepted |
| 004 | Hybrid networking architecture | Accepted |
| 005 | Local and centralized persistent storage architecture | Accepted |
| 006 | Uniform operating system and security baseline | Accepted |
| 007 | Platform-first workload architecture | Defined |
| 008 | Arcane-first application backup strategy | Defined |

Accepted decisions represent explicitly approved architectural choices.

Defined decisions represent established design directions whose implementation details may require further validation.

Changes to these decisions should be documented with their rationale and operational implications.

## 16. Deferred Implementation Details

The following details are intentionally deferred until their respective implementation phases.

| Area | Deferred Details |
|---|---|
| OCI resources | Service limits, resource eligibility, image availability, and compute capacity |
| Terraform | State backend, authentication, provider versions, and resource naming |
| Networking | CIDR ranges, IP allocation, routing, NSG rules, and public IP strategy |
| DNS | Service records, private namespaces, and internal TLS |
| Bootstrap | Initial SSH access and private connectivity establishment |
| Host configuration | Administrative usernames, package versions, and detailed hardening rules |
| Arcane | Deployment versions, bootstrap, agent connectivity, and Git integration |
| Storage | Workload-specific volume configuration and dedicated volume backup integration |
| Shared services | Database engines, object storage, and caching implementations |
| Personal applications | Application selection and deployment priorities |
| Observability | Collection configuration, retention, resource limits, and notification channels |
| Backup | S3-compatible provider, retention, capacity, schedules, and restore procedures |
| Cost controls | Billing alerts and resource consumption verification |

Deferred details must be resolved before implementing the capabilities that depend on them.

Deferral is intentional and must not be interpreted as approval to introduce unnecessary complexity.

## 17. Non-Goals

The initial architecture does not aim to provide:

- Multi-cloud infrastructure.
- Multi-region deployment.
- High-availability clusters.
- Kubernetes or distributed container orchestration.
- Distributed storage.
- Dedicated identity management infrastructure.
- Dedicated secrets management infrastructure.
- Dedicated backup servers.
- Enterprise-scale governance or approval workflows.
- Speculative application deployment.
- Guaranteed uninterrupted service availability.

These capabilities may be reconsidered when justified by concrete requirements.

## 18. Architecture Evolution

The architecture should evolve incrementally based on actual operational experience.

Changes must preserve clear ownership boundaries, operational simplicity, security, reproducibility, and recoverability.

New technologies should address demonstrated limitations rather than anticipated complexity.

The architecture document and infrastructure inventory must remain consistent with the platform's intended and actual state.

The preferred outcome is not the most sophisticated infrastructure, but the simplest infrastructure that reliably satisfies its purpose.
