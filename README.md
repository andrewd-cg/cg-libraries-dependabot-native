# cg-libraries-dependabot-native

Demonstrates **GitHub-native Dependabot** configured against the
[Chainguard Libraries](https://www.chainguard.dev/libraries) npm registry
(`libraries.cgr.dev/javascript/`) using a long-lived pull token.

For the alternative approach — a manually triggered GitHub Actions workflow
using short-lived OIDC tokens — see
[`libraries-pipeline-demo`](https://github.com/andrewd-cg/libraries-pipeline-demo).

## How it works

`.github/dependabot.yml` declares the Chainguard registry as a private npm
registry. GitHub-hosted Dependabot polls weekly (and on-demand via the
"Check for updates" button), authenticates with the pull token stored in
Dependabot Secrets, and opens PRs for any updates it finds.

## One-time setup

### 1. Mint a Chainguard pull token

```sh
chainctl auth pull-token \
  --repository=javascript \
  --parent=<org-name> \
  --ttl=8760h \
  --name=andrewd-libraries-pipeline-demo
```

The output contains a **username** and **password** — both are needed.

### 2. Store the credentials as Dependabot Secrets

In this repo: **Settings → Secrets and variables → Dependabot → New repository secret**

Add two secrets (these names match what `.github/dependabot.yml` references):

| Name              | Value                                |
| ----------------- | ------------------------------------ |
| `CG_LIBRARIES_USER` | Username from the pull-token output |
| `CG_LIBRARIES_PASS` | Password from the pull-token output |

> Dependabot Secrets are a separate namespace from Actions Secrets. Make sure
> you're on the Dependabot tab — Actions secrets won't work here.

### 3. Enable Dependabot

**Settings → Code security → Dependabot version updates: Enable**

Also confirm **Dependency graph** is enabled (default-on for public repos).

## Running it

- **Scheduled:** weekly, as configured in `.github/dependabot.yml`.
- **On-demand:** **Insights → Dependency graph → Dependabot →** click
  **"Check for updates"** next to the npm ecosystem entry.

PRs (if any) will appear on the **Pull requests** tab, labeled `dependencies`.

## Rotating the token

The pull token above has a 1-year TTL. To rotate:

1. Re-run the `chainctl auth pull-token` command.
2. Update both Dependabot Secrets with the new username/password.

No code change required.
