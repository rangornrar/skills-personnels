# Exemples d’utilisation

Adapter les demandes aux fichiers, contraintes et outils disponibles.

## Livrer une application Windows

```text
Utilise $livrer-application-windows. Prépare le paquet de livraison de cette application et ses notes ; indique les essais réellement effectués.
```

À vérifier : Le commit, la version et le paquet concordent ; les contrôles non réalisés sont nommés.

## Créer une application Windows pour le Store

```text
Utilise $windows-app-factory. Crée cette application Windows pour le Microsoft Store, payante avec essai gratuit, en commençant par le cadrage.
```

À vérifier : Chaque porte est validée ; le paquet passe le kit de certification en CI ; compte, soumission et achat réel restent identifiés comme à faire par l'utilisateur.

## Créer une application Android

```text
Utilise $android-app-factory. Crée cette application Android et prépare sa publication sur Google Play.
```

À vérifier : Les essais sur émulateur et sur appareil sont distingués ; le modèle gratuit ou payant est décidé avant la publication.

## Auditer une application existante

```text
Utilise $auditer-application. Audite cette application, puis propose un plan d'action en sprints.
```

À vérifier : Chaque constat a une preuve et une action ; les éléments non exécutés ou non testés sont nommés.

## Skills existants et imports

```text
Utilise $specifier-projet pour cadrer cet outil et conserver les décisions.
Utilise $analyse-critique-decision pour comparer les deux options documentées.
Utilise $concevoir-ameliorer-ui-ux pour auditer le parcours de cette application.
Utilise $gh-fix-ci pour examiner les contrôles en échec de cette pull request.
Utilise $gh-address-comments pour examiner les commentaires de revue de cette PR.
Utilise $security-best-practices pour examiner la sécurité de cette application Python.
Utilise $security-threat-model pour analyser les menaces de ce dépôt et son déploiement.
```

## Analyse critique et aide à la décision V2

```text
Utilise $analyse-critique-decision pour comprendre cette situation et ses causes possibles, sans prendre de décision pour l'instant.
Utilise $analyse-critique-decision pour mettre à l'épreuve ce plan, tester ses hypothèses et défendre la meilleure alternative.
Utilise $analyse-critique-decision pour recommander un choix, préciser ses prérequis, ses risques et ce qui justifierait de le revoir.
```

À vérifier que le mode respecte la demande, que les preuves et les hypothèses restent distinguées et que les objections utiles influencent le résultat.

## Concevoir et livrer une application multiplateforme

```text
Utilise $creer-deployer-applications pour cadrer ce service web et son compagnon mobile, puis proposer un plan de réalisation et de déploiement.
```

À vérifier que les plateformes, les critères de recette et les étapes de livraison sont explicites.

## Auditer un produit dans son ensemble

```text
Utilise $auditer-ameliorer-produit pour examiner cette application, sa documentation, son exploitation et sa préparation au lancement.
```

À vérifier que le rapport relie les constats à des preuves, à des actions et aux limites des contrôles réalisés.
