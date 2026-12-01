---
name: auditer-application
description: "Auditer une application existante (Windows, Android, web) : état des lieux, grille d'audit, plan d'action en sprints, puis application du plan avec vérification. À utiliser pour « audit », « revue », « reprise » d'une app."
---

# Auditer une application existante

Répondre en français sauf demande contraire. Un audit sert à décider : chaque constat s'appuie sur une preuve, dit ce qu'il change pour l'utilisateur ou le projet, et débouche sur une action datable. L'audit se termine par un plan d'action en sprints ; si l'utilisateur demande de l'appliquer, enchaîner sur la partie « Appliquer le plan ».

Skills complémentaires : `windows-app-factory` / `android-app-factory` pour les phases de développement et de publication, `concevoir-ameliorer-ui-ux` pour un audit ergonomique approfondi, `auditer-ameliorer-produit` quand un rapport PDF sourcé et un plan de commercialisation sont attendus.

## 1. État des lieux (avant tout avis)

1. **Dépôt** : branches et leur écart avec la branche principale, dernier commit, modifications locales non validées chez l'utilisateur (et dans quel dossier il travaille), taille et structure, fichiers sensibles versionnés (clés, `.pfx`, `.jks`, secrets).
2. **Construction** : la solution compile-t-elle sans avertissement ? Versions du SDK et des dépendances, version du produit définie à un seul endroit.
3. **Tests et CI** : nombre de tests et ce qu'ils couvrent réellement ; CI existante, verte ou non ; scénarios d'interface automatisés ; captures.
4. **Exécution réelle** : lancer l'application (poste de l'utilisateur, émulateur, ou CI `windows-latest` / émulateur Android si aucun appareil) et capturer les écrans du parcours principal. Sans exécution possible, le dire et limiter les conclusions au code.
5. **Documentation** : spécifications, architecture, guide d'utilisation, validation, suivi de projet (sprints, journal). Noter leur **date** et vérifier qu'elles décrivent le code actuel.
6. **Distribution** : comment l'utilisateur obtient l'app (portable, installeur, store) ; où est la dernière version construite ; ce qui manque pour le store visé.
7. **Données de l'utilisateur** : où l'app lit et écrit, ce qui peut être perdu, ce qui sort de la machine.

Poser seulement les questions dont la réponse change l'audit (cible : store ? payant ? public ?), une à la fois.

## 2. Grille d'audit

Pour chaque axe, chercher des preuves (fichier et ligne, capture, mesure, sortie de commande). Ne pas lister un axe sans constat.

| Axe | À vérifier (liste issue de projets réels) |
| --- | --- |
| Fonctionnel | Les besoins exprimés sont-ils couverts ? Actions groupées / sélection multiple dans les listes ; rafraîchissement quand les données changent ailleurs ou après une fenêtre de réglages ; états vides et erreurs. |
| Sûreté des données | Journal avant chaque opération destructrice, annulation (profondeur, par lot), aucun écrasement, reprise après interruption, fichiers corrompus mis de côté plutôt que bloquants. |
| Réactivité | Aucun accès disque/réseau sur le fil de l'interface (y compris tests d'existence sur un partage) ; retour visible pendant une opération longue (ce qui se passe, restant, arrêt) ; contrôles désactivés qui paraissent figés (arbre blanc) ; clignotement des opérations rapides. |
| Performance | Démarrage, mémoire, chargement d'images, grands volumes, réseau lent ; mesurer sur les données réelles en lecture seule si l'utilisateur l'accepte. |
| UX et débutants | Premier lancement compréhensible sans aide ; visite guidée, aide contextuelle, consigne de prochaine action ; libellés, gros caractères ; petites largeurs (1024 / 1366 px) ; vocabulaire rassurant. Approfondir avec `concevoir-ameliorer-ui-ux`. |
| Accessibilité | Clavier complet, focus, noms accessibles, contraste élevé, DPI par écran, lecteur d'écran (dire ce qui n'a pas été testé). |
| Langues | Chaînes en dur ; catalogues aux clés et paramètres identiques (test de parité) ; textes coupés. |
| Sécurité et vie privée | Secrets, télémétrie, réseau, permissions/capacités et leur justification, déclaration de confidentialité dans l'app. |
| Qualité du code et tests | Règles isolées et testées ; avertissements ; dette ; tests qui vérifient un comportement (pas la structure). |
| Construction et CI | Build reproductible, avertissements en erreur, tests en CI, paquets produits, scénarios d'interface avec captures, test du paquet (Windows : installation MSIX + WACK ; Android : AAB, targetSdk, Vitals). |
| Store et monétisation | Identité, fiche par langue et limites, captures, logos, confidentialité, classification d'âge, capacités restreintes justifiées, prix/essai/licence, ce que seul l'utilisateur peut faire (compte, fiscalité). |
| Documentation et pilotage | Spécifications numérotées avec statut, architecture à jour, validation datée, sprints ; liens valides depuis le paquet distribué. |

## 3. Rapport d'audit

Commencer par la synthèse : 3 à 5 constats majeurs et la recommandation. Puis un tableau :

| N° | Axe | Constat | Preuve | Effet | Gravité (bloquant / important / confort) | Effort | Action proposée | Vérification |

Séparer défaut observé, risque probable à confirmer et préférence. Ne pas inventer de mesure ni de score. Finir par un **plan d'action en sprints courts** (1 à 3 jours), ordonnés par gravité et dépendances, avec pour chaque tâche : qui (l'assistant / l'utilisateur), lien vers le constat, critère de fin. Livrer le rapport dans le format de documents du projet ; ajouter `docs/projet/sprints.md` s'il n'existe pas.

## 4. Appliquer le plan (si demandé)

- Travailler sur une branche dédiée, sprint par sprint ; un commit par sujet avec un message clair.
- **Définition de « terminé »** pour chaque correction ou fonctionnalité : code + chaînes dans toutes les langues + aide/onboarding si l'écran change + doc (utilisation, statut dans les spécifications, sprint, validation datée) + test de la règle + scénario d'interface en CI avec capture **relue** + CI verte.
- Sans appareil cible sous la main : CI comme banc d'essai (Windows : `windows-latest`, lancement réel, touches envoyées après un vrai clic de focus, captures en base64 dans le journal si le quota d'artefacts est plein ; Android : émulateur ou tests de captures). Ajouter des interrupteurs de test (données isolées, licence simulée, lenteur simulée) pour montrer les états difficiles.
- Après chaque sprint : dire ce qui est fait, ce qui est vérifié automatiquement, ce qui reste à recetter chez l'utilisateur, et comment récupérer la version (`git pull`, script de publication, où se trouve le paquet).
- Ne pas élargir sans accord : proposer les ajouts dans le sprint suivant.

## 5. Mise à jour de l'audit

Quand l'utilisateur demande si les docs, spécifications, architecture ou sprints sont à jour : vérifier chaque document contre le code et l'historique Git (dates, fonctionnalités absentes), corriger ou reconstituer (sprints à partir de l'historique), puis dire précisément ce qui était périmé.
