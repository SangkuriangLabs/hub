# SangkuriangLabs

A production-oriented personal homelab built to be simple, reliable, secure, and maintainable.

## Overview

SangkuriangLabs is a self-managed infrastructure project designed to provision, configure, and operate personal infrastructure and services through declarative configuration, standard tooling, and practical automation.

The project aims to achieve production-grade reliability without introducing unnecessary architectural or operational complexity.

## Engineering Philosophy

**Simplicity by Design, Extensibility by Intent.**

SangkuriangLabs follows the KISS (Keep It Simple, Stupid) principle as its primary engineering philosophy.

Solutions should satisfy current requirements while preserving the ability to evolve as new requirements emerge.

- **Simplicity First** — Prefer the simplest solution that meets the requirements.
- **Extensibility** — Enable incremental growth without premature abstraction.
- **Clear Ownership** — Maintain explicit boundaries and responsibilities.
- **Native Tooling** — Prefer standard tooling and built-in capabilities over custom solutions.
- **Pragmatic Automation** — Automate when it provides meaningful operational value.
- **Maintainability** — Keep the infrastructure understandable, manageable, and recoverable by a single operator.

Complexity should be introduced only when justified by actual requirements.

## Repositories

| Repository | Responsibility |
| --- | --- |
| [infrastructure](https://github.com/SangkuriangLabs/infrastructure) | Infrastructure provisioning and lifecycle management using Terraform. |
| [playbooks](https://github.com/SangkuriangLabs/playbooks) | Operating system provisioning and host configuration using Ansible. |
| [operations](https://github.com/SangkuriangLabs/operations) | Declarative application workloads using Docker Compose and Arcane. |
| [hub](https://github.com/SangkuriangLabs/hub) | Central documentation, architecture, inventory, and project identity. |

Each repository maintains a clearly defined scope and remains independently manageable with minimal cross-repository dependencies.

## Project Identity

- **Name:** SangkuriangLabs
- **Domain:** sangkurianglabs.com
- **Organization:** [SangkuriangLabs](https://github.com/SangkuriangLabs)
- **Visibility:** Private
- **Operating Model:** Single operator

---

Build what is needed. Keep it understandable. Evolve when necessary.
