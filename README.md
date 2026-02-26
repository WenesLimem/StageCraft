# StageCraft

StageCraft is a lightweight project skeleton that separates **dev** and **prod** environments while keeping a mirrored folder structure and wiring in a simple CI pipeline via GitHub Actions.

## Folder structure

```text
project-root/
├─ dev/
│  ├─ src/        # Application code, scripts, templates for dev
│  ├─ infra/      # Infrastructure as Code / deployment scripts for dev
│  ├─ config/     # Dev-specific configuration (env files, YAML, JSON)
│  └─ docs/       # Dev environment documentation and notes
├─ prod/
│  ├─ src/        # Application code, scripts, templates for prod
│  ├─ infra/      # Infrastructure as Code / deployment scripts for prod
│  ├─ config/     # Prod-specific configuration (env files, YAML, JSON)
│  └─ docs/       # Prod environment documentation and runbooks
└─ .github/
   └─ workflows/
      └─ ci.yml   # CI pipeline definition