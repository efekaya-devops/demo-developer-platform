# demo-developer-platform

The code behind the [demo.efekaya.io](https://demo.efekaya.io) walkthrough — a full
Internal Developer Platform, split across five repos and combined here (with
their original commit history intact) so it's browsable in one place.

- **[backstage-idp](backstage-idp/)** — the portal side of the platform. Two golden
  paths create running apps — a backend service and a React frontend — and the
  rest request infrastructure: Crossplane claims on the Azure side, Terraform
  module calls for AWS and GCP.
- **[idp-gitops](idp-gitops/)** — the runtime side: a local kind cluster, ArgoCD,
  monitoring, Crossplane, and the discovery rules that deploy new services
  without anyone editing this repo by hand.
- **[crossplane-modules](crossplane-modules/)** — Azure blueprints for Crossplane:
  XRDs + Compositions, no platform wiring around them. Meant to be read, not
  necessarily run — each module shows a different pattern you run into once
  you go past the trivial stuff.
- **[terraform-modules](terraform-modules/)** — infra modules for the demo. Local
  (free) and cloud versions of the same thing, so swapping `source =` is
  basically the whole migration.
- **[team-alpha](team-alpha/)** — a product team's own infrastructure repo, kept
  separate from idp-gitops on purpose: the platform team owns the cluster,
  ArgoCD, monitoring and the blueprints; a product team owns what it
  requested, and can review/merge its own infra without commit access to the
  platform.

Each folder keeps its own README and its own git history (merged in via
`git subtree`, not squashed) — start there for the details on running any one
piece standalone.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

More platform engineering tools: [platform-engineering-toolkit](https://github.com/efekaya-devops/platform-engineering-toolkit). Help: [efekaya.io](https://efekaya.io).
