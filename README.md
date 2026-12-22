# Renovate Configuration

Shared Renovate presets to keep my projects up to date. Modular: extend the
`default` base, then add the mixins the repository needs.

## Usage

Add a `renovate.json` (or `.github/renovate.json`) to the consuming repository
and compose the presets:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>BenjaminVouillaume/renovate-config",
    "github>BenjaminVouillaume/renovate-config:github-actions",
    "github>BenjaminVouillaume/renovate-config:terraform"
  ]
}
```

For an OpenTofu repository, use `:opentofu` instead of `:terraform`.

## Presets

### `default` — base preset (always include it)

- Extends `config:best-practices` (dependency dashboard, GitHub Actions pinned to digests, config migration, ...)
- Runs on the 1st and 3rd Monday of the month between 6am and noon (Europe/Paris timezone)
- Lock file maintenance (e.g. `.terraform.lock.hcl` refresh, enabled weekly by `config:best-practices`) moved to the 1st Monday of the month, same hours
- Enables the `pre-commit` manager via `:enablePreCommit` (disabled in Renovate by default) and groups/automerges pre-commit updates (`minor`/`patch`/`pin`/`digest`; majors get individual PRs)

### `github-actions`

- Groups and automerges GitHub Actions updates (`minor`/`patch`/`pin`/`digest`; majors get individual PRs)
- Pinned digests carry the full version in their comment (`@<sha> # v4.2.1` instead of `# v4`) via `helpers:pinGitHubActionDigestsToSemver`

### `terraform`

- Groups Terraform updates into one PR (`terraform`, `terraform-version`, `tflint-plugin` managers; `minor`/`patch`/`pin`/`digest`; majors get individual PRs)
- No automerge: PRs are merged by hand

### `opentofu`

- Same as `terraform`, for OpenTofu repositories: use it instead of `terraform`, not alongside it
- Looks up providers and modules on the OpenTofu registry (`registry.opentofu.org`) instead of `registry.terraform.io`
- Drops the `terraform-version` manager (`.terraform-version` is a Terraform-only file)
