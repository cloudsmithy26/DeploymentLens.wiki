# Troubleshooting

The Setup Assistant's **Test connection** button diagnoses most of these
automatically. Full reference:

## Setup and connection errors

| Symptom | Cause | Fix |
|---|---|---|
| `invalid_grant: no client credentials user enabled` | The External Client App has no Run-As user | App → **Policies** tab → Edit → OAuth Flows → enable Client Credentials Flow **and** set Run As |
| `invalid_client_id` | New OAuth app still propagating | Wait 5–10 minutes and retry |
| HTTP 302 / "Redirected to …" | Named Credential URL is the wrong host — usually `.lightning.force.com` copied from the address bar | Set the URL to the Setup Assistant's value (`…my.salesforce.com`) |
| HTTP 401 | Wrong consumer key/secret, or Client Credentials Flow not enabled in the app's OAuth settings | Re-copy key/secret onto the Admin principal; verify both flow checkboxes (Settings **and** Policies) |
| HTTP 403 | Run-As user lacks permissions | Give the Run-As user API Enabled and deploy-visibility permissions (or use an admin) |
| "We couldn't access the credential(s)…" | User lacks External Credential principal access, or the principal has no saved secret | Assign the **DeploymentLens User** permission set; re-save the Admin principal with key/secret |
| "You do not have permission to view deployment details" | Missing the app's custom permission | Assign the **DeploymentLens User** permission set |

## Data questions

| Symptom | Explanation |
|---|---|
| Dashboard is empty, no error | No deployments in the last ~30 days — Salesforce only retains recent history. Deploy anything and refresh. |
| A deployment I know happened isn't listed | Same retention limit, or it ran in a different org (each org only sees its own deployments). |
| Drill-down fails on a huge deployment | Deployments with 10,000+ components can exceed platform response-size limits. |
| Search says "Invalid deployment Id" | Ids must start with `0Af` — copy the full 15/18-character Id. |

## Still stuck?

Open an issue with the exact error text, your org type (production / sandbox /
scratch), and which step of [Configuration](Configuration) you completed.
