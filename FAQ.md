# FAQ

*** Why do I have to create the External Client App myself? *** 
Salesforce prohibits packages from shipping OAuth consumer secrets — every org
must own its credentials. DeploymentLens packages everything it legally can
(External Credential, Named Credential, principal access) and computes the
rest in the Setup Assistant.

*** Does it work in scratch orgs and sandboxes?*** 
Yes — same setup, different org URL. The Setup Assistant computes the correct
URL for whatever org it runs in, so the format differences are handled.

*** Why is history limited to ~30 days?*** 
The dashboard reads the Salesforce Tooling API `DeployRequest` object, which
the platform only retains for about 30 days. A permanent audit trail
(snapshots to a custom object) is a roadmap candidate.

*** Does it see deployments from CI/CD tools (Gearset, Copado, sf CLI…)?*** 
Yes. Anything that deploys through the Metadata API creates a `DeployRequest`
record — DeploymentLens shows them all regardless of source.

*** Can it cancel or retry a deployment?*** 
No — it's deliberately read-only. Visibility, not deployment execution.

*** What does it cost in API calls?*** 
One call per dashboard load/refresh, plus one per drill-down. There is no
background polling.

*** Who should get the permission set?*** 
Release managers, developers, and admins. Component names and test failures
reveal org internals, so treat it as a technical-audience tool.

*** Is it AppExchange-ready? *** 
The code follows security-review requirements (no session Ids, permission
gating, input validation, `with sharing`). Listing it requires converting to
a managed package with a registered namespace — see DEVELOPMENT.md.
* # FAQ

* **Why do I have to create the External Client App myself?**
* Salesforce prohibits packages from shipping OAuth consumer secrets — every org
* must own its credentials. DeploymentLens packages everything it legally can
* (External Credential, Named Credential, principal access) and computes the
* rest in the Setup Assistant.

* **Does it work in scratch orgs and sandboxes?**
* Yes — same setup, different org URL. The Setup Assistant computes the correct
* URL for whatever org it runs in, so the format differences are handled.

* **Why is history limited to ~30 days?**
* The dashboard reads the Salesforce Tooling API `DeployRequest` object, which
* the platform only retains for about 30 days. A permanent audit trail
* (snapshots to a custom object) is a roadmap candidate.

* **Does it see deployments from CI/CD tools (Gearset, Copado, sf CLI…)?**
* Yes. Anything that deploys through the Metadata API creates a `DeployRequest`
* record — DeploymentLens shows them all regardless of source.

* **Can it cancel or retry a deployment?**
* No — it's deliberately read-only. Visibility, not deployment execution.

* **What does it cost in API calls?**
* One call per dashboard load/refresh, plus one per drill-down. There is no
* background polling.

* **Who should get the permission set?**
* Release managers, developers, and admins. Component names and test failures
* reveal org internals, so treat it as a technical-audience tool.

* **Is it AppExchange-ready?**
* The code follows security-review requirements (no session Ids, permission
* gating, input validation, `with sharing`). Listing it requires converting to
* a managed package with a registered namespace — see DEVELOPMENT.md.
