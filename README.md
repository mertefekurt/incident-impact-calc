# incident-impact-calc

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check incident-impact-calc`. This repository is archived.

Check incident impact notes for missing users, duration, and revenue context.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `vague-users` | high | Affected users are vague | Estimate affected user or tenant count |
| `unknown-duration` | medium | Incident duration is missing | Record detection, mitigation, and recovery timestamps |
| `unknown-revenue` | low | Revenue impact is missing | Estimate or explicitly mark not applicable |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/incident-impact-calc.git
cd incident-impact-calc
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
impact many users duration unknown revenue unknown severity high
```

```bash
incident-impact-calc examples/sample.txt
```

```text
# incident-impact-calc report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `vague-users` in `line:1`: affected users are vague
  - next: Estimate affected user or tenant count.
- **medium** `unknown-duration` in `line:1`: incident duration is missing
  - next: Record detection, mitigation, and recovery timestamps.
- **low** `unknown-revenue` in `line:1`: revenue impact is missing
  - next: Estimate or explicitly mark not applicable.
```

A record that passes every check looks like this:

```text
impact 420 users duration 37m revenue_estimate 1200 severity high
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/incident_impact_calc/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
