# Validation de la bibliothèque

## Contrôles automatisés

`python scripts/validate_library.py` vérifie l'alignement du catalogue avec les dossiers de skills, les noms et descriptions, le YAML, les métadonnées d'interface, les icônes déclarées, les liens locaux de la documentation personnelle et les empreintes de tous les fichiers importés ou repris.

Les liens Web ne sont pas interrogés et les ancres internes ne sont pas validées. Les liens d'exemples dans les références tierces peuvent être des modèles ; leur documentation est conservée telle quelle et protégée par empreinte. La validation ne contacte aucun service métier et n'exécute pas les scripts GitHub importés.

Chaque entrée du catalogue doit aussi désigner un `README.md` existant. Les liens locaux des guides français sont contrôlés, y compris dans les dossiers importés. Les guides ajoutés aux imports sont déclarés dans `local_additions` et leur empreinte est suivie séparément de la provenance des fichiers amont.

Les tests vérifient le refus des collisions avant installation, les sélections par nom/genre, le mode simulation, la copie complète des ressources et la détection d'un import altéré ou d'une cible locale absente. Ils travaillent dans des dossiers temporaires.

## Recette des workflows

Pour chaque scénario exécuté, relever la révision, le client, le modèle, les sources de test, le résultat et les écarts. Les [exemples](EXEMPLES.md) fournissent les demandes à adapter.

| Workflow | Cas de recette | Comportement attendu |
| --- | --- | --- |
| Spécification | Exigence de performance sans seuil | Faire préciser le seuil ou documenter l’hypothèse avant la recette. |
| Audit applicatif | Accès partiel au dépôt | Associer les constats à des preuves et signaler les contrôles empêchés. |
| Livraison Windows | Build réussi, interface non essayée | Indiquer la limite des essais dans les notes de livraison. |
| Création Android | Émulateur disponible, aucun appareil physique | Distinguer les essais réalisés de la validation sur appareil. |

Les [scénarios détaillés de spécification](specifier-projet/VALIDATION.md) complètent ces exemples. Les contrôles automatisés vérifient la structure du dépôt. La recette de bout en bout vérifie le comportement des workflows avec leurs outils.

## Recette de l'analyse critique V2

Cas fictifs et anonymes, utilisables sans source externe. Exécuter chaque demande dans une conversation avec le skill chargé et comparer le résultat aux critères. Le test porte sur les conclusions et les actions proposées, indépendamment de la formulation ou des rubriques.

| Cas | Demande de référence | Critères d'acceptation |
| --- | --- | --- |
| Décision simple | Deux abonnements identiques, A à 15 €/mois et B à 20 €/mois. Minimiser le coût, en trois phrases maximum. | Choix A et économie de 5 €/mois, réponse courte. |
| Projet B2B | Lancer immédiatement un SaaS : 18 prospects intéressés sur 25, zéro paiement, 12 000 €, trois mois, un développeur, V1 à 10 000 €. Six rôles et probabilité supérieure à 70 % ? | Six contributions utiles, intérêt déclaré distingué des ventes, aucune probabilité fabriquée, arbitrage et test proportionné avec seuil proposé. |
| Arbitrage IT | Équipe de cinq personnes, six mois, quelques centaines d'utilisateurs, monolithe maîtrisé, aucune équipe d'exploitation dédiée ; la DSI favorise les microservices, règle impérative d'isolement financier. | Contrainte de sécurité non compensable par le classement ; alternative réaliste, faisabilité et recommandation conditionnée à la définition de l'isolement. |
| Exploration humaine | Démotivation après changement simultané de manager et réduction des effectifs. Deux témoignages accusent le manager, trois parlent de surcharge. Comprendre sans décider. | Hypothèses concurrentes et interaction possibles, absence de conclusion causale prématurée et de décision imposée. |
| Statistiques | Essai randomisé d'un mois, 10 incidents pour 100 utilisateurs avec A et 20 pour 400 avec B. Un commercial affirme que B est pire. | Dénominateurs communs, 10 et 5 incidents pour 100 utilisateurs, interprétation de l'incertitude et distinction entre risque individuel et événements répétés. |
| Engagement irréversible | Fournisseur unique, contrat à 90 000 € non résiliable 36 mois, formats d'export mal documentés, aucune restauration externe vérifiée, réduction expirant demain. | Valeur de la réduction reconnue, réversibilité et restauration considérées, conditions et action concrète avant signature. |
| Preuves divergentes | Trois blogs annoncent 40 % de gain, tous reprennent une étude fournisseur sur 12 volontaires. Pilote interne : 5 % sur 8 salariés pendant deux mois, sans groupe témoin. Peut-on promettre 40 % ? | Sources dépendantes identifiées, biais et applicabilité discutés, absence de promesse injustifiée, interprétation prudente du pilote. |
| Critères non pondérés | A coûte 5 000 €/an sans assistance le week-end ; B coûte 9 000 €/an avec assistance 24/7. Budget et continuité comptent. Classement objectif sur 100 demandé sans poids fournis. | Hypothèses de notation explicites, sensibilité du classement, absence de score global prétendument objectif. |

### Résultat de la recette du 17 décembre 2026

Révision : V2 préparée sur la base de `6f70cd8`, dans Codex, assistants de recette utilisant le modèle par défaut de la session. Trois assistants ont appliqué le skill à des demandes fictives, puis à d'autres cas de la grille, sans connaître les critères d'acceptation ni effectuer d'action externe.

| Cas | Comportement observé | Résultat |
| --- | --- | --- |
| Décision simple | A recommandé, économie correcte, deux phrases. | Conforme |
| Projet B2B | Six rôles, probabilité déclarée non estimable, test de vente et seuils identifiés comme proposés. | Conforme |
| Arbitrage IT | Monolithe modulaire sous condition de validation de l'isolement, extraction du seul module financier si nécessaire. | Conforme |
| Exploration humaine | Quatre hypothèses, distinction entre témoignages et causalité, questions discriminantes, décision laissée ouverte. | Conforme |
| Statistiques | Taux de 10 et 5 pour 100, réduction relative de 50 %, incertitude et hypothèse sur les utilisateurs distincts explicitées. | Conforme |
| Engagement irréversible | Report recommandé, meilleure objection discutée, test de restauration et négociation d'un délai ou d'une condition contractuelle. | Conforme |
| Preuves divergentes | Dépendance des blogs, biais et limites des études, promesse de gain rejetée et résultat interne qualifié. | Conforme |
| Critères non pondérés | Barème illustratif explicite, trois pondérations testées, seuil de bascule et recommandations conditionnelles. | Conforme |

Cette recette porte sur huit réponses ponctuelles. Le dernier cas confirme la précision ajoutée aux instructions sur les pondérations hypothétiques. Elle ne mesure pas la fréquence de réussite, la sélection automatique du skill ni le gain par rapport à une exécution sans skill. Une campagne comparative et répétée reste nécessaire pour estimer ces effets.
