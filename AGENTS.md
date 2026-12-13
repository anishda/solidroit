# Consignes pour les agents

Lire d'abord `keche.md` (objectif, décisions, questions ouvertes, tâches en cours), puis `CONTRIBUTING.md` pour les règles de contenu.

## Tâches

Ce projet utilise [kechup](https://github.com/erogol/kechup) pour les tâches (`pip install kechup`, Python 3.12+). Lancer `kechup help` une fois avant de commencer.
Passer `--by <identifiant d'agent>` à chaque commande d'écriture kechup, avec le même identifiant pendant toute la session.
Trouver du travail avec `kechup next --claim`. Écrire le résultat dans le `REPORT.md` du dossier de la tâche.
Committer avec `kechup commit`, pas avec un `git commit` classique.
Fermer la tâche avec `kechup done` une fois les tests (`npm run build`) et la relecture passés.

Sur un nouveau clone, lancer `kechup repair --by <id>` une fois pour installer le hook git de kechup.

## Garde-fous propres à Solidroit

- Un agent ne passe jamais une fiche en `valide_humain` : c'est réservé à une relecture humaine identifiée.
- Pour les tâches « Relire humainement… », l'agent peut préparer la vérification (articles, liens Légifrance) dans le `REPORT.md`, mais la tâche n'est close qu'après la relecture humaine.
