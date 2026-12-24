# pr-qa-copilot-release-check

A test fixture. It exists to check that a published release of [PR QA Copilot](https://github.com/ACHultman/pr-qa-copilot) works when it is used from another repository the way its README says. It is not a real site and nothing here is maintained.

What is in it:

- `site/`: a two-page static site (`/` and `/pricing`).
- `serve.js`: a small static file server with no dependencies.
- `.pr-qa-copilot/journeys.json`: one journey, home page to pricing.
- `.github/workflows/pr-qa-copilot.yml`: the workflow from the first example in the PR QA Copilot README, pinned to `ACHultman/pr-qa-copilot@v0`. The one addition is a step that serves `site/` on the runner, because this repository has no hosting.
- `.github/workflows/preview-deployment.yml`: stands in for a hosting provider's GitHub integration. It records a GitHub Deployment for the pull request's head commit whose URL is the server on the runner, so the Action finds its preview through deployment discovery and not through `base_url`.

Open a pull request and the Action should leave one comment with its report.
