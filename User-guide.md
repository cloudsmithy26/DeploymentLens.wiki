# User guide

> Images on this page are illustrative mockups of the UI with sample data.

## Recent deployments dashboard

![Recent deployments dashboard]
<img alt="image" src="https://github.com/user-attachments/assets/38b067c7-2abb-49af-8ecd-5718959a1935" />


Open the **DeploymentLens** tab. The table shows your most recent deployments:

- **Deployment Id** — click to open the drill-down
- **Status** — Succeeded (green), Failed (red), In Progress
- **Type** — Deploy vs. Validation (check-only)
- **Started by / Started** — who initiated it and when
- **Components / Comp. Errors** — deployed vs. total, and failure count
- **Tests / Test Errors** — completed vs. total, and failure count

**Row limit**: switch between the last 5, 10, or 20 with the "Show last"
dropdown. Admins can set the default per placement in Lightning App Builder.

**Search**: paste a Deployment Id (starts with `0Af`) into the search box and
press Enter to jump straight to it — useful when a CI/CD pipeline reports an
Id and you want details.

## Deployment drill-down

Click any deployment to open three tabs:

![Component failures drill-down]
<img alt="drilldown" src="https://github.com/user-attachments/assets/fafcfaab-d3e6-434c-bbfe-a357d8288e30" />

- **Successes** — every component deployed, with metadata type, API name,
  file, and action (Created / Changed / Deleted / No change). Filter by name
  or type with the search box.
- **Failures** — failed components with problem type and the full error
  message.
- **Apex Tests** — every test method that ran, with outcome, runtime, and for
  failures the message and stack trace. Failures sort first.

![Apex test results]
<img alt="apex-tests" src="https://github.com/user-attachments/assets/6586f098-bbe4-4cb9-9418-580644c9fe38" />
**Back to deployments** returns to the dashboard.

## Setup Assistant

![Setup Assistant]
<img alt="setup-assistant" src="https://github.com/user-attachments/assets/314b86b1-2ca6-4e00-8388-4ffdff437abd" />
Admins use the **DeploymentLens Setup** tab for the one-time org
configuration — see [Configuration](Configuration).

## Adding to Home pages and apps

Both the dashboard and the Setup Assistant are exposed to Lightning App
Builder — drag **DeploymentLens** onto any Home page or App page. The
"Default number of deployments" property (5/10/20) is configurable per
placement.

## Good to know

- History covers roughly the last 30 days (a Salesforce platform retention
  limit) — DeploymentLens is an operational view, not a permanent audit trail.
- Each refresh consumes one API call against org allocations.
- Access requires the **DeploymentLens User** permission set; users without it
  see a clear permission message rather than data.
