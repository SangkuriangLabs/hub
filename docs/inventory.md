# Infrastructure Inventory

## 1. Overview

This document maintains the infrastructure and service inventory of SangkuriangLabs.

It records planned and actual resources, resource allocations, service placement, and management responsibilities.

Architectural principles, design decisions, and constraints are documented in [Architecture](architecture.md).

The inventory reflects the current known state of the platform. Planned resources must not be interpreted as provisioned or operational resources.

## 2. Inventory Status

| Status | Description |
|---|---|
| Planned | Defined in the target architecture but not yet provisioned or deployed |
| Provisioned | Resource exists but may require further configuration |
| Operational | Resource is configured and available for its intended purpose |
| Deferred | Implementation is intentionally postponed |
| Retired | Resource is no longer in active use |

Unknown or unassigned values are represented as `TBD`.

Resource existence and operational status must be verified before updating the inventory.

## 3. Platform Overview

| Attribute | Value |
|---|---|
| Project | SangkuriangLabs |
| Environment | Personal production homelab |
| Infrastructure state | Greenfield |
| Cloud provider | Oracle Cloud Infrastructure |
| Account type | Pay As You Go |
| Home region | Batam, Indonesia |
| CPU architecture | ARM64 |
| Operating system | Ubuntu Server 24.04 LTS |
| Primary domain | `sangkurianglabs.com` |
| GitHub organization | `SangkuriangLabs` |
| Monthly infrastructure cost target | Zero recurring cost |

## 4. External Resources

The following resources have been established or identified outside the compute infrastructure.

| Resource | Provider | Identifier | Status |
|---|---|---|---|
| GitHub organization | GitHub | `SangkuriangLabs` | Operational |
| Primary domain | Cloudflare | `sangkurianglabs.com` | Provisioned |
| Cloud account | OCI | Pay As You Go | Provisioned |
| Private connectivity | Tailscale | TBD | Planned |
| Backup storage | TBD | S3-compatible endpoint | Deferred |

The primary domain is registered. Application DNS records and public ingress are not yet configured.

Cloud resource availability, service limits, and free-tier eligibility remain subject to verification.

## 5. Repository Inventory

All repositories are private and use English for engineering artifacts.

| Repository | Responsibility | Default Branch | Status |
|---|---|---|---|
| [`infrastructure`](https://github.com/SangkuriangLabs/infrastructure) | Terraform infrastructure provisioning | `main` | Provisioned |
| [`playbooks`](https://github.com/SangkuriangLabs/playbooks) | Ansible host configuration | `main` | Provisioned |
| [`operations`](https://github.com/SangkuriangLabs/operations) | Docker Compose workload definitions | `main` | Provisioned |
| [`hub`](https://github.com/SangkuriangLabs/hub) | Project documentation and inventory | `main` | Operational |

Repository existence does not imply that infrastructure automation or workload definitions have been implemented.

## 6. Compute Inventory

### 6.1. Planned Compute Resources

| Hostname | Role | Shape | OCPU | Memory | Status |
|---|---|---|---:|---:|---|
| `ciremai` | Application | `VM.Standard.A1.Flex` | 2 | 12 GB | Planned |
| `malabar` | Data | `VM.Standard.A1.Flex` | 1 | 6 GB | Planned |
| `puntang` | Observability | `VM.Standard.A1.Flex` | 1 | 6 GB | Planned |
| **Total** | | | **4** | **24 GB** | |

All planned instances use ARM64 architecture and Ubuntu Server 24.04 LTS.

The intended compute shape and operating system image must be validated before provisioning.

### 6.2. Actual Compute Resources

No compute instances have been provisioned.

Instance identifiers, assigned IP addresses, availability domains, and actual resource allocations will be recorded after provisioning.

## 7. Storage Inventory

### 7.1. Planned Block Storage

| Attached Host | Volume Type | Capacity | Purpose | Status |
|---|---|---:|---|---|
| `ciremai` | Boot volume | 50 GB | OS and local application persistence | Planned |
| `malabar` | Boot volume | 50 GB | OS and local platform persistence | Planned |
| `malabar` | Block volume | 50 GB | Centralized persistent data | Planned |
| `puntang` | Boot volume | 50 GB | OS and observability persistence | Planned |
| **Total** | | **200 GB** | | |

The dedicated block volume on Malabar must remain independent of the compute instance lifecycle.

### 7.2. Filesystem Inventory

| Host | Path | Purpose | Filesystem |
|---|---|---|---|
| All nodes | `/srv/apps` | Application-related host files | Host filesystem |
| All nodes | `/var/lib/docker` | Default Docker data root | Host filesystem |
| `malabar` | `/srv/data` | Dedicated persistent data volume | ext4 |

These paths represent planned filesystem conventions.

Application-specific volume mappings will be defined in the operations repository.

### 7.3. Actual Storage Resources

No boot volumes or dedicated block volumes have been provisioned.

Actual volume identifiers, attachment details, filesystem UUIDs, and mount verification will be recorded after provisioning.

## 8. Network Inventory

### 8.1. Planned Network Resources

| Resource | Quantity | Purpose | Status |
|---|---:|---|---|
| Virtual Cloud Network | 1 | Infrastructure private network | Planned |
| Regional subnet | 1 | Shared compute placement | Planned |
| Internet Gateway | 1 | Internet connectivity | Planned |
| Route table | 1 | Network routing | Planned |
| Network Security Groups | TBD | Role-based network access control | Planned |
| Public IP addresses | TBD | Approved ingress and outbound connectivity | Planned |
| Tailscale tailnet | 1 | Private remote connectivity | Planned |

Network resource names, CIDR ranges, public IP requirements, and security rules will be finalized during infrastructure implementation.

### 8.2. Host Address Inventory

| Hostname | OCI Private IP | Public IP | Tailscale IP | Tailscale DNS |
|---|---|---|---|---|
| `ciremai` | TBD | TBD | TBD | TBD |
| `malabar` | TBD | TBD | TBD | TBD |
| `puntang` | TBD | TBD | TBD | TBD |

No host addresses have been assigned.

### 8.3. Access Inventory

| Access Type | Intended Path | Scope |
|---|---|---|
| Administrative SSH | Tailscale | All nodes |
| Ansible provisioning | Tailscale after bootstrap | All nodes |
| Public HTTP and HTTPS | Caddy | Ciremai |
| Private application access | Tailscale | Approved services |
| Inter-server communication | OCI private network | All nodes |
| Database connectivity | OCI private network | Approved clients |
| Telemetry ingestion | OCI private network | Puntang |

Permanent public SSH access is prohibited.

Management interfaces and internal service endpoints must remain private.

### 8.4. Actual Network Resources

No OCI network resources or host-level private connectivity have been provisioned for the platform.

## 9. Host Software Inventory

The following software establishes the common host baseline.

| Component | Placement | Management | Status |
|---|---|---|---|
| Ubuntu Server 24.04 LTS | All nodes | Terraform image selection | Planned |
| OpenSSH | All nodes | Ansible | Planned |
| Docker Engine | All nodes | Ansible | Planned |
| Docker Compose | All nodes | Ansible | Planned |
| Tailscale | All nodes | Ansible | Planned |
| UFW | All nodes | Ansible | Planned |
| AppArmor | All nodes | Ansible | Planned |
| Unattended security upgrades | All nodes | Ansible | Planned |
| systemd-journald | All nodes | Ansible | Planned |

Software versions and installation details will be maintained in the appropriate implementation repositories.

## 10. Container Workload Inventory

### 10.1. Ciremai

**Role:** Application Node

| Service | Responsibility | Access | Status |
|---|---|---|---|
| Caddy | Reverse proxy and TLS termination | Public and private ingress | Planned |
| Arcane Manager | Centralized container management | Private | Planned |
| Grafana Alloy | Telemetry collection | Internal | Planned |

Personal applications have not yet been selected.

### 10.2. Malabar

**Role:** Data Node

| Service | Responsibility | Access | Status |
|---|---|---|---|
| Arcane Agent | Remote container management | Private | Planned |
| Grafana Alloy | Telemetry collection | Internal | Planned |

Shared data services are deferred until required by actual applications.

### 10.3. Puntang

**Role:** Observability Node

| Service | Responsibility | Access | Status |
|---|---|---|---|
| Arcane Agent | Remote container management | Private | Planned |
| Grafana Alloy | Telemetry collection | Internal | Planned |
| Prometheus | Metrics storage and querying | Internal | Planned |
| Loki | Centralized log storage and querying | Internal | Planned |
| Grafana | Visualization and alerting | Private | Planned |

Observability retention, ingestion limits, and resource allocation will be finalized during implementation.

### 10.4. Workload Summary

| Host | Planned Service Instances | Operational Service Instances |
|---|---:|---:|
| `ciremai` | 3 | 0 |
| `malabar` | 2 | 0 |
| `puntang` | 5 | 0 |
| **Total** | **10** | **0** |

Service instances represent logical deployment units rather than guaranteed container counts.

The intended Arcane manager and agent topology remains subject to deployment compatibility validation.

### 10.5. Deferred Workloads

| Workload | Intended Placement | Status |
|---|---|---|
| Relational database | Malabar | Deferred |
| S3-compatible application object storage | Malabar | Deferred |
| Additional shared data services | Malabar | Deferred |
| Personal applications | Ciremai | Deferred |
| Distributed tracing | Puntang | Deferred |

Specific technologies and deployment requirements will be determined when needed.

## 11. Domain and Endpoint Inventory

### 11.1. Domain Resources

| Domain | DNS Provider | Purpose | Status |
|---|---|---|---|
| `sangkurianglabs.com` | Cloudflare | Primary platform domain | Provisioned |

### 11.2. Service Endpoints

No application endpoints have been established.

Public DNS records, private hostnames, reverse proxy routes, and service endpoints will be recorded after their respective services are configured.

Private management interfaces must not be exposed through public ingress.

## 12. Backup and Recovery Inventory

### 12.1. Recovery Configuration

| Attribute | Value |
|---|---|
| Preferred application backup manager | Arcane |
| Intended backup destination | S3-compatible object storage |
| Backup provider | TBD |
| Backup repository | TBD |
| Backup capacity | TBD |
| Backup schedule | TBD |
| Retention policy | TBD |
| Encryption | Required |
| Recovery Point Objective | 24 hours |
| Recovery Time Objective | 4 hours |
| Restore validation | Pending |
| Status | Deferred |

Recovery objectives are design targets and have not yet been demonstrated.

### 12.2. Backup Coverage

| Asset | Intended Recovery Mechanism | Status |
|---|---|---|
| Infrastructure definitions | Git and Terraform | Planned |
| Terraform state | Protected independent backup | Deferred |
| Host configuration | Git and Ansible | Planned |
| Workload definitions | Git and Docker Compose | Planned |
| Eligible Docker volumes | Arcane native backup | Deferred |
| Arcane application state | Arcane recovery mechanism | Deferred |
| Malabar persistent data | Workload-appropriate backup | Deferred |
| Runtime secrets | Encrypted independent backup | Deferred |
| Recovery credentials | Independent secure storage | Deferred |

No operational backup destination, scheduled backup jobs, or verified restore procedures have been established.

## 13. Resource Allocation Summary

| Resource | Planned Allocation | Actual Allocation |
|---|---:|---:|
| Compute instances | 3 | 0 |
| OCPUs | 4 | 0 |
| Memory | 24 GB | 0 GB |
| Boot volumes | 3 | 0 |
| Dedicated block volumes | 1 | 0 |
| Total block storage | 200 GB | 0 GB |
| Virtual Cloud Networks | 1 | 0 |
| Regional subnets | 1 | 0 |
| Container service instances | 10 | 0 |
| Operational backup destinations | 1 | 0 |

The planned allocation represents the intended architecture, not verified cloud capacity or free-tier entitlement.

Actual allocation will be updated following successful provisioning and verification.

Actual recurring infrastructure costs have not yet been verified.

## 14. Management Responsibilities

| Resource Category | Source of Truth |
|---|---|
| Cloud infrastructure | `infrastructure` |
| Cloud networking and public DNS | `infrastructure` |
| Host software and configuration | `playbooks` |
| Host security and filesystem configuration | `playbooks` |
| Containerized workloads | `operations` |
| Architecture and infrastructure inventory | `hub` |

Arcane provides operational management for containerized workloads.

This inventory serves as a human-readable operational reference and does not replace Terraform state, Ansible inventory, Docker Compose definitions, or Arcane runtime state.

## 15. Inventory Maintenance

The inventory must be updated when infrastructure resources or operational responsibilities materially change.

Updates are required when:

- Infrastructure resources are provisioned, replaced, or retired.
- Host specifications or storage allocations change.
- Network addresses or service endpoints are assigned or modified.
- Services are deployed, relocated, or removed.
- Backup destinations or recovery mechanisms change.
- Architectural decisions affect resource ownership or placement.

Actual resource information should be obtained from authoritative infrastructure and runtime sources.

Detailed implementation configuration should remain in its owning repository rather than being duplicated in this document.

Credentials, private keys, authentication tokens, backup passwords, and other secrets must not be recorded in the inventory.

The inventory should remain concise, accurate, and aligned with the architecture.
