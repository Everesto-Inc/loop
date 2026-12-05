# The pipeline, step by step

Every check is its own job and they **all start at the same time**. Only SonarQube waits (for the tests' coverage),
and only `publish` waits for everything. A run takes as long as its slowest job, not the sum of all of them.

```mermaid
flowchart LR
  subgraph always["always"]
    g[Gitleaks<br/>whole history]
    d[Trivy filesystem<br/>CRITICAL + HIGH, fixable]
    b[Image build linux/arm64<br/>GitHub Actions cache] --> bi[Trivy image]
  end
  subgraph switches["switches"]
    t[tests + coverage] --> s[SonarQube<br/>quality gate]
    l[lint<br/>ruff · hadolint]
    sg[Semgrep]
  end
  g & d & bi & s & l & sg --> p{all passed and<br/>default branch?}
  p -->|yes| pub[publish: rebuild from cache<br/>push ghcr.io · keep last 5]
  p -->|no| none[nothing published]
```

| Job | Starts | Notes |
|---|---|---|
| Secrets (Gitleaks) | at once | also checks the inputs (stack, trivy) |
| Dependencies (Trivy) | at once | `report` mode never fails |
| Image (build + Trivy) | at once | buildx cache `type=gha,mode=max`, one cache per image — unchanged layers are not rebuilt |
| Tests + coverage | at once (switch) | hands coverage (+ Java classes) to SonarQube as an artifact (kept 1 day) |
| Lint | at once (switch) | python `ruff check` (your `pyproject.toml` rules) · `hadolint` errors on the Dockerfile · `lint-command` replaces ruff |
| Code security (Semgrep) | at once (switch) | `p/default` |
| Quality gate (SonarQube) | after the tests | never after failed tests; runs without coverage when tests are off |
| Publish (ghcr.io) | after **all** of the above | default branch only; rebuilds from the cache the build job filled (every layer a hit) and pushes — the image that was scanned |

## Faster runs from the app side (Backstage writes this into `ci.yml`)

- **Docs only → no run:** changes to `docs/**`, `mkdocs.yml`, `catalog-info.yaml`, `*.md` start no pipeline
  (push and pull request).
- **New push cancels the old run:** one run per branch — pushing again cancels the run still going, on pull
  requests and on `main`. A cancelled `main` run publishes nothing; the next one publishes an image that contains
  both commits.

## What makes a run fail — and what doesn't

| Step | Fails the run when | Doesn't fail when |
|---|---|---|
| Gitleaks | a secret is found anywhere in history | — (rotate the secret, then rewrite or allow-list) |
| Trivy (deps + image) | `enforce` and a **fixable** CRITICAL/HIGH vulnerability | `report` mode · unfixed vulnerabilities |
| Tests (python) | a test fails | no tests found (exit 5 → notice) · pytest missing (installed, notice) |
| Tests (java) | `mvn verify` fails | no tests (surefire passes) |
| Semgrep | a finding of the `p/default` rules | switch off |
| SonarQube | quality gate red | no `SONAR_TOKEN` (e.g. Dependabot PRs get no secrets) → skipped with a notice |
| Lint | ruff finds a problem · hadolint finds an **error** in the Dockerfile | switch off · hadolint warnings |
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

1. Open the run → the **red job** is the cause (jobs run side by side, so several can be red); `publish` is then
   skipped — nothing was pushed.
2. Gitleaks: the finding names file + commit (value redacted). Rotate the secret first — it's public already.
3. Trivy: the table lists package, installed and fixed version. Bump the dependency; if no fix exists it won't fail.
4. SonarQube: the step links to the project on sonar.everesto.live — open *New code*.
