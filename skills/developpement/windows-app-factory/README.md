# Windows App Factory

Piloter une application Windows de l’idée au Microsoft Store, en neuf phases avec une validation à chaque porte : cadrage, spécifications, design Fluent, architecture .NET, développement, tests, préparation de la release, publication et suivi.

## Utilisation

Fournir l’idée ou le dépôt existant, le public visé (y compris débutants ou seniors), le modèle économique envisagé et le canal de distribution (Store, winget, site). Le workflow reprend à la phase correspondant à l’état du projet.

```text
Utilise $windows-app-factory pour créer cette application Windows.
Je vise le Microsoft Store, en payant avec essai gratuit.
```

## Sorties attendues

- Note de cadrage avec prix indicatif, spécifications numérotées avec statut, maquettes des états difficiles (premier lancement, attente, fin d’essai, petite largeur).
- Solution .NET compilable, règles testées dans un projet `Core`, intégration continue Windows avec scénarios d’interface et captures relues.
- Paquet MSIX installé, lancé et désinstallé en CI, passé au Windows App Certification Kit ; script d’installation locale.
- Dossier `store/` : guide Partner Center, fiches par langue vérifiées, captures par langue, logos, confidentialité, notes de certification.
- Documentation datée (spécifications, architecture, validation, sprints, état de reprise).

Le compte Partner Center, la fiscalité, la soumission et l’achat réel restent des actions de l’utilisateur ; ils ne sont jamais annoncés comme faits.

## Installation

Voir le [guide de la bibliothèque](../../../README.md#installer-les-skills-utiles).

```sh
python scripts/install_local.py --skill windows-app-factory
python scripts/install_local.py --skill windows-app-factory --apply
```

La première commande simule la copie ; la seconde l’effectue. Un dossier existant n’est pas écrasé.

## Ressources

| Fichier | Utilité |
| --- | --- |
| [SKILL.md](SKILL.md) | Consignes, phases, portes et checklist express. |
| [agents/openai.yaml](agents/openai.yaml) | Métadonnées et invite. |

Skills liés : [auditer-application](../auditer-application/README.md) pour une application existante, [concevoir-ameliorer-ui-ux](../../architecture-et-conception/concevoir-ameliorer-ui-ux/README.md) pour la profondeur UX, [livrer-application-windows](../livrer-application-windows/README.md) pour une livraison depuis un dépôt.

## Licence

Skill et documentation sous [licence MIT](../../../LICENSE).
