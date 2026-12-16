# System Architecture

## Overview

The project provides a security engineering baseline for software composition analysis, SBOM quality assessment, policy enforcement, artifact integrity, provenance verification, and vulnerability intelligence.

## Logical Pipeline

```text
Source Repository
       |
       v
SBOM Generation (Syft)
       |
       v
SPDX Validation
       |
       v
SBOM Policy Engine
       |
       v
SBOM Quality Intelligence
       |
       v
Checksum + Provenance
       |
       v
Artifact Publication
       |
       v
Consumer Verification
       |
       v
Vulnerability Scanning
```

## Core Components

| Component | Responsibility |
|---|---|
| Syft | SBOM generation |
| SPDX | SBOM format and metadata |
| Policy Engine | Policy evaluation |
| Quality Engine | Metadata and dependency quality |
| SHA-256 | Artifact integrity |
| SLSA Provenance | Build provenance evidence |
| OSV | Vulnerability intelligence |
| GitHub Actions | Workflow orchestration |

## Security Principles

- Traceable workflows.
- Verifiable software artifacts.
- Explicit policy evaluation.
- Integrity verification before consumption.
- Transparent quality reporting.

## Related

- [[Security-Pipeline]]
- [[SBOM-Engineering]]
- [[Supply-Chain-Security]]
