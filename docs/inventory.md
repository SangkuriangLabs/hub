# Infrastructure Inventory

## 1. Overview

This document maintains the public infrastructure and service inventory of SangkuriangLabs.

It records planned and actual resources, resource allocations, service placement, implementation status, and management responsibilities.

Architectural principles, design decisions, and constraints are documented in [Architecture](architecture.md).

The inventory reflects the current known state of the platform. Planned resources must not be interpreted as provisioned or operational resources.

The infrastructure provisioning foundation has been established and technically validated. Workload infrastructure and application services have not yet been provisioned.

This inventory provides a public-safe overview of the platform. Detailed operational configuration and sensitive resource information remain within their respective implementation and protected configuration boundaries.

## 2. Inventory Status

| Status | Description |
|---|---|
| Planned | Defined in the target architecture but not yet provisioned or deployed |
| Provisioned | Resource exists but may require further configuration |
| Operational | Resource is configured and available for its intended purpose |
| Deferred | Implementation is intentionally postponed |
| Retired | Resource is no longer in active use |

Unknown or unassigned values are represented as `TBD`.

Sensitive operational information is intentionally excluded from this public inventory. Its omission does not imply that the information is unknown or that the corresponding resource does not exist.

Resource existence and operational status must be verified before updating the inventory.

## 3. Platform Overview

| Attribute | Value |
|---|---|
| Project | SangkuriangLabs |
| Environment | Personal production homelab |
| Infrastructure state | Provisioning foundation established; workload infrastructure pending |
| Cloud provider | Oracle Cloud Infrastructure |
| Account type | Pay As You Go |
| Home region | Batam, Indonesia |
| CPU architecture | ARM64 |
| Target operating system | Ubuntu Server 24.04 LTS |
| Primary domain | `sangkurianglabs.com` |
| GitHub organization | `SangkuriangLabs` |
| Repository visibility | Public documentation, private implementation |
| Monthly infrastructure cost target | Zero recurring cost |

The provisioning foundation is operational.

Network, compute, workload storage, host configuration, and application deployment remain pending.

## 4. External Resources

The following resources have been established or identified outside the compute infrastructure.

| Resource | Provider | Description | Status |
|---|---|---|---|
| GitHub organization | GitHub | `SangkuriangLabs` | Operational |
| Primary domain | Cloudflare | `sangkurianglabs.com` | Provisioned |
| Cloud account | OCI | Pay As You Go | Operational |
| Private connectivity | Tailscale | Private administrative and application access | Planned |
| Backup storage | TBD | S3-compatible backup destination | Deferred |

The primary domain is registered. Application DNS records and public ingress are not yet configured.

Initial OCI account readiness, service limits, and resource discovery have been verified.

Actual resource availability, free-tier eligibility, and billing implications must be reviewed before provisioning.

### 4.1. OCI Bootstrap Resources

The following resources establish the foundation required for infrastructure provisioning.

| Resource | Quantity | Purpose | Status |
|---|---:|---|---|
| Dedicated infrastructure compartment | 1 | Workload resource isolation | Operational |
| Provisioning identity | 1 | Non-interactive Terraform authentication | Operational |
| Provisioning group | 1 | Scoped permission assignment | Operational |
| Infrastructure provisioning policy | 1 | Workload resource management | Operational |
| Remote state access policy | 1 | Restricted state backend access | Operational |
| API signing key | 1 | Authenticated OCI API access | Operational |
| Remote state bucket | 1 | Protected Terraform state storage | Operational |
| Billing budget | 1 | Infrastructure cost notifications | Operational |

The provisioning identity uses scoped permissions rather than tenancy-wide administrative access.

Authentication, resource discovery, and authorization boundaries have been validated.

Bootstrap resources are administered independently of the workload Terraform state.

Resource identifiers, identity names, policy statements, credential locations, and other sensitive implementation details are excluded from this public inventory.

## 5. Repository Inventory

SangkuriangLabs maintains a public documentation repository and private implementation repositories.

All repositories use English for engineering artifacts.

| Repository | Responsibility | Default Branch | Visibility | Status |
|---|---|---|---|---|
| [`infrastructure`](https://github.com/SangkuriangLabs/infrastructure) | Terraform infrastructure provisioning | `main` | Private | Operational |
| [`playbooks`](https://github.com/SangkuriangLabs/playbooks) | Ansible host configuration | `main` | Private | Provisioned |
| [`operations`](https://github.com/SangkuriangLabs/operations) | Docker Compose workload definitions | `main` | Private | Provisioned |
| [`hub`](https://github.com/SangkuriangLabs/hub) | Project documentation and public infrastructure inventory | `main` | Public | Operational |

The infrastructure repository contains the validated Terraform provisioning foundation.

Workload resource definitions and provisioning have not yet been implemented.

Repository existence does not imply that host automation or workload definitions have been implemented.

### 5.1. Infrastructure Provisioning Toolchain

| Component | Implementation | Status |
|---|---|---|
| Execution environment | Local macOS ARM64 workstation | Operational |
| Version manager | mise | Operational |
| Infrastructure as Code | Terraform | Operational |
| Cloud provider integration | Oracle OCI Terraform Provider | Operational |
| Cloud API client | OCI CLI | Operational |
| Version control | Git | Operational |

The provisioning toolchain has been validated for local execution, cloud authentication, dependency reproducibility, and remote state access.

Terraform and provider versions are explicitly pinned in the infrastructure repository.

Exact dependency versions, installation procedures, and operational commands are maintained in their respective implementation configuration rather than duplicated in this inventory.

The provisioning foundation uses a single root module, a single production environment, and the default Terraform workspace.

Provider authentication, dependency reproducibility, configuration validation, and the initial empty execution plan have been successfully verified.

No workload cloud resources are currently managed by Terraform.

## 6. Compute Inventory

### 6.1. Planned Compute Resources

| Hostname | Role | Shape | OCPU | Memory | Status |
|---|---|---|---:|---:|---|
| `ciremai` | Application | `VM.Standard.A1.Flex` | 2 | 12 GB | Planned |
| `malabar` | Data | `VM.Standard.A1.Flex` | 1 | 6 GB | Planned |
| `puntang` | Observability | `VM.Standard.A1.Flex` | 1 | 6 GB | Planned |
| **Total** | | | **4** | **24 GB** | |

All planned instances use ARM64 architecture and Ubuntu Server 24.04 LTS.

The intended compute shape and operating system image have been identified during initial readiness validation.

Actual compute capacity, image selection, resource eligibility, and billing implications must be verified before provisioning.

### 6.2. Actual Compute Resources

No compute instances have been provisioned.

Actual resource allocations and operational status will be recorded after provisioning and verification.

Instance identifiers, assigned private addresses, and detailed operational configuration will remain within their appropriate implementation boundaries.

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

Actual storage capacity, attachment status, filesystem configuration, and mount verification will be recorded after provisioning.

Detailed volume identifiers, filesystem UUIDs, and attachment configuration will remain within their respective implementation boundaries.

### 7.4. Terraform Remote State

| Attribute | Value |
|---|---|
| Backend | Native OCI Object Storage |
| Region | Batam, Indonesia |
| Storage tier | Standard |
| Visibility | Private |
| Encryption | Oracle-managed |
| Object versioning | Enabled |
| State locking | Verified |
| Workspace | Default |
| Backend status | Operational |
| Independent state backup | Deferred |

The remote state backend has been provisioned and validated independently of the workload infrastructure.

Backend initialization, object access, remote state persistence, concurrent locking, and lock release have been successfully tested.

The production Terraform configuration is initialized against the remote backend.

Remote state persistence was verified using a temporary bootstrap configuration. The production state object may not exist until the first workload apply.

No workload resources have been applied.

The state bucket is not part of the planned 200 GB workload block storage allocation.

Remote state storage consumption and historical object versions must be monitored independently.

Object versioning provides a state recovery mechanism but does not replace an independent encrypted backup.

Bucket identifiers, object storage namespaces, state object keys, and access configuration are excluded from this public inventory.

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

Detailed network configuration will be maintained in the appropriate implementation repositories.

### 8.2. Host Connectivity Inventory

| Hostname | OCI Private Connectivity | Public Ingress Role | Tailscale Connectivity |
|---|---|---|---|
| `ciremai` | Planned | Planned | Planned |
| `malabar` | Planned | Not intended | Planned |
| `puntang` | Planned | Not intended | Planned |

No workload host addresses have been assigned.

Public IP requirements for outbound connectivity remain subject to network design and implementation decisions.

Assigned infrastructure addresses, private hostnames, and management endpoints are excluded from this public inventory.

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

No workload OCI network resources or host-level private connectivity have been provisioned for the platform.

Network resource allocations and connectivity status will be recorded after provisioning and verification.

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

No workload hosts have been configured.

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

Approved public application endpoints may be documented after their respective services are configured.

Private DNS records, internal hostnames, management endpoints, and detailed reverse proxy configuration will remain within their appropriate implementation boundaries.

Private management interfaces must not be exposed through public ingress.

## 12. Backup and Recovery Inventory

### 12.1. Recovery Configuration

| Attribute | Value |
|---|---|
| Preferred application backup manager | Arcane |
| Intended backup destination | S3-compatible object storage |
| Backup provider | TBD |
| Backup capacity | TBD |
| Backup schedule | TBD |
| Retention policy | TBD |
| Encryption | Required |
| Recovery Point Objective | 24 hours |
| Recovery Time Objective | 4 hours |
| Restore validation | Pending |
| Status | Deferred |

Recovery objectives are design targets and have not yet been demonstrated.

Detailed backup repository locations, access configuration, and recovery credentials are excluded from this public inventory.

### 12.2. Backup Coverage

| Asset | Intended Recovery Mechanism | Status |
|---|---|---|
| Infrastructure provisioning foundation | Git and Terraform | Operational |
| Workload infrastructure definitions | Git and Terraform | Planned |
| Terraform state versioning | Native Object Storage versioning | Operational |
| Independent Terraform state backup | Protected encrypted backup | Deferred |
| Host configuration | Git and Ansible | Planned |
| Workload definitions | Git and Docker Compose | Planned |
| Eligible Docker volumes | Arcane native backup | Deferred |
| Arcane application state | Arcane recovery mechanism | Deferred |
| Malabar persistent data | Workload-appropriate backup | Deferred |
| Runtime secrets | Encrypted independent backup | Deferred |
| Recovery credentials | Independent secure storage | Deferred |

The Terraform provisioning foundation is maintained in version control.

Remote state object versioning is operational and provides recovery options for accidental state overwrites and deletions.

No independent Terraform state backup has been established.

No operational application backup destination, scheduled backup jobs, or end-to-end restore procedures have been established.

## 13. Resource Allocation Summary

### 13.1. Bootstrap Resource Allocation

| Resource | Planned Allocation | Actual Allocation |
|---|---:|---:|
| Dedicated infrastructure compartments | 1 | 1 |
| Dedicated provisioning identities | 1 | 1 |
| Provisioning groups | 1 | 1 |
| Custom IAM policies | 2 | 2 |
| Provisioning API signing keys | 1 | 1 |
| Remote state buckets | 1 | 1 |
| Billing budgets | 1 | 1 |

Bootstrap resources are operational and managed independently of the workload Terraform state.

### 13.2. Workload Resource Allocation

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

The planned allocation represents the intended architecture, not guaranteed cloud capacity or free-tier entitlement.

Actual allocation will be updated following successful provisioning and verification.

Remote state Object Storage consumption is separate from workload block storage allocation.

### 13.3. Cost Management Status

| Attribute | Value |
|---|---|
| Monthly infrastructure cost target | Zero recurring cost |
| OCI account type | Pay As You Go |
| Billing budget | Operational |
| Initial billing review | Completed |
| Unexpected charges at latest review | None reported |
| Workload resource consumption | Not yet provisioned |
| Remote state consumption | Subject to ongoing monitoring |

No unexpected charges were identified during the latest reported foundation validation.

Future infrastructure costs remain subject to actual resource consumption, service eligibility, and applicable pricing.

Budget notifications do not impose a guaranteed spending limit.

Cost and resource eligibility must be reviewed before provisioning and throughout the infrastructure lifecycle.

## 14. Management Responsibilities

| Resource Category | Source of Truth |
|---|---|
| Cloud bootstrap resources | OCI administrative configuration |
| Cloud workload infrastructure | `infrastructure` |
| Terraform provisioning configuration | `infrastructure` |
| Terraform-managed resource state | Private OCI Object Storage backend |
| Cloud networking and public DNS | `infrastructure` |
| Host software and configuration | `playbooks` |
| Host security and filesystem configuration | `playbooks` |
| Containerized workloads | `operations` |
| Architecture and public infrastructure inventory | `hub` |

Bootstrap resources are administered independently of workload provisioning.

Terraform manages workload infrastructure without owning the resources required for its own authentication and remote state access.

Arcane provides operational management for containerized workloads.

This inventory serves as a human-readable public reference and does not replace Terraform state, Ansible inventory, Docker Compose definitions, OCI administrative configuration, or Arcane runtime state.

## 15. Inventory Maintenance

The inventory must be updated when infrastructure resources or operational responsibilities materially change.

Updates are required when:

- Infrastructure or bootstrap resources are provisioned, replaced, or retired.
- Host specifications or storage allocations change.
- Network connectivity or approved public service availability changes.
- Services are deployed, relocated, or removed.
- Backup destinations or recovery mechanisms change.
- Architectural decisions affect resource ownership or placement.
- Repository visibility or documentation boundaries change.

Actual resource information should be obtained from authoritative infrastructure and runtime sources.

Detailed implementation configuration should remain in its owning repository rather than being duplicated in this document.

The public inventory must exclude:

- Credentials, private keys, authentication tokens, and backup passwords.
- Cloud tenancy identifiers and resource identifiers.
- Provisioning identity names and sensitive access configuration.
- Object storage namespaces, bucket identifiers, and state object locations.
- Assigned private network addresses and private management endpoints.
- Terraform state, saved execution plans, and protected local configuration.
- Sensitive backup repository locations and recovery credentials.

Public documentation changes must be reviewed for unintended information exposure before publication.

The inventory should remain concise, accurate, and aligned with the architecture.
