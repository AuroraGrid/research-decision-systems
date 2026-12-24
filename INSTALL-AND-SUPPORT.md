# Historical reference — reproducibility and support

This archived predecessor in product positioning is not the current offer, pricing, portfolio or contact surface. The canonical product is KAHRELUM. Work only in an authorized disposable local checkout; do not publish or reactivate retired routes.

The root package uses Node.js >=20 and no declared dependencies; CI specifies Node 22. No root package lockfile was present. Use Node 22 for equivalence with the existing quality workflow, and record the exact runtime version. The local validator is dependency-free:

```sh
npm test
# equivalent existing script:
node scripts/validate-site.mjs
```

The workflow also parses `vercel.json` as JSON. These checks are local static validation, not a reason to run the publishing scripts or production smoke workflow. Earlier baseline validation found four missing security headers; a one-file header-only candidate passed the existing site validator, config parser, and redirect/header preservation checks. This guide accompanies that exact correction for source-only verification. An authorized source-only merge after passing hosted quality checks would establish repository-source validation only, not a deployment: the current live legacy redirect remains unchanged, and live security-header remediation remains unresolved until separately authorized and verified. Do not test retired public routes against historical page content.

Report sanitized failures privately through the current contact in README. Preserve commit, tool version, exact command, exit status and evidence. No release or production mutation is authorized; the existing Vercel Git integration and retirement redirect must remain unchanged unless separately approved.
