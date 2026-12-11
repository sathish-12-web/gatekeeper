# GATEKEEPER

**A CI/CD security gate that aggregates SAST, dependency, secret, IaC, and container scanners into one normalized SARIF report, dedupes and triages the findings, only fails the build on _new_ issues, and posts the result as a PR comment.**


---

## Run it in 3 commands

```bash
pip install -e .
gatekeeper scan ./sample-vulnerable      # scans the seeded vulnerable repo
# -> writes gatekeeper-reports/{gatekeeper.sarif, gatekeeper-report.html, pr-comment.md}
# -> exits 1 because the gate failed (new high/critical findings present)
```

That's it. **No scanners need to be installed, no API keys, no network.** GATEKEEPER detects each real scanner on your `PATH` and runs it; if a scanner isn't installed it transparently falls back to a representative fixture so the whole pipeline still runs and is fully testable offline. (Install the real scanners :  `semgrep`, `pip-audit`, `gitleaks`, `trivy`, `checkov` :  and it uses them automatically; the bundled `Dockerfile` ships all five.)

> Install **editable** (`pip install -e .`) as shown :  the offline fixtures load from the repo-root `fixtures/` directory relative to the source tree, so an editable install (what the CLI, Docker image, and Action all use) finds them.

---

## What it actually does

```
   sources/                 GATEKEEPER pipeline                       outputs
 ┌───────────┐
 │  *.py     │   semgrep ─┐                                       ┌─ gatekeeper.sarif  → GitHub Security tab
 │  reqs.txt │  pip-audit ─┤                                      │
 │  secrets  │  gitleaks  ─┼─▶ normalize ─▶ dedup ─▶ triage ─▶    ├─ gatekeeper-report.html  (dashboard)
 │ Dockerfile│   trivy    ─┤   (→ Finding) (CWE axis) (LLM/mock)  │
 │  *.tf     │  checkov   ─┘             │                        └─ pr-comment.md     → PR comment
 └───────────┘                          ▼
                              baseline-diff ─▶ policy gate ─▶ exit 0 (pass) / 1 (fail)
```

1. **Five adapters** each wrap a best-of-breed OSS scanner (Semgrep / pip-audit / gitleaks / Trivy / Checkov) and normalize its native JSON into one common `Finding` model.
2. **Dedup** merges duplicate findings across tools on a normalized **CWE** axis.
3. **Triage** (deterministic mock by default, real LLM optional) explains each finding, suggests a fix, rates exploitability, and flags likely false positives.
4. **Baseline-diff** classifies every finding as `new` / `existing` / `fixed` versus a committed `baseline.sarif`.
5. **Policy** decides pass/fail and returns the **exit code** CI reads.
6. **Reports**: valid SARIF 2.1.0, an HTML dashboard, and a Markdown PR comment.

---

## Detection efficacy :  the four ideas this project is about

- **Precision vs recall.** Recall is "did we catch the real issues"; precision is "of what we flagged, how much was real". Running *more* scanners raises recall but floods you with duplicates and noise, which destroys precision :  so aggregation is only useful if you also dedup and triage.
- **Why aggregate + dedup.** Different scanners find different things and frequently flag the *same* weakness. GATEKEEPER normalizes every tool's rule id onto a shared **CWE class**, so the same hardcoded key reported by both gitleaks and Semgrep at the same line collapses into **one** finding (with both tools credited) instead of double-counting.
- **Baseline-diffing.** A repo with 400 known issues shouldn't block every PR forever. GATEKEEPER diffs against a committed baseline and, by default, only fails on findings that are **new** :  so you gate regressions, not legacy debt. Crucially the baseline identity is **line-independent** (a content fingerprint, not a line number), so inserting code above a finding doesn't make it look "new".
- **SARIF as the common format.** [SARIF 2.1.0](https://sarifweb.azurewebsites.net/) is the OASIS standard every modern scanner and GitHub's Security tab speak. By normalizing everything to SARIF, GATEKEEPER's output drops straight into the Security tab and any SARIF-aware tooling :  and LLM triage lets you shift the false-positive / false-negative tradeoff without changing that interchange format.

---

## Sample output

**Terminal:**

```
  GATEKEEPER  sample-vulnerable
  ----------------------------------------------------
  scanners : semgrep=fixture(8), pip-audit=fixture(5), gitleaks=fixture(2), trivy=fixture(3), checkov=fixture(4)
  findings : 22 raw -> 20 after dedup (2 merged)
  severity : Crit=4 High=11 Med=5 Low=0 Info=0
  baseline : 20 new, 0 existing, 0 fixed
  triage   : backend=mock, 1 likely FP suppressed
  reports  : gatekeeper.sarif (valid=True), gatekeeper-report.html, pr-comment.md
  ----------------------------------------------------
  - triage suppressed 1 likely false positive(s)
  - no baseline present: evaluating all findings
  - 15 finding(s) at or above High (threshold: High)
  GATE FAIL  (exit 1)
```

**PR comment** (excerpt :  note the cross-tool merge on the AWS key):

> ##  GATEKEEPER: gate failed
>
> | Severity | Critical | High | Medium | Low | Info | New |
> |---|---|---|---|---|---|---|
> | Count | 4 | 11 | 5 | 0 | 0 | **20** |
>
> ### New findings introduced by this change
> | Sev | Class | Location | Finding | Tools |
> |---|---|---|---|---|
> | Critical | `CWE-798` | `app.py:20` | Hardcoded AWS access key detected. | **gitleaks, semgrep** |
> | Critical | `CWE-502` | `Dockerfile` | CVE-2020-1747 in PyYAML 3.13 :  RCE via yaml.load. | trivy |
> | High | `CWE-89` | `app.py:28` | Formatted string in a SQL statement (SQL injection). | semgrep |

The HTML dashboard (`gatekeeper-reports/gatekeeper-report.html`) renders the same data with severity cards, the gate decision, per-scanner provenance, and expandable triage (explanation + fix) for every finding.

---

## The baseline workflow (the key demo)

```bash
# 1. First scan — no baseline, so every finding gates -> FAILS (exit 1)
gatekeeper scan ./sample-vulnerable

# 2. Accept the current state as the baseline (commit baseline.sarif)
gatekeeper baseline ./sample-vulnerable --out baseline.sarif

# 3. Re-scan against the baseline — nothing is new -> PASSES (exit 0)
gatekeeper scan ./sample-vulnerable --baseline baseline.sarif
```

Now only a *newly introduced* vulnerability flips the gate back to fail. `make demo` runs this whole story.

---

## GitHub Action

GATEKEEPER ships as a composite Action (`action.yml`). Minimal usage:

```yaml
permissions:
  contents: read
  security-events: write    # upload SARIF to the Security tab
  pull-requests: write      # post the PR comment

jobs:
  security-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: VISHNU0906/gatekeeper@v1
        with:
          path: .
          policy: gatekeeper-policy.yml
          baseline: baseline.sarif      # omit on first run to seed one
          fail-on: high
```

It installs GATEKEEPER, runs the scan, uploads the SARIF to the **Security tab**, comments the summary on the PR, and fails the job if the gate fails. A full example is in [`.github/workflows/example.yml`](.github/workflows/example.yml).

---

## CLI

```
gatekeeper scan <path> [options]
  --policy PATH        policy config (YAML/JSON); see gatekeeper-policy.yml
  --baseline PATH      committed baseline SARIF to diff against
  --fail-on LEVEL      critical|high|medium|low (default: high)
  --new-only/--all     gate only on NEW findings vs baseline (default) / all
  --out DIR            output dir for SARIF + HTML + PR comment
  --llm                use real LLM triage (needs GATEKEEPER_LLM_API_KEY)
  --force-fixture      ignore installed scanners; use fixtures (deterministic)

gatekeeper baseline <path> --out baseline.sarif    # snapshot a baseline
```

Exit codes: **0** gate passed · **1** gate failed (policy violated) · **2** error.

### Policy (`gatekeeper-policy.yml`)

```yaml
policy:
  fail_on: high                 # min severity that fails the build
  new_only: true                # only gate on new findings vs baseline
  ignore_false_positives: true  # drop triaged false positives before gating
  max_findings: null            # optional hard cap
```

### LLM triage

By default triage uses a **deterministic, offline heuristic** (`MockTriager`) that encodes real per-CWE remediation guidance and a corroboration-based false-positive rule :  no key, reproducible, used in tests. To use a real model, set `GATEKEEPER_LLM_API_KEY` (OpenAI-compatible; override `GATEKEEPER_LLM_BASE_URL` / `GATEKEEPER_LLM_MODEL`) and pass `--llm`. If the key is absent or a call fails, GATEKEEPER silently falls back to the mock so the gate never breaks on a flaky network.

---

## The seeded sample (`sample-vulnerable/`)

A small deliberately-vulnerable project so a scan produces real, varied findings:

| File | Weakness | CWE | Found by |
|---|---|---|---|
| `app.py` | SQL injection, command injection, `eval`, TLS off, MD5, hardcoded AWS key | 89, 78, 95, 295, 327, 798 | Semgrep (+ gitleaks on the key) |
| `requirements.txt` | flask / requests / PyYAML / Jinja2 / urllib3 pinned to CVE versions | 1395 | pip-audit |
| `Dockerfile` | old base-image CVEs, baked-in token, runs as root | 787, 502, 798 | Trivy / gitleaks |
| `terraform/main.tf` | public-read S3, no encryption, SSH open to `0.0.0.0/0` | 732, 311, 284 | Checkov |

---

## Testing

50 tests, all offline (no scanners, no network, no keys):

```bash
make test        # or: python -m pytest -q
```

Coverage of the load-bearing logic:
- **normalization** :  each adapter parses its native fixture; CWE axis resolves correctly.
- **dedup** :  proved in *both* directions: a genuine cross-tool duplicate merges to one (with both tools credited), while five distinct vulnerable dependencies do **not** collapse.
- **baseline-diff** :  new / existing / fixed classification, plus the line-drift test (a finding that moves lines stays `existing`, not `new`).
- **policy** :  exit codes for every gate path (threshold, new-only, FP suppression, max-findings).
- **SARIF** :  emitted logs validate against the vendored official OASIS 2.1.0 JSON schema.
- **end-to-end** :  `gatekeeper scan` via `CliRunner`, asserting exit codes and that valid SARIF + HTML + PR comment are written.

---

## How it's built

```
gatekeeper/
  models.py        Finding model, Severity, CWE normalization (the rule-class axis)
  adapters/        semgrep · pip_audit · gitleaks · trivy · checkov  (detect-or-fixture)
  sarif.py         emit + validate SARIF 2.1.0 (against the vendored schema)
  dedup.py         cross-tool merge on (file, line, CWE)
  triage.py        MockTriager (offline) + LLMTriager (opt-in)
  baseline.py      line-independent fingerprint diffing
  policy.py        gate + exit code
  report.py        HTML dashboard + PR comment (Jinja2)
  pipeline.py      scan → normalize → dedup → triage → baseline → policy
  cli.py           `gatekeeper scan` / `gatekeeper baseline`
fixtures/          representative per-tool outputs for offline runs
sample-vulnerable/ seeded vulnerable project
tests/             50 offline tests
action.yml         composite GitHub Action
```

---

## Roadmap

- More engines: Bandit, Grype, trufflehog, tfsec (additive, same `Adapter` contract).
- Cross-tool **CVE-alias** normalization so the same CVE from pip-audit and Trivy merges (today they stay separate by design :  different identifiers).
- Multi-model **voting** triage (agreement across models raises confidence).
- SBOM (CycloneDX) ingestion and VEX-style suppression files.
- A hosted dashboard and trend lines (findings over time, MTTR per class).
- `pre-commit` hook and GitLab CI template alongside the GitHub Action.

---

## License

MIT © 2026 Vishnu Kosuri. The `sample-vulnerable/` directory is intentionally insecure :  **do not deploy it.**

TigerGate CI/CD security scan test.
