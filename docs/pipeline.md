# The pipeline, step by step

Three jobs, always in this order. A later job never runs after an earlier one failed.

```mermaid
flowchart TB
  subgraph guard["1 · Guard (always)"]
    g0[check inputs<br/>stack ∈ python·java·docker · trivy ∈ enforce·report] --> g1[Gitleaks<br/>whole git history, redacted]
    g1 --> g2[Trivy filesystem<br/>CRITICAL + HIGH, fixable only]
  end
  subgraph quality["2 · Quality (if tests or semgrep or sonarqube)"]
    q1[set up Python / Java] --> q2[tests + coverage]
    q2 --> q3[Semgrep p/default]
    q3 --> q4[SonarQube + wait for quality gate]
  end
  subgraph build["3 · Build (guard ok, quality ok or skipped)"]
    b1[docker buildx linux/arm64<br/>tag sha-xxxxxxx] --> b2[Trivy image]
    b2 --> b3{default branch,<br/>not a PR?}
    b3 -->|yes| b4[push ghcr.io] --> b5[keep the last 5 versions]
    b3 -->|no| b6[nothing published]
  end
  guard --> quality --> build
```

## What makes a run fail — and what doesn't

| Step | Fails the run when | Doesn't fail when |
|---|---|---|
| Gitleaks | a secret is found anywhere in history | — (rotate the secret, then rewrite or allow-list) |
| Trivy (deps + image) | `enforce` and a **fixable** CRITICAL/HIGH vulnerability | `report` mode · unfixed vulnerabilities |
| Tests (python) | a test fails | no tests found (exit 5 → notice) · pytest missing (installed, notice) |
| Tests (java) | `mvn verify` fails | no tests (surefire passes) |
| Semgrep | a finding of the `p/default` rules | switch off |
| SonarQube | quality gate red | no `SONAR_TOKEN` (e.g. Dependabot PRs get no secrets) → skipped with a notice |
| Build | Dockerfile fails | — |

## Branches and pull requests

| Event | Runs | Publishes |
|---|---|---|
| pull request | everything, image built and scanned | **nothing** |
| push to the default branch | everything | image `sha-<7>` + keeps the last 5 |
| `workflow_dispatch` ("Run build" in Backstage) | everything | image if on the default branch |

## Runners

Default `ubuntu-24.04-arm` (native ARM, free for **public** repos). Private repos fall back to an x86 runner — the
build job then sets up QEMU and still produces `linux/arm64` (slower).

## Reading a failed run

1. Open the run → the **first red step** is the cause; later steps are only skipped.
2. Gitleaks: the finding names file + commit (value redacted). Rotate the secret first — it's public already.
3. Trivy: the table lists package, installed and fixed version. Bump the dependency; if no fix exists it won't fail.
4. SonarQube: the step links to the project on sonar.everesto.live — open *New code*.
