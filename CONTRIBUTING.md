# Contributing

Thank you for helping keep this portfolio clear, accurate, and useful for recruiter review.

## Scope

This repository is a documentation-only portfolio index. Contributions should improve:

- README clarity
- repository navigation
- capability and technology mapping
- role alignment
- documentation validation

Do not add specialist repository source code, copied reports, dashboards, package dependencies, Docker, Terraform, deployment configuration, or Git submodules.

Do not describe a capability as implemented unless it is supported by the specialist repository's code, tests, documentation, or committed sample outputs. Use clear labels such as `Not verified`, `Partial`, `Implemented with offline sample data`, or `Conceptual integration only` when evidence is limited.

## Link Updates

Repository links should point to the four public specialist repositories:

- [saas-security-posture-monitor](https://github.com/Ibraheemolasupogit/saas-security-posture-monitor)
- [snowflake-data-security-monitor](https://github.com/Ibraheemolasupogit/snowflake-data-security-monitor)
- [identity-access-governance-automation](https://github.com/Ibraheemolasupogit/identity-access-governance-automation)
- [compliance-evidence-security-dashboard](https://github.com/Ibraheemolasupogit/compliance-evidence-security-dashboard)

## Documentation Style

- Keep language concise and recruiter-friendly.
- Prefer concrete security outcomes over marketing language.
- Make role relevance easy to scan.
- Keep tables aligned with the four independent specialist repositories.
- Treat each specialist repository as the source of truth for its own implementation details.
- Avoid unsupported production or live-integration claims unless the specialist repository clearly proves them.

## Validation

Before opening a pull request, run the same lightweight checks described in `.github/workflows/validate-docs.yml` or allow GitHub Actions to run them on the pull request.

The GitHub Actions workflow runs Markdown hygiene checks, repository URL checks, local Markdown link checks, and prohibited foundation-file checks.
