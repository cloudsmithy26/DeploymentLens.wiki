# Installation

## Requirements

- Salesforce org on API v67.0+ (Summer '26 or later), Lightning Experience
- Admin access for installation and the one-time credential setup

## Install the package

Log into the target org, then open the install URL:

| Org type | Install URL |
|---|---|
| Production / Developer Edition | https://login.salesforce.com/packaging/installPackage.apexp?p0=04tbm000000aXzxAAE|
| Sandbox | https://test.salesforce.com/packaging/installPackage.apexp?p0=04tbm000000aXzxAAE |

Get the current `04t…` version Id from the [Releases page](https://github.com/OWNER/REPO/releases).
Choose **Install for Admins Only** (recommended) — access is granted per-user
via the permission set.

CLI alternative:

```bash
sf package install -p <PACKAGE_VERSION_ID> -o TargetOrg -w 10
```

## Assign access

Setup → Permission Sets → **DeploymentLens User** → Manage Assignments → add
every user who should see the app. The permission set bundles Apex class
access, tab visibility, the app's custom permission, and External Credential
principal access — one assignment covers everything.

```bash
sf org assign permset -n Deployment_Overview_User -o TargetOrg
```

## Next step

The app shows no data until the org is configured — continue to
**[Configuration](Configuration)**.
