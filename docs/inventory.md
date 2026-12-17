# Infrastructure Inventory

## 1. Overview

This document maintains the public infrastructure and service inventory of SangkuriangLabs.

It records planned and actual resources, resource allocations, service placement, implementation status, and management responsibilities.

Architectural principles, design decisions, and constraints are documented in [Architecture](architecture.md).

The inventory reflects the current known state of the platform. Planned resources must not be interpreted as provisioned or operational resources.

The infrastructure provisioning foundation has been established and technically validated.

The initial workload network infrastructure has been provisioned and validated. Network topology, routing, resource associations, cloud-level security configuration, remote state persistence, and Terraform convergence have been verified.

Compute, workload block storage, host configuration, private host connectivity, and application services have not yet been provisioned.

Live network connectivity and host-level security validation remain pending.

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
| Infrastructure state | Provisioning foundation established; network infrastructure provisioned and configuration validated |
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

The initial OCI network infrastructure has been provisioned and configuration validated.

Compute, workload storage, host configuration, private host connectivity, and application deployment remain pending.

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

The initial network resource definitions have been implemented and validated in the local infrastructure working tree.

The corresponding cloud resources have been successfully provisioned through Terraform.

Publication of the validated network definitions to the private infrastructure repository remains pending.

Compute and workload block storage definitions have not yet been implemented.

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

Provider authentication, dependency reproducibility, configuration validation, saved execution plan generation, reviewed plan execution, remote state persistence, and post-apply convergence have been successfully verified.

Terraform currently manages ten workload network resources.

The latest refreshed Terraform plan reported no pending infrastructure changes.

Validated infrastructure definitions and supporting documentation must be reconciled with version control following provisioning.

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
| Production state | Established |
| Managed resources | 10 |
| Latest convergence validation | No changes |
| Backend status | Operational |
| Independent state backup | Deferred |

The remote state backend has been provisioned and validated independently of the workload infrastructure.

Backend initialization, object access, remote state persistence, concurrent locking, and lock release have been successfully tested.

The production Terraform configuration is initialized against the remote backend.

The production state object was established through successful network provisioning and contains ten Terraform-managed network resources.

Remote state persistence, private bucket visibility, object versioning, and state lock release were verified following provisioning.

No compute instances, workload block volumes, or public IP resources are currently managed by the production state.

The state bucket is not part of the planned 200 GB workload block storage allocation.

Remote state storage consumption and historical object versions must be monitored independently.

Object versioning provides a state recovery mechanism but does not replace an independent encrypted backup.

Bucket identifiers, object storage namespaces, state object keys, and access configuration are excluded from this public inventory.

## 8. Network Inventory

### 8.1. Planned Network Resources

The following allocations represent the intended initial network architecture.

| Resource | Target Quantity | Purpose | Status |
|---|---:|---|---|
| Virtual Cloud Network | 1 | Infrastructure private network | Provisioned |
| Regional subnet | 1 | Shared compute placement | Provisioned |
| Internet Gateway | 1 | Internet connectivity | Provisioned |
| Custom route table | 1 | Network routing | Provisioned |
| Custom security list | 1 | Shared subnet security baseline | Provisioned |
| Network Security Groups | 3 | Role-based network access control | Provisioned |
| Reserved public IPv4 address | 1 | Application node public ingress and outbound connectivity | Planned |
| Ephemeral public IPv4 addresses | 2 | Data and observability node outbound connectivity | Planned |
| Tailscale tailnet | 1 | Private remote connectivity | Planned |

The initial network design, resource naming, address allocation strategy, routing configuration, and cloud-level security baseline have been finalized.

The network uses one VCN and one public-capable regional subnet.

Static private address allocations have been defined for the three planned compute nodes.

Public IPv4 allocation remains subject to final cost and eligibility verification before compute provisioning.

Dedicated NAT gateways, load balancers, and VPN servers are not part of the initial design.

IPv6 implementation is deferred.

Detailed network configuration remains within the private infrastructure implementation boundary.

### 8.2. Host Connectivity Inventory

| Hostname | OCI Private Connectivity | Public IPv4 Strategy | Public Ingress Role | Tailscale Connectivity |
|---|---|---|---|---|
| `ciremai` | Planned | Reserved | Planned | Planned |
| `malabar` | Planned | Ephemeral | Not intended | Planned |
| `puntang` | Planned | Ephemeral | Not intended | Planned |

Private address allocations have been defined but have not yet been assigned to workload hosts.

No workload public IP addresses have been allocated.

The public IPv4 strategy remains conditional on final cost and eligibility verification.

Public IP assignment does not independently authorize inbound service access.

No workload VNICs have been attached to the subnet or Network Security Groups.

Private host connectivity has not yet been established.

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

The initial cloud-level security configuration has been provisioned and validated.

| Security Component | Configured Baseline | Status |
|---|---|---|
| Custom security list | Stateful outbound connectivity and essential ICMP traffic | Provisioned |
| Application NSG | Public HTTP and HTTPS ingress | Provisioned |
| Data NSG | No dedicated service rules | Provisioned |
| Observability NSG | No dedicated service rules | Provisioned |

Security list and Network Security Group allow rules are additive. The shared subnet security baseline applies in addition to role-specific Network Security Group rules.

The initial security baseline contains three inline security list rules and two standalone Network Security Group rules.

All five configured security rules are stateful.

Additional service-specific access rules will be introduced only when required by approved workloads.

Permanent public SSH access is prohibited.

Temporary public SSH access may be introduced for initial host bootstrap, restricted to the operator's approved source address.

Temporary bootstrap access must be removed after private administrative connectivity has been established and verified.

No temporary or permanent public SSH rules are currently configured.

Management interfaces and internal service endpoints must remain private.

Configured access policies do not imply operational service endpoints or verified packet-level connectivity.

Live connectivity and host-level security validation remain pending.

### 8.4. Actual Network Resources

The initial OCI network infrastructure has been successfully provisioned through Terraform.

| Terraform-Managed Resource | Actual Quantity | Status |
|---|---:|---|
| Virtual Cloud Network | 1 | Provisioned |
| Regional subnet | 1 | Provisioned |
| Internet Gateway | 1 | Provisioned |
| Custom route table | 1 | Provisioned |
| Custom security list | 1 | Provisioned |
| Network Security Groups | 3 | Provisioned |
| Standalone NSG rules | 2 | Provisioned |
| **Total** | **10** | |

The three inline security list rules are part of the managed security list and are not counted as independent Terraform resources.

OCI also creates default network resources when the VCN is provisioned.

| OCI-Generated Resource | Actual Quantity | Usage |
|---|---:|---|
| Default route table | 1 | Not associated with the workload subnet |
| Default security list | 1 | Not associated with the workload subnet |
| Default DHCP options | 1 | Associated with the workload subnet |

These OCI-generated default resources are not included in the ten Terraform-managed resource declarations.

The workload subnet uses the custom route table, custom baseline security list, and VCN default DHCP options.

The Internet Gateway is enabled, and the custom route table contains the approved default route.

Network topology, resource associations, and cloud-level security configuration have been validated against the accepted design.

All three Network Security Groups currently have no VNIC members.

The production Terraform state contains all ten expected managed resources, and the latest refreshed execution plan reported no changes.

No workload public IP addresses, additional gateways, load balancers, compute instances, or workload block volumes have been provisioned.

The network infrastructure is classified as Provisioned rather than Operational because live connectivity and host-level security enforcement have not yet been validated.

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
| Network infrastructure definitions | Git and Terraform | Planned |
| Remaining workload infrastructure definitions | Git and Terraform | Planned |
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

Network infrastructure definitions have been implemented and validated locally. Their publication to the private implementation repository remains pending.

The recovery status of network infrastructure definitions represents version-controlled recovery coverage rather than the existence of the provisioned network resources.

Remote state object versioning is operational and provides recovery options for accidental state overwrites and deletions.

The production remote state contains the provisioned network infrastructure.

No independent Terraform state backup has been established.

Version-controlled infrastructure definitions and remote state versioning do not replace an independent encrypted state backup.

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
| Virtual Cloud Networks | 1 | 1 |
| Regional subnets | 1 | 1 |
| Internet Gateways | 1 | 1 |
| Custom route tables | 1 | 1 |
| Custom security lists | 1 | 1 |
| Network Security Groups | 3 | 3 |
| Standalone baseline NSG rules | 2 | 2 |
| Reserved public IPv4 addresses | 1 | 0 |
| Ephemeral public IPv4 addresses | 2 | 0 |
| Container service instances | 10 | 0 |
| Operational backup destinations | 1 | 0 |

The planned allocation represents the intended architecture, not guaranteed cloud capacity or free-tier entitlement.

The initial network infrastructure consists of ten Terraform-managed resources.

OCI-generated default network resources are recorded separately in Section 8.4 and are excluded from the managed resource count.

Public IPv4 allocations remain conditional on final cost and eligibility verification.

The standalone NSG rule allocation represents the initial security baseline rather than a permanent limit on future workload-specific rules.

Actual allocation will be updated following successful provisioning and verification.

Remote state Object Storage consumption is separate from workload block storage allocation.

### 13.3. Cost Management Status

| Attribute | Value |
|---|---|
| Monthly infrastructure cost target | Zero recurring cost |
| OCI account type | Pay As You Go |
| Billing budget | Operational |
| Initial billing review | Completed |
| Post-network provisioning billing review | Completed |
| Unexpected charges at latest review | None reported |
| Workload network infrastructure | Provisioned |
| Compute and block storage consumption | Not yet provisioned |
| Public IPv4 consumption | None allocated |
| Remote state consumption | Subject to ongoing monitoring |

No unexpected charges were reported during the latest network infrastructure validation.

Actual infrastructure costs remain subject to reporting delays, resource consumption, service eligibility, and applicable pricing.

The zero recurring cost target does not represent a guaranteed billing outcome.

Budget notifications do not impose a guaranteed spending limit.

Public IPv4 pricing, compute resource eligibility, and available capacity must be reviewed before compute provisioning.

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
- Detailed network address ranges, assigned private network addresses, and private management endpoints.
- Detailed cloud resource names, security rule definitions, and operator access addresses.
- Terraform state, saved execution plans, and protected local configuration.
- Sensitive backup repository locations and recovery credentials.

Public documentation changes must be reviewed for unintended information exposure before publication.

The inventory should remain concise, accurate, and aligned with the architecture.
