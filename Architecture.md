Welcome to the DeploymentLens wiki!
# Architecture

## The problem it solves

Salesforce does not expose full deployment component detail via standard Apex
SObjects, so DeploymentLens makes **loopback REST callouts** — the org calling
its own APIs — authenticated through a Named Credential.

## Data flow

```
LWC dashboard
   └─ Apex DeploymentOverviewController
        ├─ recent list:   GET /services/data/v67.0/tooling/query/?q=SELECT … FROM DeployRequest
        └─ drill-down:    GET /services/data/v67.0/metadata/deployRequest/{id}?includeDetails=true
              (payload arrives under the "deployResult" key)
        both via callout:Deployment_Overview_Self  (Named Credential)
              └─ External Credential (OAuth 2.0 Client Credentials Flow)
                    └─ External Client App with a Run-As user
```

## Components

| Component | Role |
|---|---|
| `deploymentOverview` (LWC) | Container: search bar, row-limit selector, list/detail switching; App Builder-configurable |
| `deploymentList` (LWC) | Recent-deployments datatable |
| `deploymentDetail` (LWC) | Successes / Failures / Apex Tests tabs |
| `setupAssistant` (LWC) | Guided setup with org-computed values and diagnosed connection test |
| `DeploymentOverviewController` | Tooling API query + Metadata REST drill-down via Named Credential |
| `DeploymentOverviewSetupController` | Org URL computation (`Url.getOrgDomainUrl()`) and connection diagnostics |
| `DeploymentSummary` / `DeploymentDetail` | Typed DTOs parsed from the JSON payloads |

## Security posture

- **No session Ids** — all callouts use the Named Credential (AppExchange
  security review requirement).
- **Access gating** — every `@AuraEnabled` method checks the
  `Deployment_Overview_Access` custom permission.
- **Input validation** — deployment Ids validated against the `0Af` key
  prefix before any use.
- **`with sharing`** on all classes; errors surface as `AuraHandledException`.
- Secrets live only in the org's External Credential principal — never in
  code, metadata, or the package.

## Naming note

Internal API names use the `Deployment_Overview` / `deploymentOverview`
prefix (upgrade stability from the original working name); all user-facing
labels say DeploymentLens.
