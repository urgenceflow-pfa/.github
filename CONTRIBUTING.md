# Contribuer à UrgenceFlow

## Branches
- Une branche par ticket Jira.
- Nouvelle fonctionnalité : `feature/UF-xx-description` (ex. `feature/UF-32-docker-infra`)
- Correction : `fix/UF-xx-description`
- Jamais de travail directement sur `main`.

## Messages de commit
- `feat(UF-xx): ajoute la connexion JWT`
- `fix(UF-xx): corrige l'envoi de notification`
- `docs(UF-xx): met à jour le README`

## Relecture
- Tout passe par une Pull Request.
- Il faut 1 approbation d'un collègue avant de fusionner.
- Un nouveau commit annule l'approbation : il faut relire à nouveau.

## Secrets
- Les dépôts sont publics.
- Aucun mot de passe, token ni fichier `.env` dans le code.
- Seulement des `.env.example` avec des valeurs fictives.
