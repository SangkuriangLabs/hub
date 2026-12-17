# AGENTS.md

## Repository Purpose

This repository serves as the central knowledge base of SangkuriangLabs, containing project identity, architecture, engineering guidelines, inventory, and operational documentation.

SangkuriangLabs is a production-oriented personal homelab governed by the KISS principle.

Read `README.md` before making architectural or structural changes.

## Engineering Principles

- Prefer the simplest solution that satisfies the current requirements.
- Preserve extensibility without implementing hypothetical future requirements.
- Prefer native tooling, established conventions, and standard formats.
- Avoid unnecessary abstractions, dependencies, integrations, and automation.
- Keep solutions understandable, maintainable, and recoverable by a single operator.
- Maintain clear repository boundaries and resource ownership.
- Introduce complexity only when justified by actual requirements.

Production readiness does not require enterprise-scale complexity.

## Repository Boundaries

- `infrastructure`: Infrastructure provisioning and lifecycle management.
- `playbooks`: Operating system provisioning and host configuration.
- `operations`: Application workloads and service operations.
- `hub`: Project identity, architecture, inventory, and documentation.

Do not introduce executable infrastructure or workload configuration into this repository.

Keep repositories independently manageable. Avoid unnecessary cross-repository dependencies.

## Working Guidelines

- Inspect existing files and conventions before making changes.
- Make focused changes that directly address the requested task.
- Avoid unrelated refactoring or restructuring.
- Do not create placeholder files, empty directories, or speculative components.
- Prefer modifying existing documentation over creating redundant documents.
- Keep documentation consistent with the actual implementation.
- Clearly distinguish proposed architecture from verified infrastructure.
- Validate changes using appropriate native tooling when applicable.
- Report assumptions, limitations, unresolved issues, and validation results.

## Decision Boundaries

Make routine, low-risk implementation decisions using existing conventions.

Request explicit approval before:

- Introducing new technologies, dependencies, or architectural components.
- Changing repository responsibilities or established architecture.
- Performing destructive or irreversible operations.
- Modifying production resources or security-sensitive configurations.
- Introducing recurring costs.
- Expanding the scope beyond the requested task.

Present relevant trade-offs and recommend the simplest viable approach.

## Documentation Standards

- Use English for all repository content.
- Prefer plain Markdown and concise technical writing.
- Use consistent terminology and naming.
- Avoid redundant documentation and unnecessary formatting.
- Do not document assumptions as established facts.

## Security

- Never commit credentials, secrets, private keys, or sensitive state files.
- Treat infrastructure and operational information as private.
- Do not expose internal services or management interfaces without explicit approval.
- Preserve existing security controls.

## Definition of Done

A change is complete when it:

- Satisfies the requested requirements.
- Respects repository boundaries and engineering principles.
- Introduces no unnecessary complexity.
- Has been appropriately validated.
- Includes relevant documentation updates.
- Discloses any remaining limitations or risks.
