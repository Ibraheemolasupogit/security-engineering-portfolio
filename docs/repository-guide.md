# Repository Guide

Use this guide to decide which specialist repository to review first.

## Start Here By Interest

| Interest | Start with | Repository |
| --- | --- | --- |
| SaaS security posture, Microsoft 365 and Entra-oriented configuration, guest access, privileged roles, OAuth/application risk | SaaS Security Posture Monitor | [saas-security-posture-monitor](https://github.com/Ibraheemolasupogit/saas-security-posture-monitor) |
| Snowflake security, data access, roles, grants, shares, masking policy indicators, row-access policy indicators | Snowflake Data Security Monitor | [snowflake-data-security-monitor](https://github.com/Ibraheemolasupogit/snowflake-data-security-monitor) |
| IAM automation, identity governance, least privilege, guests, service principals, application permissions, access reviews | Identity & Access Governance Automation | [identity-access-governance-automation](https://github.com/Ibraheemolasupogit/identity-access-governance-automation) |
| Compliance evidence, remediation tracking, risk reporting, dashboards, control mapping | Compliance Evidence & Security Reporting Dashboard | [compliance-evidence-security-dashboard](https://github.com/Ibraheemolasupogit/compliance-evidence-security-dashboard) |

## Suggested Review Path

1. Read the README in this portfolio repository for the overview and capability matrix.
2. Review [portfolio-architecture.md](portfolio-architecture.md) to understand how the repositories relate.
3. Open [identity-access-governance-automation](https://github.com/Ibraheemolasupogit/identity-access-governance-automation) for a complete offline IAM workflow with guarded Microsoft Graph foundations.
4. Open [compliance-evidence-security-dashboard](https://github.com/Ibraheemolasupogit/compliance-evidence-security-dashboard) to see evidence consolidation, remediation tracking, and reporting.
5. Open [snowflake-data-security-monitor](https://github.com/Ibraheemolasupogit/snowflake-data-security-monitor) for Snowflake security controls, metadata concepts, and data-platform evidence outputs.
6. Open [saas-security-posture-monitor](https://github.com/Ibraheemolasupogit/saas-security-posture-monitor) for SaaS posture coverage around Microsoft 365 and Entra-oriented configuration, identity, and application risk.

## Implementation Status Notes

- `saas-security-posture-monitor` was not available locally for inspection, so this portfolio does not make detailed implementation claims about it.
- `snowflake-data-security-monitor` shows implemented modular checks, exports, reports, fake sample outputs, and dashboard fallback behavior, while scanner orchestration and live Snowflake assessment are not presented here as complete.
- `identity-access-governance-automation` shows implemented offline synthetic workflows and guarded read-only Microsoft Graph foundations; production remediation and Graph write-back are not implemented.
- `compliance-evidence-security-dashboard` shows implemented offline consolidation, reporting, dashboarding, and remediation tracking over sample findings; live integrations are not implemented.

## Repository Boundaries

Each specialist repository is intentionally independent. This index does not provide shared code, deployment automation, runtime orchestration, package dependencies, or Git submodules.
