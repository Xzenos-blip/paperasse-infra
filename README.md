# paperasse-infra

Infrastructure, CI/CD et exploitation de **Paperasse**, un assistant d'échéances pour le foyer
(abonnements, garanties, papiers à renouveler, rappels automatiques).

Ce dépôt est un **projet d'apprentissage DevOps** mené comme en entreprise : tickets, branches,
pull requests relues, décisions documentées (ADR) et runbooks.
Le code de l'application est dans [paperasse-app](https://github.com/Xzenos-blip/paperasse-app).

## Architecture cible

```text
            Internet (HTTPS, nom de domaine via Route 53)
                              │
                ┌─────────────▼─────────────┐
                │  VPS (k3s)  — prod         │   créé par Terraform
                │  ├─ Ingress + TLS          │   configuré par Ansible
                │  ├─ frontend / API         │   déployé par Argo CD (GitOps)
                │  ├─ worker de rappels      │
                │  ├─ PostgreSQL             │
                │  └─ Prometheus/Grafana/Loki│
                └─────────────┬─────────────┘
                              │
                ┌─────────────▼─────────────┐
                │  AWS                       │
                │  S3 (factures, sauvegardes)│
                │  IAM, Route 53, Budgets    │
                │  EKS en ateliers ponctuels │
                └───────────────────────────┘
```

## Feuille de route

| Mois | Thème | Livrable |
|------|-------|----------|
| 1 | Remise à niveau Linux / Git / Docker, première CI | L'application tourne avec `docker compose up`, CI verte sur chaque PR |
| 2 | Kubernetes local, Helm, Terraform, Ansible | Paperasse en ligne en HTTPS sur un VPS |
| 3 | GitOps (Argo CD), observabilité | Déploiement par PR, tableaux de bord et alertes sur téléphone |
| 4 | Sécurité, sauvegardes, SLO, tests de charge, EKS | Restauration testée, images signées, atelier EKS |
| 5–6 | Passerelle Azure, portfolio, certification AWS | Démo vidéo, articles, certification |

Le détail est dans les [jalons et tickets](https://github.com/Xzenos-blip/paperasse-infra/milestones).

## Organisation du dépôt (à venir)

```text
docs/adr/        décisions d'architecture
docs/runbooks/   procédures d'exploitation
terraform/       infrastructure (VPS, AWS)
ansible/         configuration des serveurs
k8s/             charts Helm et manifests
argocd/          applications GitOps
.github/         workflows CI/CD
```

## Méthode de travail

Voir [CONTRIBUTING.md](CONTRIBUTING.md).

## À propos de l'auteur

Issu d'une école d'ingénieur généraliste et suite à une formation DevOps certifiante, je réalise maintenant des projets personnels me permettant d'utiliser toutes les technologies que j'ai pu apprendre sur le DevOps afin de travailler dans un environnement similaire à celui d'une entreprise.
Je souhaite à terme devenir DevSecOps.
