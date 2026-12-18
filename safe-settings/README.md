# Safe Settings

This repository is the Safe Settings admin repository. The configuration targets only straylight, packages, fstools, installer, and wintermute. It adds a `main` ruleset without deleting other rulesets, requires pull requests and the listed CI checks, and permits only squash merges using the PR title and body. The new ruleset requires no additional approvals; existing branch protections and rulesets still apply. Administrators do not bypass the new ruleset. Changes may take up to four hours to reconcile; this Actions deployment does not receive webhooks or provide PR dry-run checks.

## Setup

1. Create a GitHub App following the [Safe Settings app instructions](https://github.com/github-community-projects/safe-settings/blob/3.0.2/docs/deploy.md#create-the-github-app). Install it on this repository and the five target repositories. The App needs permissions to read this repository and manage repository administration on the targets; consult the upstream guide for the full permissions required by the features in use. Scheduled Actions sync does not require a webhook endpoint.
2. In this repository's Actions settings, set the `SAFE_SETTINGS_APP_ID` variable to the App ID and the `SAFE_SETTINGS_PRIVATE_KEY` secret to the **base64-encoded contents** of the App's private key. Do not commit the key.
3. Merge this configuration, then run **Safe Settings** manually with `apply` unchecked. Review the dry-run logs, including existing rules and permissions, before running it again with `apply` checked. Safe Settings reads configuration from the admin repository's default branch, not the workflow branch.
4. Verify the resulting merge settings and `main` rulesets on all five repositories. To enforce drift correction every four hours, set the repository Actions variable `SAFE_SETTINGS_SCHEDULED_APPLY` to `true`. Until then, scheduled runs are dry runs. A failed sync requires investigation in the workflow logs.

Safe Settings version 3.0.2 is pinned by commit in the workflow. Required check names must be updated here if the target CI jobs are renamed. Restrict changes to this admin repository and its Actions credentials: they control protections on the five target repositories.
