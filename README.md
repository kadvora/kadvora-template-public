# Kadvora Public Repository Template

Minimal public repository template for open-source projects under the `kadvora` organization.

## Setup after creating a repository from this template

1. Enable the local Gitleaks pre-commit hook on each clone:
   ```bash
   git config core.hooksPath .githooks
   ```
2. In **Settings -> General -> Pull Requests**, enable **Automatically delete head branches**.
3. Update `README.md`, `LICENSE` (defaults to MIT), and `test_command` in `.github/workflows/ci.yml` for your project stack.

## Security

See the organization security policy in `kadvora/.github` (`SECURITY.md`) to report vulnerabilities privately via GitHub Security Advisories.
