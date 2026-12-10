# KhulnaSoft Community Health Files

Default Community Health Files for the KhulnaSoft organization on GitHub.

Community Health Files are standard documents (such as CONTRIBUTING.md, CODE_OF_CONDUCT.md, and issue templates) that help guide contributors and maintainers by outlining contribution guidelines, codes of conduct, and other important project policies.

## Repository layout

| Path | Purpose |
|------|---------|
| `CODE_OF_CONDUCT.md` | Community-wide code of conduct |
| `SECURITY.md` | Vulnerability reporting and response policy |
| `LICENSE` | MIT license applied to organization repositories |
| `CLA/khulnasoft.yml` | Contributor License Agreement in YAML form for the CLA-checking bot |
| `CLA/approvedBots.csv` | Bot accounts exempt from CLA signing requirements |
| `profile/README.md` | Organization profile page (`github.com/khulnasoft`) |
| `gitops/policies/` | GitOps repository policy definitions (see note below) |
| `renovate-config.json` | Organization-level Renovate preset (`config:base`) |
| `.github/workflows/` | Organization-level workflows: `stale` (stale issue/PR cleanup) and `triage` (issue/PR → project board) |

## Contributor License Agreement

The organization-level Contributor License Agreement lives in [`CLA/khulnasoft.yml`](./CLA/khulnasoft.yml), consumed by the CLA-checking bot configured in [`gitops/policies/cla.yml`](./gitops/policies/cla.yml). Bots listed in [`CLA/approvedBots.csv`](./CLA/approvedBots.csv) (Dependabot, GitHub Actions, Renovate) are exempt from signing requirements.

## GitOps policies

`gitops/policies/` contains machine-readable repository policy definitions consumed by the KhulnaSoft GitOps platform (branch protection, repo visibility, license enforcement, archive-inactive-repos, GHAS settings, PR quantifier, platform context, CLA). The `policies/` symlink at the repository root points here for backward compatibility.
