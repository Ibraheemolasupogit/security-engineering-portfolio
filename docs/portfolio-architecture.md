# Portfolio Architecture

This portfolio presents four independent cybersecurity engineering repositories as one coherent security engineering story. Each repository remains separate because it models a different operational domain, data source, and control concern.

## Relationship

```text
SaaS Security Posture Monitor
Snowflake Data Security Monitor
Identity & Access Governance Automation
               ↓
Compliance Evidence & Security Reporting Dashboard
```

The first three repositories represent domain-focused security monitoring and governance layers:

- [SaaS Security Posture Monitor](https://github.com/Ibraheemolasupogit/saas-security-posture-monitor): Microsoft 365 and Entra-oriented SaaS posture, guest, privileged-role, OAuth/application, and access-control assessment.
- [Snowflake Data Security Monitor](https://github.com/Ibraheemolasupogit/snowflake-data-security-monitor): Snowflake users, roles, grants, privileged exposure, shares, stages, masking policy indicators, and row-access policy indicators.
- [Identity & Access Governance Automation](https://github.com/Ibraheemolasupogit/identity-access-governance-automation): privileged identities, stale users, guests, service principals, application permissions, and access-review gaps.

The fourth repository is the reporting and evidence layer:

- [Compliance Evidence & Security Reporting Dashboard](https://github.com/Ibraheemolasupogit/compliance-evidence-security-dashboard): consolidated findings, control mapping, risk and remediation visibility, executive reporting, technical reporting, and compliance evidence packs.

## Integration Status

The dashboard repository currently consumes offline sample findings from SaaS, Snowflake, and IAM-style sources. It should be read as an implemented offline consolidation and reporting layer, not as proof that direct automated integration with the other three repositories has been completed.

Where direct automated integration has not been implemented, the dashboard consumes or represents findings conceptually through normalized sample data.

## Design Pattern

The architecture demonstrates a common security engineering workflow:

1. Collect or simulate security-relevant data from operational systems.
2. Evaluate that data against security controls and governance expectations.
3. Normalize findings into structured JSON or CSV outputs.
4. Score risk and map findings to control frameworks.
5. Produce evidence, remediation guidance, technical reports, and executive summaries.
6. Present results in dashboard views for security, platform, GRC, and leadership audiences.

## Boundaries

This repository does not orchestrate the specialist repositories. It is not a runtime dependency, package, deployment layer, shared library, or submodule parent. Each specialist repository should be evaluated independently for implementation details.
