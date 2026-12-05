# Inputs, outputs & stacks

## Inputs (`with:`)

| Input | Type | Default | Meaning |
|---|---|---|---|
| `stack` | string | **required** | `python` · `java` · `docker` (docker = no language step; use `test-command`) |
| `tests` | bool | `true` | run install + tests + coverage |
| `test-command` | string | `''` | replaces the stack's default test command (e.g. `npm ci && npm test`, `bash ci/test.sh`) |
| `lint` | bool | `false` | python: `ruff check` · every stack: `hadolint` on the Dockerfile (errors fail) |
| `lint-command` | string | `''` | replaces the stack's default linter (e.g. `npx eslint .`); hadolint still runs |
| `python-version` | string | `3.12` | for `stack: python` |
| `java-version` | string | `21` | for `stack: java` (Temurin, Maven cache) |
| `semgrep` | bool | `false` | Semgrep `p/default`, fails on findings |
| `semgrep-args` | string | `''` | extra Semgrep arguments |
| `sonarqube` | bool | `false` | SonarQube scan + wait for the quality gate |
| `sonar-args` | string | `''` | e.g. `-Dsonar.exclusions=migrations/**` |
| `trivy` | string | `enforce` | `enforce` · `report` |
| `image` | string | `ghcr.io/<owner>/<repo>` | image name without tag (lowercase) |
| `context` · `dockerfile` | string | `.` · `Dockerfile` | docker build inputs |
| `build-args` | string | `''` | one `KEY=value` per line |
| `keep` | string | `5` | image versions kept in ghcr.io |
| `runner` | string | `ubuntu-24.04-arm` | runner label |

**Secrets:** only `SONAR_TOKEN` (optional). Pass it explicitly — never `secrets: inherit` (least privilege).
**Permissions:** `contents: read`, `packages: write`.

## Outputs

| Output | Example | Use |
|---|---|---|
| `image` | `ghcr.io/everesto-inc/agency-backend` | follow-up jobs |
| `tag` | `sha-0a2af82` | what Backstage offers in *Deploy to dev* |
| `pushed` | `'true'` | only true on the default branch |

## Stack defaults

| Stack | Setup | Default tests | Default lint |
|---|---|---|---|
| `python` | `setup-python` + `pip install -r requirements.txt [-r requirements-dev.txt]` | `python -m pytest --cov=. --cov-report=xml` | `ruff check` (+ hadolint) |
| `java` | `setup-java` Temurin + Maven cache | `mvn -B -ntp verify` | hadolint only — set `lint-command` |
| `docker` | none | none — set `test-command` (React apps: `npm ci && npm test`; multi-service: a script) | hadolint only — set `lint-command` |

## Real examples

```yaml
# a React app (agency-frontend)
with: { stack: docker, tests: true, test-command: 'bash ci/test.sh', semgrep: true, sonarqube: false, trivy: report }

# a multi-service repo: Loop once for the quality gate + the first image, then a matrix for the other images
# (agency-backend: tests: false in the matrix calls, they already ran once)
with: { stack: docker, tests: false, semgrep: false, sonarqube: false, trivy: report,
        image: ghcr.io/everesto-inc/agency-model-gateway, build-args: "SERVICE=model_gateway\nMODULE=model_gateway.main:app" }
```
