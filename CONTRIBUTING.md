# Méthode de travail

## Un ticket = une séance

Chaque ticket est prévu pour environ une heure. Il indique l'objectif, ce qu'on apprend,
et les critères de fin. Les tickets du mois en cours sont rattachés à un jalon.

## Branches et pull requests

- `main` est protégée : on n'y pousse jamais directement.
- Une branche par ticket : `<type>/<numéro>-<sujet>`, par exemple `feat/12-dockerfile-api`.
- Chaque PR référence son ticket (`Closes #12`), passe la CI et est relue avant fusion.

## Messages de commit

Format [Conventional Commits](https://www.conventionalcommits.org/fr/) :

```text
feat(ci): ajoute le scan Trivy des images
fix(compose): corrige le healthcheck de PostgreSQL
docs(adr): ADR-0002 choix de k3s pour la prod
```

Types courants : `feat`, `fix`, `docs`, `ci`, `chore`, `refactor`, `test`.

## Décisions d'architecture (ADR)

Toute décision qu'un recruteur ou un collègue pourrait questionner (« pourquoi X plutôt que Y ? »)
est écrite dans `docs/adr/NNNN-titre.md` avec le contexte, les options étudiées, la décision et ses conséquences.

## Secrets

Aucun secret en clair dans Git : ni mot de passe, ni clé d'accès, ni fichier `.env`.
