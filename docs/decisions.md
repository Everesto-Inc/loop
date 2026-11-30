# Design decisions

## 1. One reusable workflow with switches (v1.1) instead of stages to assemble (v1.0)
v1.0 gave each app composite actions to arrange — flexible, but every `ci.yml` drifted and tools (Backstage) had to
parse free-form YAML. v1.1 makes an app's CI **one call with four switches**: easy to read, easy for Backstage to
generate and flip, identical security for everyone. **Price:** unusual needs go in `test-command` / `build-args`
or a job next to the Loop call.

## 2. Some checks can't be switched off
Secret scanning, dependency and image scanning, and the image build are the platform's minimum bar. `trivy: report`
exists for the moment a fix doesn't exist yet — it still scans, still shows findings, and Backstage flags the app.

## 3. Pinned by commit SHA
Tags can be moved; a SHA can't. Apps get Loop changes on purpose, one at a time.

## 4. Build on PRs, publish only from the default branch
A PR proves the image builds and is clean, but nothing unreviewed reaches the registry. Keeping the last 5 versions
fits the free 500 MB package quota and is what *Deploy to dev* offers.

## 5. ARM images, native ARM runners
The cluster is ARM (OCI A1). Public repos get free native `ubuntu-24.04-arm` runners — fast and free; that's one
reason repos are public by default.

## 6. CI never deploys
Loop ends at the image. Deploying is a human decision in Backstage (dev) and a reviewed PR (prod).
