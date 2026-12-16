# SBOM Quality Intelligence

## Version

**v1.6.0 — SBOM Quality & Supply Chain Intelligence**

## Overview

The quality engine evaluates SBOM metadata completeness and dependency intelligence.

## Quality Dimensions

| Dimension | Description |
|---|---|
| PURL Coverage | Components with package identifiers |
| Version Coverage | Components with version information |
| License Coverage | Components with license metadata |
| Supplier Coverage | Components with supplier metadata |
| Unknown Licenses | License information requiring review |
| Dependency Classification | Direct and transitive relationships |

## Metadata Completeness

The metadata completeness score measures the availability of selected SBOM metadata.

**It is not a vulnerability score.**

## Dependency Intelligence

Dependency classification uses SPDX relationship information, including DESCRIBES and DEPENDS_ON.

Missing relationship data must be treated as unavailable or incomplete rather than assuming zero dependencies.

## Reporting

The quality engine supports:

- JSON scorecards.
- Markdown reports.
- Quality metrics.
- Threshold evaluation.
- Report-only threshold enforcement by default.

## Related

- [[SBOM-Engineering]]
- [[Policy-Engine]]
- [[Testing-and-Validation]]
