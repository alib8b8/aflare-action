# aflare-action

Run [aflare](https://github.com/alib8b8/aflare) AI workflows in GitHub Actions — deterministic YAML pipelines with 70 built-in nodes, LLM steps, SSRF protection, and tamper-evident audit trails. The action installs a checksum-verified prebuilt binary in seconds (no Docker build, no compilation) and **your data never leaves the runner**.

## Usage

```yaml
- uses: alib8b8/aflare-action@v1
  with:
    workflow: .aflare/pr-review.yaml
    set: |
      pr_number=${{ github.event.pull_request.number }}
```

### Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `version` | `latest` | aflare release to install (e.g. `v0.11.0`). Pin for reproducible CI. |
| `workflow` | — | Path to the workflow YAML to run (relative to `working-directory`). Omit to only install the CLI for later steps. |
| `set` | — | Workflow parameters, one `KEY=VALUE` per line (forwarded as `--set`; referenced in templates as `{{var.KEY}}`). |
| `safe-mode` | `false` | Run with `execute` and external nodes disabled. |
| `validate-only` | `false` | Validate the workflow without executing it. |
| `working-directory` | `.` | Working directory for the run. |
| `token` | `github.token` | Token used to resolve the latest release (avoids API rate limits). |

### Outputs

| Output | Description |
|--------|-------------|
| `version` | Installed aflare version. |
| `output` | Final output block of the workflow run (empty for validate-only / install-only). |

The step also appends a run summary (command, exit code, final output) to `$GITHUB_STEP_SUMMARY`.

## Examples

**Gate a PR on a review workflow** (the job fails when the workflow fails):

```yaml
on: pull_request
jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
      - uses: alib8b8/aflare-action@v1
        env:
          LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
        with:
          workflow: .aflare/pr-review.yaml
          set: |
            pr_number=${{ github.event.pull_request.number }}
            repo=${{ github.repository }}
```

**Install the CLI only**, then run several workflows in later steps:

```yaml
- uses: alib8b8/aflare-action@v1
- run: aflare validate .aflare/deploy.yaml
- run: aflare --safe-mode run .aflare/audit.yaml
```

**Scheduled content pipeline** with a pinned version:

```yaml
on:
  schedule:
    - cron: '0 6 * * *'
jobs:
  digest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: alib8b8/aflare-action@v1
        with:
          version: v0.11.0
          workflow: .aflare/daily-digest.yaml
      - uses: actions/upload-artifact@v4
        with:
          name: digest
          path: out/digest.md
```

## Notes

- **Secrets**: pass LLM keys / webhook URLs via `env:` or `secrets:` — aflare redacts 10+ secret patterns from logs. Never put them in `set:`.
- **Failure gating**: the action propagates aflare's exit code, so a failed workflow step fails the job. Use `continue-on-error: true` for report-only mode.
- **Runner support**: Linux and macOS runners on amd64/arm64.
- **Local-first**: aflare is local-first with no telemetry of your workflow payloads.

## About this repository

This is the Marketplace-facing wrapper; the implementation lives in
[`alib8b8/aflare/action`](https://github.com/alib8b8/aflare/tree/main/action) and is
referenced by immutable commit SHA. Issues and PRs belong in the main repo.

## License

AGPL-3.0 — same as [aflare](https://github.com/alib8b8/aflare).
