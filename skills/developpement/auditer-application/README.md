# Auditer une application existante

Faire l’état des lieux d’une application Windows, Android ou web, l’évaluer sur douze axes issus de projets réels, produire un plan d’action en sprints courts, puis l’appliquer avec vérification si demandé.

## Utilisation

Fournir le dépôt (ou son accès), l’endroit où l’utilisateur travaille, la cible (store, payant, public) et ce qui gêne aujourd’hui.

```text
Utilise $auditer-application pour auditer cette application,
puis propose un plan d’action en sprints.
```

## Sorties attendues

- État des lieux : dépôt et branches, build, tests et CI, exécution réelle avec captures, date des documents, distribution, données de l’utilisateur.
- Rapport : synthèse, tableau constat / preuve / effet / gravité / effort / action / vérification.
- Plan en sprints courts avec « qui fait quoi » ; `docs/projet/sprints.md` créé si absent.
- Sur demande, application du plan avec une définition de « terminé » (code, langues, aide, documentation, tests, captures relues, CI verte).

Un défaut observé, un risque à confirmer et une préférence sont distingués. Aucune mesure ni score n’est inventé.

## Choisir entre les skills d’audit

| Besoin | Skill |
| --- | --- |
| Audit technique et produit d’une application, puis corrections par sprints | `auditer-application` |
| Revue globale avec rapport PDF sourcé, exploitation, visibilité et commercialisation | [auditer-ameliorer-produit](../../architecture-et-conception/auditer-ameliorer-produit/README.md) |
| Audit centré sur l’interface et les parcours | [concevoir-ameliorer-ui-ux](../../architecture-et-conception/concevoir-ameliorer-ui-ux/README.md) |

## Installation

Voir le [guide de la bibliothèque](../../../README.md#installer-les-skills-utiles).

```sh
python scripts/install_local.py --skill auditer-application
python scripts/install_local.py --skill auditer-application --apply
```

La première commande simule la copie ; la seconde l’effectue. Un dossier existant n’est pas écrasé.

## Ressources

| Fichier | Utilité |
| --- | --- |
| [SKILL.md](SKILL.md) | Consignes, grille d’audit et plan d’action. |
| [agents/openai.yaml](agents/openai.yaml) | Métadonnées et invite. |

## Licence

Skill et documentation sous [licence MIT](../../../LICENSE).
