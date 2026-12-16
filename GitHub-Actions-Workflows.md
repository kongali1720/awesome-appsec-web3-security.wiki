# GitHub Actions Workflows

## Overview

GitHub Actions automates security validation and software supply chain operations.

## Workflow Responsibilities

- SBOM generation.
- SPDX validation.
- Policy enforcement.
- Quality analysis.
- Checksum generation.
- Provenance generation.
- Artifact publication.
- Consumer verification.
- Vulnerability scanning.

## Workflow Triggers

Workflow triggers are defined individually in `.github/workflows/`.

Common triggers include:

- Push events.
- Pull request events.
- Scheduled execution.
- Manual workflow dispatch.

## Operational Guidance

1. Inspect workflow results.
2. Review failed jobs.
3. Inspect uploaded artifacts.
4. Verify provenance and checksums.
5. Investigate security findings.

## Related

- [[Security-Pipeline]]
- [[Supply-Chain-Security]]
- [[Testing-and-Validation]]
