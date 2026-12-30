**Wizard Extension Plan**
- Embed the three provided workflows (`ci.yml`, `common_deploy.yaml`, `common_deploy_feature.yaml`) under a new generator template folder (e.g., `templates/github-workflows/`) so the wizard can copy them into `.github/workflows/` when the project qualifies (front-end preset or any project selecting “Cloudflare deploy”).
- Add a prompt/CLI flag (e.g., `--gh-actions`) after the Deployment section that confirms whether to install the GitHub CI/CD pack; also ask for deploy stage name (prod vs feature) and Cloudflare project slug so the YAMLs can be templated. Update the generator logic in `wizard.js` to render the workflows with the chosen repo name, Node version, and optional Docker/db answers already collected earlier.
- Extend docs:
  - `README.md` “Generated Output” list should mention GitHub Actions workflows.
  - `docs/how-wizard-works.md` needs a new subsection describing the CI/CD prompts and what files they create.
  - Add a focused guide (`docs/cloudflare-deploy.md`) or expand `docs/kiss-project-templates.md` to describe how the workflows tie into Cloudflare + GitHub secrets.

**Testing Strategy**
- Dry-run the wizard locally with combinations:
  1. Interactive path selecting CI/CD + Cloudflare deploy.
  2. Non-interactive path using a preset plus new `--gh-actions` flag.
  For each, confirm `.github/workflows/ci.yml`, `common_deploy.yaml`, and `common_deploy_feature.yaml` are emitted with substituted project variables.
- Lint the generated YAML (e.g., `yamllint` or `act -n`) to ensure syntax correctness and that default triggers match expectations.
- Ensure opting out of CI/CD leaves prior behavior untouched (run wizard without the new option and confirm `.github/workflows/` remains absent).
- If possible, run `act` with dummy secrets to smoke-test CI and feature deploy jobs reaching the point where they would call Cloudflare.

**Cloudflare Preparation Guide?**
Yes—create a lightweight action plan so users know what to do before the workflows succeed:
1. Obtain a Cloudflare API token with Pages/Workers deploy scope and the account ID; store both as GitHub secrets (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`).
2. Decide on per-environment project names; document defaults (e.g., repos map to Pages project names automatically) and how to override via workflow inputs.
3. Outline GitHub CLI commands to set secrets plus any optional Render/other targets already mentioned in the KISS guide so the new workflows’ secrets story stays consistent.
This guide can live in `docs/cloudflare-deploy.md` and be linked from both the README and wizard prompt so AI agents/users know the prerequisites before enabling the CI/CD option.
