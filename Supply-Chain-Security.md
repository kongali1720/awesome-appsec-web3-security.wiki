# Supply Chain Security

## Overview

Software supply chain security focuses on the integrity, authenticity, and traceability of software artifacts.

## Security Controls

### SHA-256 Checksums

Checksums help detect unexpected artifact modifications.

### SLSA Provenance

Provenance records provide information about how an artifact was produced.

### Consumer Verification

Consumer-side verification checks artifact integrity and available provenance evidence before use.

## Verification Flow

```text
Artifact
   |
   v
Download
   |
   v
Checksum Verification
   |
   v
Provenance Verification
   |
   v
Security Scanning
   |
   v
Verification Result
```

## Security Principles

- Verify before consuming.
- Preserve provenance evidence.
- Protect build workflows.
- Restrict publishing permissions.
- Record verification outcomes.

## Related

- [[SBOM-Engineering]]
- [[Security-Pipeline]]
- [[GitHub-Actions-Workflows]]
