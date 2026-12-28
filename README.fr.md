[English](https://github.com/Damien-Petit-Thomas/Damien-Petit-Thomas/blob/main/README.md) | **Français**

# Damien Petit-Thomas

Ingénieur DevOps dans une entreprise healthtech de région parisienne. Je gère des infrastructures soumises aux exigences HDS (hébergement de données de santé) et ISO 27001.

Je suis venu à l'infrastructure par le développement web, après une première carrière dans le commerce.

## Technologies que je pratique

- **Plateforme :** Linux, Docker, Kubernetes (GKE, k3s), Helm, Argo CD
- **Infrastructure as code :** Terraform, Ansible
- **Cloud et virtualisation :** Google Cloud, Outscale, Proxmox
- **Réseau :** Traefik, Cilium, cert-manager, external-dns
- **Données :** PostgreSQL (CloudNativePG), OpenSearch
- **Secrets :** Vault, External Secrets
- **CI et supply chain :** GitHub Actions, GitLab CI, Harbor, Dependency-Track, cosign, OPA, zizmor

## Mon homelab, en public

Un cluster k3s sur Proxmox, géré en GitOps. Le code est public, l'inventaire réel ne l'est pas.

| Dépôt | Rôle |
|---|---|
| [homelab-charts](https://github.com/Damien-Petit-Thomas/homelab-charts) | Charts Helm sécurisés par défaut, publiés en artefacts OCI, signés avec cosign et accompagnés d'une attestation de provenance. Leurs tests unitaires sont eux-mêmes vérifiés par [mutation testing](https://github.com/Damien-Petit-Thomas/homelab-charts/blob/main/docs/adr/0005-mutation-testing.md). |
| [homelab-argocd](https://github.com/Damien-Petit-Thomas/homelab-argocd) | Chart app-of-apps générique pour Argo CD : un `app.yaml` par application, des projets aux droits restreints, aucun secret dans Git. |
| [homelab-ci-templates](https://github.com/Damien-Petit-Thomas/homelab-ci-templates) | Workflows GitHub Actions réutilisables et policies OPA pour valider les charts, jusqu'au dry-run côté serveur sur un cluster k3d. |
| [homelab-iac](https://github.com/Damien-Petit-Thomas/homelab-iac) | Terraform pour reprendre des machines Proxmox existantes sans les recréer. Projet à ses débuts : d'abord les fondations et les choix de conception. |

Chaque dépôt consigne ses choix non évidents sous forme d'ADR (architecture decision records) dans `docs/adr`.

## Et aussi

[carnet](https://github.com/Damien-Petit-Thomas/carnet) : prise de notes Markdown en ligne de commande, en Bash, avec fzf et vim.

## Contact

[LinkedIn](https://www.linkedin.com/in/damien-petit-thomas)
