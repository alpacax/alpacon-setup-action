# Alpacon Setup Action

[![GitHub marketplace](https://img.shields.io/badge/marketplace-setup--alpacon--cli-blue?logo=github)](https://github.com/marketplace/actions/setup-alpacon-cli)

Install the [Alpacon](https://alpacon.io) CLI on a GitHub Actions runner. The exec, cp and common actions run through it.

- [Official documentation](https://docs.alpacax.com/reference/actions/setup/)

## Why use this action?

- **The first step for the other Alpacon actions**—They sign in with a service token limited to what you allow, instead of an SSH key; this action installs the CLI they use
- **One-line setup**—A single step installs the CLI; no manual downloads or version pinning needed
- **Idempotent**—Skips installation if the CLI is already present, keeping workflows fast

## Usage

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Alpacon CLI
        uses: alpacax/alpacon-setup-action@v1

      - name: Deploy application
        uses: alpacax/alpacon-exec-action@v2
        with:
          workspace-url: ${{ secrets.ALPACON_WORKSPACE_URL }}
          service-token: ${{ secrets.ALPACON_SERVICE_TOKEN }}
          target: 'prod-server'
          script: cd /opt/myapp && git pull && npm install && pm2 restart app
```

## Inputs

This action requires no inputs.

## Supported runners

- `ubuntu-latest` (and other Ubuntu- or Debian-based runners with `apt-get`, `curl` and `sudo`)

The runner needs HTTPS access to `packages.alpacax.com`. The action checks the repository's signing key against a pinned SHA-256 checksum before it installs the CLI, and any failure stops the step.

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `alpacon: command not found` | Installation failed or PATH issue | Check runner is Ubuntu-based; re-run the workflow |
| `Could not download the Alpacon signing key` or `Could not refresh the Alpacon package index` | The runner can't reach the package repository | Allow HTTPS access to `packages.alpacax.com` |
| `The Alpacon signing key does not match its expected SHA-256 checksum` | A proxy changed the download, or the action version is out of date | Check that no proxy rewrites the response, and use `alpacax/alpacon-setup-action@v1` |
| Action passes but CLI missing | Step ordering issue | Ensure setup action runs before other Alpacon actions |

## Related actions

- [alpacon-exec-action](https://github.com/alpacax/alpacon-exec-action)—Execute shell commands on remote servers
- [alpacon-cp-action](https://github.com/alpacax/alpacon-cp-action)—Copy files to/from remote servers
- [alpacon-common-action](https://github.com/alpacax/alpacon-common-action)—Run any Alpacon CLI command

## Resources

- [GitHub Actions integration guide](https://docs.alpacax.com/integrate/github-actions/)
- [Alpacon CLI reference](https://docs.alpacax.com/reference/cli/)

## Releasing

When creating a new release, always update the `v1` major version tag:

```bash
git tag -f v1 v1.x.0
git push origin v1 --force
```

This ensures users referencing `@v1` automatically get the latest release.
