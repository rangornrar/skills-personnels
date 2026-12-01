# Android App Factory

Piloter une application Android de l’idée à Google Play, en neuf phases avec une validation à chaque porte : cadrage, spécifications, design Material 3, architecture Kotlin/Compose, développement, tests, préparation de la release, publication et suivi.

## Utilisation

Fournir l’idée ou le projet existant, le public visé, le modèle économique (rappel : une app publiée gratuite ne peut plus devenir payante) et le type de compte Play Console.

```text
Utilise $android-app-factory pour créer cette application Android
et la publier sur Google Play.
```

## Sorties attendues

- Note de cadrage avec prix indicatif, spécifications numérotées avec statut, maquettes des états difficiles.
- Projet Gradle compilable, tests unitaires et tests de captures en CI dans chaque langue.
- AAB signé conforme au targetSdk exigé, dossier `store/` (fiches vérifiées, captures, icône, formulaires Data Safety et IARC).
- Documentation datée (spécifications, architecture, validation, sprints).

Le compte Play Console, le test fermé avec testeurs réels, la soumission et les paiements restent des actions de l’utilisateur.

## Installation

Voir le [guide de la bibliothèque](../../../README.md#installer-les-skills-utiles).

```sh
python scripts/install_local.py --skill android-app-factory
python scripts/install_local.py --skill android-app-factory --apply
```

La première commande simule la copie ; la seconde l’effectue. Un dossier existant n’est pas écrasé.

## Ressources

| Fichier | Utilité |
| --- | --- |
| [SKILL.md](SKILL.md) | Consignes, phases, portes et checklist express. |
| [agents/openai.yaml](agents/openai.yaml) | Métadonnées et invite. |

Skills liés : [auditer-application](../auditer-application/README.md), [concevoir-ameliorer-ui-ux](../../architecture-et-conception/concevoir-ameliorer-ui-ux/README.md).

## Licence

Skill et documentation sous [licence MIT](../../../LICENSE).
