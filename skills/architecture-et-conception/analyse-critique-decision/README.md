# Analyse critique et aide à la décision — V2

Skill en français pour comprendre une situation, tester une hypothèse, comparer des solutions et rendre une décision argumentée. La profondeur de l'analyse s'adapte aux enjeux.

## Sommaire

- [Utiliser le skill](#utiliser-le-skill)
- [Quatre modes d'analyse](#quatre-modes-danalyse)
- [Les six rôles complémentaires](#les-six-rôles-complémentaires)
- [Installation](#installation)
- [Guide d'approfondissement](#guide-dapprofondissement)
- [Vérification et limites](#vérification-et-limites)
- [Contenu du dossier](#contenu-du-dossier)

## Utiliser le skill

Dans Codex, sélectionner `$analyse-critique-decision` ou choisir le skill dans le sélecteur. Dans ChatGPT, utiliser le sélecteur de skills si disponible.

Pour obtenir une analyse utile, donner le contexte, l'objectif, les contraintes impératives, l'horizon, les options envisagées et les documents disponibles. Préciser les priorités personnelles lorsqu'elles peuvent modifier le choix.

> Utilise $analyse-critique-decision pour comparer mes deux options. Mes priorités sont le délai, le coût total sur trois ans et la réversibilité. Signale les inconnues qui pourraient changer le résultat.

Une réponse simple comprend une recommandation motivée et une prochaine action. Pour un choix engageant, la réponse peut inclure les preuves décisives, les objections, les coûts, les risques et les conditions de réévaluation. Les tableaux et calculs sont facultatifs selon leur utilité.

## Quatre modes d'analyse

| Mode | Résultat |
| --- | --- |
| Exploratoire | Enjeux, hypothèses plausibles et questions ouvertes. |
| Critique | Solidité d'une idée ou d'un plan, objection principale et améliorations. |
| Comparatif | Options viables, critères communs et compromis. |
| Décisionnel | Choix étayé ou conditionnel, blocage éventuel et action suivante. |

Les modes sont sélectionnés selon la demande et peuvent être combinés.

### Exemples

**Exploratoire**

> Utilise $analyse-critique-decision pour comprendre pourquoi mon équipe se démotive depuis quelques mois. Examine les causes possibles et les éléments qui permettraient de les départager, sans prendre de décision pour l'instant.

**Critique**

> Utilise $analyse-critique-decision pour mettre à l'épreuve mon plan de lancement. Cherche les prémisses fragiles, la meilleure objection et un test ciblé avant engagement.

**Comparatif**

> Compare un monolithe modulaire et des microservices. Nous sommes cinq développeurs, avec peu de capacité d'exploitation et une livraison attendue dans six mois. Examine ce qui justifierait de revoir le choix.

**Décisionnel**

> Aide-moi à choisir entre ces trois propositions. Précise le principal compromis, les conditions de réussite et un signal qui justifierait de réévaluer la décision.

## Les six rôles complémentaires

| Rôle | Contribution |
| --- | --- |
| Optimiste | Opportunités, bénéfices plausibles et conditions de réussite. |
| Analyste factuel | Faits, sources, solidité des preuves et inconnues pertinentes. |
| Stratège | Objectif, priorités, horizon, coûts d'opportunité et conséquences indirectes. |
| Contradicteur | Cadrage initial, meilleure objection, modes d'échec et alternative sérieuse. |
| Statisticien | Taux de base, qualité des données, risques, variabilité et incertitude. |
| Arbitre | Synthèse, faisabilité, compromis et conditions de révision. |

Les rôles sont des grilles d'examen et partagent le même socle d'informations. L'arbitre pondère les arguments par les preuves et les priorités. Plusieurs contributions d'un même modèle peuvent partager les mêmes erreurs.

Pour voir les six contributions explicitement, demander par exemple

> Présente les apports des six rôles pour ce projet, puis l'arbitrage. Évalue les chances de réussite uniquement si les données permettent une estimation fiable.

## Installation

### Codex local

Le skill est maintenu dans [skills-personnels](https://github.com/rangornrar/skills-personnels), sous `skills/architecture-et-conception/analyse-critique-decision`.

Avec `$skill-installer`, demander son installation depuis ce dépôt et ce chemin. Depuis une copie locale du dépôt, utiliser le script d'installation à la racine (Python 3.10+).

```sh
python scripts/install_local.py --skill analyse-critique-decision
python scripts/install_local.py --skill analyse-critique-decision --apply
```

La première commande simule la copie. La destination par défaut est `~/.agents/skills`. En présence d'une copie existante, examiner les différences puis procéder à sa mise à jour. L'installateur protège les fichiers existants. Voir le [guide du dépôt](https://github.com/rangornrar/skills-personnels/blob/main/README.md).

### ChatGPT

La disponibilité du sélecteur et de l'importation des skills dépend du compte et de l'interface. Joindre [SKILL.md](SKILL.md) et, pour les analyses avancées, [le guide d'approfondissement](references/analyse-approfondie.md) dans une conversation ou dans les sources d'un projet ChatGPT, puis demander l'application de la méthode. Le fichier principal reste utilisable seul. Une installation persistante requiert une fonctionnalité d'installation compatible.

## Guide d'approfondissement

Le [guide](references/analyse-approfondie.md) couvre le cadrage initial, la qualité des preuves, les calculs, la confrontation des objections, les scénarios d'échec, les seuils de bascule et la valeur d'une vérification supplémentaire.

Pour un choix engageant, demander si nécessaire les prérequis, un indicateur de réussite, un signal précoce d'échec, un critère d'arrêt ou de réévaluation et les conditions de retour en arrière. Ces éléments sont adaptés au contexte.

## Vérification et limites

- La validation structurelle de la bibliothèque contrôle le manifeste, les ressources et les empreintes des fichiers. Les [scénarios de recette](https://github.com/rangornrar/skills-personnels/blob/main/docs/VALIDATION.md#recette-de-lanalyse-critique-v2) évaluent le comportement sur des situations fictives.
- La qualité dépend du modèle, des données et des outils auxquels il a accès. Une vérification impossible doit être signalée.
- Sans données adéquates, une probabilité de réussite n'est pas estimable de façon fiable. Les scénarios conditionnels restent possibles.
- Une recommandation est une aide à la décision. Les actions externes requièrent le périmètre d'autorisation correspondant.

## Contenu du dossier

| Fichier | Rôle |
| --- | --- |
| [SKILL.md](SKILL.md) | Instructions et critères de déclenchement |
| [references/analyse-approfondie.md](references/analyse-approfondie.md) | Méthodes approfondies |
| [agents/openai.yaml](agents/openai.yaml) | Métadonnées d'interface |
| [assets/icon.svg](assets/icon.svg) | Icône |
| [LICENSE](LICENSE) | Licence MIT |

Contribuer à l'aide d'un cas fictif ou anonymisé, du comportement observé et du résultat souhaité. Les améliorations doivent renforcer la qualité de l'analyse et de l'arbitrage.

Projet indépendant, distribué sous [licence MIT](LICENSE).
