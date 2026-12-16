# TriageGrid

Stop clicking through dozens of pipeline reports. Get a single Cross-Version Failure Matrix directly in your GitHub Job Summary.

![TriageGrid Failure Matrix](docs/matrix.png)

## Supported Formats

- JUnit XML (`<testsuite>` and `<testsuites>`)
- Robot Framework (`output.xml`)

## Quick Start

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate failure matrix
        uses: BlackPhoenixr/TriageGrid@v1.0.0
        with:
          reports-dir: test-results
```

Set `reports-dir` to the directory containing your XML reports; it defaults to `sample_reports`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `reports-dir` | No | `sample_reports` | Directory containing XML reports. |
| `comment-on-pr` | No | `false` | Post or update a pull request comment with the failure matrix when triggered by a `pull_request` event. |

To enable pull request comments, set `comment-on-pr: true` and grant the job's `GITHUB_TOKEN` the `pull-requests: write` permission:

```yaml
permissions:
  pull-requests: write

steps:
  - uses: BlackPhoenixr/TriageGrid@v1.0.0
    with:
      reports-dir: test-results
      comment-on-pr: true
```

## Outputs

| Name | Description |
|---|---|
| None declared | The action appends the generated matrix to the GitHub Job Summary. |

## License

This project is licensed under the MIT License.
