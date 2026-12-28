**English** | [Français](https://github.com/Damien-Petit-Thomas/Damien-Petit-Thomas/blob/main/README.fr.md)

# Damien Petit-Thomas

DevOps engineer at a Paris-area healthtech company. I run infrastructure under HDS (French health data hosting certification) and ISO 27001 constraints.

I came to infrastructure through web development, after a first career in retail.

## Technologies I work with

- **Platform:** Linux, Docker, Kubernetes (GKE, k3s), Helm, Argo CD
- **Infrastructure as code:** Terraform, Ansible
- **Cloud and virtualization:** Google Cloud, Outscale, Proxmox
- **Networking:** Traefik, Cilium, cert-manager, external-dns
- **Data:** PostgreSQL (CloudNativePG), OpenSearch
- **Secrets:** Vault, External Secrets
- **CI and supply chain:** GitHub Actions, GitLab CI, Harbor, Dependency-Track, cosign, OPA, zizmor

## Homelab, in the open

A k3s cluster on Proxmox, run through GitOps. The code is public; the real inventory is not.

| Repository | What it does |
|---|---|
| [homelab-charts](https://github.com/Damien-Petit-Thomas/homelab-charts) | Helm charts with secure defaults, published as OCI artifacts, signed with cosign and shipped with build provenance. Their unit tests are themselves [mutation-tested](https://github.com/Damien-Petit-Thomas/homelab-charts/blob/main/docs/adr/0005-mutation-testing.md). |
| [homelab-argocd](https://github.com/Damien-Petit-Thomas/homelab-argocd) | A generic app-of-apps chart for Argo CD: one `app.yaml` per application, restricted projects, no secrets in Git. |
| [homelab-ci-templates](https://github.com/Damien-Petit-Thomas/homelab-ci-templates) | Reusable GitHub Actions workflows and OPA policies that validate charts, up to a server-side dry run on a k3d cluster. |
| [homelab-iac](https://github.com/Damien-Petit-Thomas/homelab-iac) | Terraform to take over existing Proxmox guests without recreating them. Early stage: foundations and design decisions first. |

Each repository records its non-obvious choices as architecture decision records in `docs/adr`.

## Also

[carnet](https://github.com/Damien-Petit-Thomas/carnet): Markdown notes from the command line, in Bash, with fzf and vim (docs in French).

## Contact

[LinkedIn](https://www.linkedin.com/in/damien-petit-thomas)
