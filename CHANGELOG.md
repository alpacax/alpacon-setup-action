# Changelog

## Unreleased

- Install the CLI from `packages.alpacax.com`, with a signing key checked against a pinned SHA-256 checksum
- Fail the step with a clear message when a download, checksum, index refresh or install fails
- Keep the install working when another APT repository on the runner is unavailable

## v1.1.0

- Add `set -e` for immediate failure on errors
- Add `curl -sS` for visible error output during installation
- Skip installation if CLI is already present
- Improve documentation and add troubleshooting guide

## v1.0.0

- Initial release
- Install Alpacon CLI via apt in GitHub Actions workflows
