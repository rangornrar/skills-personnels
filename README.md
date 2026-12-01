# Skills personnels pour l’architecture IT et le développement

[![Validation](https://github.com/rangornrar/skills-personnels/actions/workflows/validate.yml/badge.svg)](https://github.com/rangornrar/skills-personnels/actions/workflows/validate.yml)

Treize skills pour cadrer une application, arbitrer des choix techniques, développer et livrer un logiciel, ou examiner sa sécurité. Chaque dossier contient un guide d’utilisation (`README.md`) et les instructions à appliquer (`SKILL.md`).

## Choisir un skill

| Famille | Skills | Usages |
| --- | ---: | --- |
| [Architecture et conception](skills/architecture-et-conception) | 4 | Arbitrages, spécifications, conception UX/UI et audit global de produit. |
| [Développement et livraison](skills/developpement) | 7 | Applications web, Android et Windows, audit technique, livraison Windows et workflows GitHub. |
| [Sécurité applicative](skills/securite) | 2 | Revue des pratiques de sécurité et modélisation des menaces à partir du dépôt. |

Le [catalogue](CATALOGUE.md) détaille les treize skills. Les [exemples](docs/EXEMPLES.md) donnent des demandes prêtes à adapter.

```text
Utilise $specifier-projet pour cadrer cet outil, préciser les exigences non fonctionnelles et consigner les décisions.
Utilise $auditer-application pour examiner ce dépôt et proposer un plan de correction fondé sur les preuves disponibles.
Utilise $security-threat-model pour cartographier les actifs et les frontières de confiance de cette application.
```

## Installer et utiliser

### Codex

Avec le skill `$skill-installer`, demander l’installation depuis `rangornrar/skills-personnels` en indiquant le chemin du dossier, par exemple `skills/architecture-et-conception/specifier-projet`.

Depuis une copie locale du dépôt, utiliser Python 3.10 ou plus récent et lancer ces commandes à la racine.

```sh
python scripts/install_local.py --list
python scripts/install_local.py --skill specifier-projet
python scripts/install_local.py --skill specifier-projet --apply
```

Les deux dernières commandes simulent puis appliquent la copie. La destination par défaut est `~/.agents/skills`. Utiliser `--dest` pour une autre destination, `--genre architecture-et-conception` pour sélectionner une famille ou `--all` pour sélectionner la bibliothèque entière. En cas de collision, l’installateur protège la copie existante.

### Projet ChatGPT sur le web

Télécharger le dossier du skill, puis ajouter son `SKILL.md` et les références utiles aux sources d’un projet ChatGPT. Demander dans les instructions du projet d’appliquer ce workflow. L’installation native via un plugin nécessiterait un package dédié.

Les opérations locales dépendent de l’environnement d’exécution. Les workflows GitHub importés demandent notamment `gh` authentifié. La compilation et les tests Android et Windows dépendent de la chaîne d’outils du projet.

## Maintenir le dépôt

Les dossiers suivent le format `skills/<famille>/<skill>/`. Le [catalogue JSON](catalogue.json) référence les dossiers et [le fichier de verrouillage](sources.lock.json) suit la provenance et les empreintes des reprises et des imports.

```sh
python -m pip install -r requirements-dev.txt
python scripts/validate_library.py
python -m unittest discover -s tests -v
```

Voir le [guide de contribution](CONTRIBUTING.md) et les [scénarios de validation](docs/VALIDATION.md).

## Licences

Les créations et la documentation originale sont sous [licence MIT](LICENSE). Les quatre imports OpenAI conservent leurs licences Apache 2.0 et leurs avis. Voir les [attributions et licences par source](THIRD_PARTY_NOTICES.md).
