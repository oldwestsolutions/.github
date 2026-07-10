# OldWest Organization Defaults

This repository contains GitHub organization-wide defaults for [OldWest](https://github.com/oldwest).

## Contents

```
.github/
├── profile/README.md       # Organization profile page
├── CONTRIBUTING.md         # Org-wide contribution guide
├── CODE_OF_CONDUCT.md      # Community standards
├── SECURITY.md             # Security reporting
├── ISSUE_TEMPLATE/         # Default issue templates
├── PULL_REQUEST_TEMPLATE.md
└── workflows/              # Org-level automation
```

## Organization Settings

Recommended GitHub organization settings:

| Setting | Value |
|---------|-------|
| Default repository license | Apache-2.0 |
| Base permissions | Read |
| Repository creation | Restricted to owners |
| Two-factor authentication | Required |
| Dependabot alerts | Enabled |
| Secret scanning | Enabled |
| Private vulnerability reporting | Enabled |

## Teams

| Team | Purpose |
|------|---------|
| `@oldwest/core-team` | Cross-cutting decisions |
| `@oldwest/security-team` | Security response |
| `@oldwest/docs-team` | Documentation |
| `@oldwest/infrastructure-team` | DevOps and SRE |
| `@oldwest/conduct-team` | Code of conduct enforcement |
| `@oldwest/treasury-team` | Funding and reward approval |

## Repository Creation Checklist

When creating a new OldWest repository:

1. Use Apache-2.0 license
2. Enable branch protection on `main`
3. Require PR reviews (minimum 1)
4. Require status checks (CI, Security)
5. Enable Dependabot and secret scanning
6. Add to appropriate GitHub team
7. Register in [org-config.json](https://github.com/oldwest/.github)

## Automation

Organization-level workflows sync defaults to member repositories. See `.github/workflows/` for sync policies.
