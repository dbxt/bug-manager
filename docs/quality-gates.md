# Quality gates

## Current state

There is no test suite and no pull-request CI gate in the repository. `.github/workflows/deploy.yml` runs on pushes to `main` and stages `public/` with `.htaccess` before an FTPS deploy. Consequently, a push or merge to `main` is a live-deployment risk. No deploy or live probe is authorized by this documentation task.

## Risk and protected baselines

This is a public static site with low functional risk for documentation-only edits; deployment-on-main-push makes main changes operationally high consequence. Preserve application behavior, existing security/configuration files, and deployment workflow. Do not treat absence of tests as evidence of correctness.

## Bootstrap verification record

For this docs-only bootstrap, review the diff paths and documentation links, and run a Python syntax check for `serve.py`. No test suite or CI checks exist to run. No application, test, CI, or deployment files are changed. Do not claim a live-site check or deployment was performed.

## Future check triggers

For documentation-only changes, verify referenced paths and links and review the diff. For application changes, determine appropriate checks from the affected behavior and add no framework without approval. Any change affecting deploy configuration, secrets, hosting, or live behavior requires explicit owner authorization and review of the complete workflow before action.
