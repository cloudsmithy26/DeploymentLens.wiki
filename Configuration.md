# Configuration

One-time setup per org, about 10 minutes. The package ships the External
Credential and Named Credential; Salesforce never allows packages to include
OAuth secrets or org URLs, so those are configured here.

**Open App Launcher → DeploymentLens Setup first.** The Setup Assistant shows
your org's exact values with copy buttons and a Test connection button — use
it alongside this page.

## Step 1 — Create an External Client App

Setup → **External Client App Manager** → **New**:

1. External Client App Name: **DeploymentLens**. Contact Email: your email.
2. Expand **API (Enable OAuth Settings)** → check **Enable OAuth**.
3. **Callback URL**: paste the value from the Setup Assistant (required field, unused by this flow).
4. **OAuth Scopes**: add **Manage user data via APIs (api)**.
5. **Flow Enablement**: check **Client Credentials Flow**.
6. Keep everything else default → **Create**.

Then the policies — a separate tab, and the most-missed step:

7. Open the app → **Policies** tab → **Edit**.
8. Under **OAuth Flows and External Client App Enhancements**: check
   **Enable Client Credentials Flow** and set **Run As** to an admin user. Save.
9. Open **Consumer Key and Secret** and copy both values.

> New OAuth apps take 5–10 minutes to propagate. Testing sooner throws
> `invalid_client_id` even when everything is correct.

## Step 2 — Point the External Credential at this org

Setup → Named Credentials → **External Credentials** tab →
**DeploymentLens Self EC** → **Edit**:

1. Set the token endpoint to the Setup Assistant's value:
   `https://<your-org-domain>/services/oauth2/token`
2. Edit the **Admin** principal → paste the consumer key (Client Id) and
   consumer secret (Client Secret) from Step 1 → Save.

## Step 3 — Point the Named Credential at this org

Setup → Named Credentials → **DeploymentLens Self** → **Edit**:

1. Set **URL** to the org URL shown in the Setup Assistant.

> Never copy the URL from the browser address bar — that's the
> `.lightning.force.com` UI domain, which redirects API calls. The correct
> host always ends in `.my.salesforce.com`:

| Org type | URL pattern |
|---|---|
| Production | `acme.my.salesforce.com` |
| Developer Edition | `acme-dev-ed.develop.my.salesforce.com` |
| Scratch org | `random-words-1234.scratch.my.salesforce.com` |
| Sandbox | `acme--uat.sandbox.my.salesforce.com` |

## Step 4 — Test

Click **Test connection** in the Setup Assistant. On Success, open the
**DeploymentLens** tab. On failure, the result includes a diagnosis — see
**[Troubleshooting](Troubleshooting)**.
