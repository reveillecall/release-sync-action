# Reveille release sync

A GitHub Action that re-audits a product after each release with
[Reveille](https://reveillecall.com) and writes the result to the job summary. It uses no
secrets and writes nothing outside the job.

## Usage

`npx @reveille/cli audit` adds this workflow for you when a product needs it. To add it by hand,
save it as `.github/workflows/reveille-release-sync.yml`:

```yaml
name: Reveille release sync
on:
  release:
    types: [published]
permissions:
  contents: read
jobs:
  release-sync:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: reveillecall/release-sync-action@<commit sha> # v1.1.0
        with:
          domain: example.com
```

Pin the action to a full commit SHA. Reveille's `release_sync.action` rule accepts only the
commits it knows.

## Inputs

| Input         | Required | Default | Meaning                                          |
| ------------- | -------- | ------- | ------------------------------------------------ |
| `domain`      | yes      |         | The product domain to audit, such as example.com |
| `cli-version` | no       | `1.1.0` | Exact version of `@reveille/cli` to run          |

The job fails only when the audit itself fails. Open items (exit code 3) are reported in the
summary, and `npx @reveille/cli next` in the repository works through them.

## License

Apache-2.0
