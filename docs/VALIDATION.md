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
