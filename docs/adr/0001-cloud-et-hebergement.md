# ADR-0001 : AWS comme cloud principal, production sur un VPS k3s

- Statut : acceptée
- Date : 2026-12-21

## Contexte

Le projet doit rester sous environ 10 €/mois, tout en donnant une expérience réaliste d'un cloud majeur
et de Kubernetes. Il sert aussi de vitrine pour une recherche d'emploi DevOps.

## Options étudiées

1. **Tout sur AWS avec EKS** : le plus proche d'une grande entreprise, mais le plan de contrôle EKS
   coûte à lui seul plus de 70 $/mois.
2. **Tout sur Azure avec AKS** : plan de contrôle gratuit, mais AWS est présent dans davantage d'offres d'emploi.
3. **Production sur un VPS avec k3s, services managés AWS, EKS en ateliers ponctuels.**

## Décision

Option 3. La production tourne sur un VPS avec k3s, créé par Terraform et configuré par Ansible.
AWS fournit les services peu coûteux : S3, IAM, Route 53 et Budgets. EKS est utilisé lors d'ateliers courts,
détruits juste après (`terraform destroy`).

## Conséquences

- Coût maîtrisé : VPS d'environ 5 à 10 €/mois et quelques centimes de services AWS.
- Kubernetes réel en continu, avec des pratiques transposables à EKS ou AKS.
- Il faut gérer soi-même la base de données et les sauvegardes, ce qui fait partie de l'apprentissage.
- Des alertes AWS Budgets sont obligatoires dès la création du compte.
