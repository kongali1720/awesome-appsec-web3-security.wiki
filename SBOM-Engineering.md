# SBOM Engineering

## Overview

A Software Bill of Materials (SBOM) provides an inventory of software components and their associated metadata.

## Technology

### Syft

Syft is used for software composition analysis and SBOM generation.

### SPDX

SPDX provides a standardized format for representing software component information.

## Engineering Workflow

```text
Source
  |
  v
Syft Generation
  |
  v
SPDX Document
  |
  v
Validation
  |
  v
Policy Evaluation
  |
  v
Artifact Storage
```

## Important SBOM Metadata

- Component name.
- Version.
- Package URL (PURL).
- Supplier.
- License information.
- Dependency relationships.

## Quality Considerations

An SBOM is only as useful as the accuracy and completeness of its metadata.

## Related

- [[SBOM-Quality-Intelligence]]
- [[Policy-Engine]]
- [[Supply-Chain-Security]]
