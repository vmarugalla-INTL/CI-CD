# Learning CI/CD

CI/CD automates the steps between changing code and releasing it:

- **Continuous integration (CI):** developers regularly merge changes, and an
  automated pipeline builds and tests them to catch problems early.
- **Continuous delivery:** changes that pass the pipeline are kept ready for
  release, with deployment initiated manually when appropriate.
- **Continuous deployment:** every change that passes the pipeline is
  automatically deployed, without a separate manual release step.

A typical pipeline checks out the code, installs dependencies, builds and tests
it, and then makes a successful build available for deployment. If a check
fails, the pipeline stops and reports the failure so it can be fixed before
release.

## Try CI with GitHub Actions

This repository does not yet contain an application, so the following example
uses a simple smoke check instead of a build or application tests. To try it,
create `.github/workflows/ci.yml` with:

```yaml
name: CI

on: [push, pull_request]

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check that the README is not empty
        run: test -s README.md
```

Commit the file on a branch and open a pull request. Open the repository's
**Actions** tab or the pull request's **Checks** tab to see the run and its
logs. A push or pull request starts the workflow; GitHub provides a runner,
checks out the repository, and runs the check. The command succeeds when
`README.md` exists and is not empty; otherwise the job fails.

For a real application, replace the smoke check with the project's install,
build, and test commands. A deployment job can then depend on successful checks
and target a staging or production environment. Use protected environments and
approvals when a human should authorize a release, and store deployment
credentials as GitHub secrets rather than in the repository. This example does
not deploy anything.

Learn more in the [GitHub Actions documentation](https://docs.github.com/actions)
and the [deployment documentation](https://docs.github.com/actions/deployment).
