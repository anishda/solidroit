# Solidroit — notes projet

Ce fichier est lu en premier par tout agent (ou humain) qui reprend le travail.
La section **Work** plus bas est gérée par [kechup](https://github.com/erogol/kechup) : ne pas l'éditer à la main.
Le reste est libre.

## Objectif

Site statique collaboratif qui explique quoi faire en cas d'incident avec Ameli, la CPAM, la Cramif ou la CAF :
fiches par situation, sources légales citées, liens officiels, courriers types.
**Information, pas conseil juridique.** La fiabilité prime sur l'exhaustivité.

## Décisions

- Stack : Astro (site statique), schéma de front-matter validé au build (`src/content.config.ts`).
- Hébergement : YunoHost, app My Webapp, déploiement manuel par rsync/SSH (`.github/workflows/deploy.yml`).
- Licences : code AGPL-3.0, contenu CC BY-SA 4.0.
- Relecture en trois étapes : `brouillon` → `verifie_ia` → `valide_humain`. L'IA aide à vérifier, elle ne valide jamais.
- Règles de contenu : voir `CONTRIBUTING.md` (article précis cité, Légifrance, liens officiels uniquement, aucune donnée personnelle).
- Suivi des tâches : kechup (ce fichier + `.kechup/` + `tasks/`).

## Questions ouvertes

- Nom de domaine définitif et `SITE_URL`.
- L'accès SFTP/rsync de My Webapp fonctionne-t-il comme prévu ?
- Publier les fiches encore en `brouillon`, ou attendre la validation humaine ?

## Work (kechup — do not edit)

Doing:
- T7: Mettre le site en prod sur le VPS avec pi-deploy, accès par Tailscale [claude]

Blocked:
- T5: Configurer les secrets de déploiement et vérifier l'accès SFTP de My Webapp (waits for T4)
- T6: Premier déploiement public du site (waits for T1; waits for T2; waits for T3; waits for T5; waits for T7)

Todo:
- T1: Relire humainement la fiche Indu CAF et le courrier de contestation
- T2: Relire humainement la fiche Versement CPAM manquant
- T3: Relire humainement la fiche Arrêt de travail refusé et le courrier IJ
- T4: Choisir le nom de domaine et fixer SITE_URL

Done (last 5):
- (none)

<!-- kechup:end -->
