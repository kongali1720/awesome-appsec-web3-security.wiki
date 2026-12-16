# SBOM Policy Engine

## Overview

The policy engine evaluates SBOM documents against configured security and compliance requirements.

## Policy Objectives

- Validate required metadata.
- Evaluate component identity.
- Check configured license requirements.
- Enforce selected SBOM rules.
- Produce evaluation results.

## Policy Configuration

Relevant repository configuration files:

- `sbom-policy.json`
- `sbom-quality-policy.json`

## Policy Evaluation

```text
SBOM Input
    |
    v
Policy Configuration
    |
    v
Rule Evaluation
    |
    v
Evaluation Report
    |
    v
Pass / Fail / Review
```

## Quality Thresholds

The quality engine supports report-only threshold evaluation by default. Enforcement behavior depends on configured policy.

## Related

- [[SBOM-Engineering]]
- [[SBOM-Quality-Intelligence]]
- [[Testing-and-Validation]]
