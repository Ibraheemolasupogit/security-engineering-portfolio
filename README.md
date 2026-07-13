# Security Engineering Portfolio

**One recruiter-facing index for four independent cybersecurity engineering projects across SaaS security, identity governance, Snowflake data security, and compliance evidence automation.**

`Portfolio Index` `Documentation Only` `Four Specialist Repositories` `Synthetic / Offline Data` `No Production Integrations`

## Overview

This repository helps recruiters and reviewers understand how the four specialist repositories fit together. It does not contain duplicated source code, package dependencies, dashboards, copied outputs, deployment configuration, or Git submodules.

The portfolio demonstrates a security engineering pattern: identify posture or access risk, produce structured findings, map those findings to controls, and communicate evidence, remediation, and reporting outcomes.

## Portfolio Architecture

![Security Engineering Portfolio Architecture](assets/security-engineering-portfolio-architecture.svg)

The three domain repositories produce or represent SaaS, Snowflake, and IAM findings. The compliance dashboard is the reporting layer. Direct orchestration is not claimed unless implemented in the specialist repository; current cross-repository integration is offline or conceptual where documented.

## Featured Repositories

### [compliance-evidence-security-dashboard](https://github.com/Ibraheemolasupogit/compliance-evidence-security-dashboard)

**Purpose:** Consolidates offline SaaS, Snowflake, and IAM-style findings into evidence, risk, remediation, and reporting views.

- **Security domain:** GRC, compliance evidence, remediation visibility.
- **Implementation status:** Implemented with offline sample data.
- **Key capabilities:** unified finding schema; control mapping; risk and evidence scoring; remediation SLA tracking.
- **Why it matters:** It shows how raw findings become stakeholder-ready evidence, executive summaries, technical reports, and remediation plans.
- **Repository:** [github.com/Ibraheemolasupogit/compliance-evidence-security-dashboard](https://github.com/Ibraheemolasupogit/compliance-evidence-security-dashboard)

### [identity-access-governance-automation](https://github.com/Ibraheemolasupogit/identity-access-governance-automation)

**Purpose:** Detects identity and access governance risks using offline fixtures, with a guarded Microsoft Graph foundation for read-only live collection.

- **Security domain:** IAM, least privilege, SaaS access governance.
- **Implementation status:** Implemented with offline sample data; guarded read-only integration foundation.
- **Key capabilities:** privileged identity checks; stale account and guest review; service principal and application permission checks; access-review gap reporting.
- **Why it matters:** It turns common identity risk themes into evidence, risk scoring, remediation guidance, and access governance reports.
- **Repository:** [github.com/Ibraheemolasupogit/identity-access-governance-automation](https://github.com/Ibraheemolasupogit/identity-access-governance-automation)

### [snowflake-data-security-monitor](https://github.com/Ibraheemolasupogit/snowflake-data-security-monitor)

**Purpose:** Reviews Snowflake users, roles, grants, shares, stages, and data-protection posture using modular checks and synthetic sample outputs.

- **Security domain:** Snowflake data-platform security.
- **Implementation status:** Implemented with offline sample data; live scanner orchestration not claimed complete.
- **Key capabilities:** privileged exposure checks; broad grant and `PUBLIC` role review; share and external stage review; masking and row-access policy posture indicators.
- **Why it matters:** It demonstrates how data-platform metadata can reveal excessive access, sharing risk, and control gaps around sensitive data.
- **Repository:** [github.com/Ibraheemolasupogit/snowflake-data-security-monitor](https://github.com/Ibraheemolasupogit/snowflake-data-security-monitor)

### [saas-security-posture-monitor](https://github.com/Ibraheemolasupogit/saas-security-posture-monitor)

**Purpose:** Represents SaaS security posture assessment for Microsoft 365 and Entra-oriented configuration, identity, and application risk.

- **Security domain:** SaaS security posture.
- **Implementation status:** Not verified locally.
- **Key capabilities:** guest review; privileged-role review; OAuth/application risk assessment; access-control assessment.
- **Why it matters:** SaaS tenants can drift from secure baselines as users, guests, privileged roles, apps, and integrations change.
- **Repository:** [github.com/Ibraheemolasupogit/saas-security-posture-monitor](https://github.com/Ibraheemolasupogit/saas-security-posture-monitor)

## Capability Matrix

| Capability | SaaS | Snowflake | IAM | Compliance |
| --- | --- | --- | --- | --- |
| Configuration assessment | Not verified | Implemented | Partial | Not applicable |
| Identity and access review | Not verified | Implemented | Implemented | Partial |
| Data protection | Not applicable | Implemented | Partial | Partial |
| Risk scoring | Not verified | Implemented | Implemented | Implemented |
| Remediation guidance | Not verified | Implemented | Implemented | Implemented |
| Evidence generation | Not verified | Implemented | Implemented | Implemented |
| Compliance mapping | Not verified | Implemented | Implemented | Implemented |
| Executive reporting | Not verified | Implemented | Implemented | Implemented |

`Not verified` is used for the SaaS repository because it was not available for local inspection during this portfolio pass.

## Recommended Inspection Order

1. **Portfolio README:** Get the full map, limitations, and role fit first.
2. **Compliance Evidence & Security Reporting Dashboard:** Start with the final reporting layer to see the portfolio outcome: evidence, risk, remediation, and executive communication.
3. **Identity & Access Governance Automation:** Review the strongest inspected identity workflow, including offline checks and guarded Microsoft Graph foundations.
4. **Snowflake Data Security Monitor:** Review the data-platform control checks, Snowflake SQL concepts, and sample reporting.
5. **SaaS Security Posture Monitor:** Review SaaS posture coverage, while noting that this portfolio could not verify local implementation details.

This order starts with the portfolio story, then the consolidated reporting output, then the domain-specific security engines that supply or represent findings.

## Technology Coverage

- Python automation patterns for checks, scoring, exports, reports, and dashboards.
- Microsoft Graph and REST API concepts for identity and SaaS collection patterns.
- Snowflake SQL and metadata concepts for roles, grants, shares, stages, masking policies, and row-access policies.
- JSON and CSV evidence formats for portable findings and dashboard input.
- Configuration-driven controls, risk scoring, compliance mapping, and remediation tracking.
- Offline-safe tests, mocked integrations, synthetic data, Markdown reporting, and Streamlit dashboards in the specialist repositories.

See [docs/technology-matrix.md](docs/technology-matrix.md) for the detailed technology matrix.

## Role Alignment

This portfolio is most directly aligned to:

- SaaS Security
- IAM
- Data Security
- Cloud Security
- Security Automation
- GRC / Compliance
- Product Security support through posture and evidence workflows

See [docs/role-alignment.md](docs/role-alignment.md) for direct evidence, transferable evidence, portfolio simulation, and future capability boundaries.

## Accuracy, Limitations And Data Safety

This repository is a documentation and navigation index. The four specialist repositories are independent implementations and remain the source of truth for their own code, tests, outputs, and limitations.

- No specialist repository source code is copied here.
- No production credentials, tenant exports, Snowflake data, or live security outputs are included here.
- Data is synthetic, mocked, or offline where documented in the specialist repositories.
- Framework mappings are contextual portfolio references, not audit certification.
- Live integrations are not claimed unless the inspected repository implements them.
- Repository availability and implementation status may differ between projects.

## Documentation Links

| Document | Purpose |
| --- | --- |
| [Portfolio Architecture](docs/portfolio-architecture.md) | Explains how the four repositories relate. |
| [Capability Matrix](docs/capability-matrix.md) | Maps controls, automation, evidence, and remediation support. |
| [Technology Matrix](docs/technology-matrix.md) | Compares technologies and implementation patterns. |
| [Repository Guide](docs/repository-guide.md) | Helps reviewers choose the best specialist repository to inspect. |
| [Role Alignment](docs/role-alignment.md) | Maps evidence to security roles without overstating coverage. |
| [Contributing Guide](CONTRIBUTING.md) | Defines contribution scope for this documentation-only index. |
