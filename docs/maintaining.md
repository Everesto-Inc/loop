# Changing Loop safely

Every app pins Loop to a **commit SHA** (with the version as a comment). A change to Loop reaches an app only when
that app's `ci.yml` is moved to the new SHA — so a mistake here can't break every build at once.

```mermaid
flowchart LR
  E[edit pipeline.yml<br/>on a branch] --> T[test: point ONE app's ci.yml<br/>at the branch SHA in a PR]
  T --> M[merge to main · tag vX.Y.Z]
  M --> U[move apps to the new SHA<br/>Backstage writes it on the next Edit pipeline]
  U --> R[release note in this page's history]
```

## Rules

1. **Self-contained:** `pipeline.yml` and `guard.yml` reference no other Loop ref — one pinned SHA = one exact
   pipeline.
2. **Pin every third-party action by full SHA** with the version as a comment (`@3d3c42e… # v7.0.1`). Dependabot
   proposes bumps.
3. **Backwards compatible inputs:** add inputs with defaults; never rename or remove one in a minor version.
4. **Never weaken the always-on checks** (Gitleaks, Trivy, build) — they are the platform's minimum.
5. Semantic versions: patch = fix, minor = new input / behaviour behind a switch, major = breaking (new file name).
6. Update [Inputs, outputs & stacks](reference.md) and the header comment of `pipeline.yml` in the same commit.

## Versions

| Version | Change |
|---|---|
| v1.2.0 | every check its own job, all in parallel (Gitleaks, Trivy deps, tests, lint, Semgrep, image build + Trivy); SonarQube right after the tests (coverage handed over); build cached in GitHub Actions (`mode=max`, one cache per image); `publish` only after everything passed (rebuild from cache + push); new `lint` / `lint-command` switch; old versions pruned per image |
| v1.1.2 | tests: no tests = skipped, failing test = stop, pytest auto-installed |
| v1.1.1 | static build job name; docs pass `SONAR_TOKEN` explicitly |
| v1.1.0 | `pipeline.yml` with switches + Trivy enforce/report |
| v1.0.0 | stage by stage (`guard.yml` + `stages/*` composite actions) |

## Where Backstage depends on Loop

`backstage-app/packages/backend/src/modules/everestoLoop.ts` generates `ci.yml`, reads the switches and flips them,
and holds **the pinned SHA new apps get**. When you release a Loop version, update that constant (and its tests) so
new pipelines start on it; scorecards treat "latest Loop" as part of *Gold*.
