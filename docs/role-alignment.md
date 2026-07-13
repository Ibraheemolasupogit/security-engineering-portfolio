# Role Alignment

This portfolio maps practical security engineering evidence to common cybersecurity roles. It separates direct evidence from transferable evidence, portfolio simulation, and future capability so reviewers can evaluate the work without overstated claims.

## SaaS Security

- **Direct evidence:** [saas-security-posture-monitor](https://github.com/Ibraheemolasupogit/saas-security-posture-monitor) is the named SaaS posture project focused on Microsoft 365 and Entra-oriented configuration, identity, guests, privileged roles, OAuth/application risk, and access-control assessment.
- **Transferable evidence:** The IAM project demonstrates identity and application-permission governance patterns that are relevant to SaaS environments.
- **Portfolio simulation:** The compliance dashboard includes SaaS-style offline findings as part of consolidated reporting.
- **Future capability:** Direct automated integration between the SaaS repository and the dashboard is conceptual unless implemented in the specialist repositories.

## IAM

- **Direct evidence:** [identity-access-governance-automation](https://github.com/Ibraheemolasupogit/identity-access-governance-automation) implements offline checks for privileged identities, stale accounts, guests, group ownership, service principals, risky application permissions, and access-review gaps.
- **Transferable evidence:** The reporting and remediation outputs support access owner review, least-privilege decisions, and governance communication.
- **Portfolio simulation:** Sample data is synthetic and designed for reviewability.
- **Future capability:** Microsoft Graph live mode is guarded and read-only; production write-back remediation is not implemented.

## Data Security

- **Direct evidence:** [snowflake-data-security-monitor](https://github.com/Ibraheemolasupogit/snowflake-data-security-monitor) includes Snowflake-focused checks for privileged exposure, broad privileges, dormant or disabled users, risky public grants, external stages, outbound shares, and missing masking or row-access policy indicators.
- **Transferable evidence:** The project shows how data-platform metadata can support access review, data-protection posture, risk scoring, and remediation reporting.
- **Portfolio simulation:** Outputs and dashboard behavior are based on synthetic sample data or mocks where documented.
- **Future capability:** Live Snowflake scanner orchestration is not claimed complete in this portfolio.

## Cloud Security

- **Direct evidence:** The Snowflake and IAM projects demonstrate review patterns for managed cloud services, identities, workload access, grants, shares, and platform configuration signals.
- **Transferable evidence:** SaaS posture, identity governance, and data-platform monitoring are common cloud security responsibilities.
- **Portfolio simulation:** The compliance dashboard consolidates offline findings rather than calling live cloud or SaaS APIs.
- **Future capability:** Scheduling, alerting, ticketing, and direct production integrations are outside this index unless implemented in a specialist repository.

## Security Automation

- **Direct evidence:** The inspected repositories include modular checks, JSON/CSV exports, risk scoring, Markdown reporting, Streamlit dashboards, mocked tests, and offline-safe workflows.
- **Transferable evidence:** The architecture demonstrates how manual review activities can become repeatable evidence and remediation workflows.
- **Portfolio simulation:** Some outputs are synthetic to keep the projects safe and reviewable.
- **Future capability:** Full production orchestration, monitoring schedules, and automated remediation are not claimed here.

## GRC / Compliance

- **Direct evidence:** [compliance-evidence-security-dashboard](https://github.com/Ibraheemolasupogit/compliance-evidence-security-dashboard) implements offline finding ingestion, schema normalization, validation, control mapping, evidence quality scoring, remediation SLA tracking, reports, and dashboard views.
- **Transferable evidence:** The dashboard connects technical findings to control coverage, owner accountability, remediation status, and stakeholder communication.
- **Portfolio simulation:** Framework mappings are contextual examples and are not audit certification.
- **Future capability:** Live ingestion from the other three repositories is conceptual where direct orchestration has not been implemented.

## Product Security Support

- **Direct evidence:** This four-project index does not primarily demonstrate product security engineering or DevSecOps delivery.
- **Transferable evidence:** SaaS posture review, identity governance, risk reporting, and control evidence can support product security assurance conversations.
- **Portfolio simulation:** Product Security relevance is inferred from posture and evidence workflows, not from product code review or secure SDLC implementation in this index.
- **Future capability:** Product Security and DevSecOps depth should be evaluated in separate repositories if those are part of the broader portfolio.
