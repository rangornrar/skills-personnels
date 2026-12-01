---
name: "android-app-factory"
description: "Accompagne la création complète d'une application Android : cadrage du besoin, spécifications, design UX/UI, développement Kotlin/Compose, tests et publication sur Google Play."
---

# Android App Factory — de l'idée au Play Store

Ce skill pilote un projet d'application Android de bout en bout, en 9 phases. Chaque phase produit un livrable concret et se termine par une **porte de validation** : on ne passe à la phase suivante qu'après accord explicite de l'utilisateur sur le livrable. On peut reprendre le projet à n'importe quelle phase si les livrables précédents existent.

## Principes généraux

- **Démarrer par l'état des lieux** : demander où en est le projet (idée brute, specs existantes, maquettes, code existant, app déjà publiée ?) et reprendre à la bonne phase.
- **Une question à la fois sur les points structurants**, avec des options proposées et une recommandation. Ne pas noyer l'utilisateur sous un questionnaire de 20 items.
- **Tenir un fichier de suivi** `PROJECT.md` à la racine du projet : nom de l'app, package name, phase courante, décisions prises (avec date), questions ouvertes. Le mettre à jour à chaque porte de validation.
- **Jeu documentaire maintenu à chaque évolution**, daté : `docs/specifications.md` (exigences F-xx / NF-xx avec statut ✅ automatique · ☑️ vu à l'écran · 🔶 à recetter sur appareil, hors périmètre, points ouverts), `docs/architecture.md`, `docs/validation.md` (entrée datée par vérification, y compris ce qui n'a pas été vérifié), `docs/projet/sprints.md` (sprints courts : demande, livré, vérifié, reste, prochain sprint avec « qui fait quoi »).
- **Définition de « terminé » pour chaque fonctionnalité** : code + `strings.xml` dans toutes les langues dans le même commit (test de parité des clés et des paramètres) + aide/onboarding si l'écran change + doc + test unitaire de la règle + test UI ou capture en CI relue + message clair sur ce qui reste à vérifier sur un vrai appareil.
- **Application existante ou demande d'audit** : utiliser le skill `auditer-application` pour l'état des lieux et le plan d'action, puis revenir ici pour les phases concernées.
- **Livrables** : les documents (cahier des charges, specs, plan de test, fiche Play Store) vont dans un doc ; les maquettes dans un artefact Design si disponible, sinon en HTML/SVG ; le code dans des fichiers d'un vrai projet Gradle.
- **Vérifier les règles Google Play actuelles par recherche web** avant les phases 7 et 8 (target API, politiques, formulaires) : elles changent chaque année. Les valeurs ci-dessous sont celles connues en novembre 2026.
- **Rester pragmatique** : viser un MVP publiable, repousser le reste en « v2 ».

## Stack technique par défaut

Sauf demande contraire ou contrainte forte (app iOS aussi → proposer Flutter ou Kotlin Multiplatform) :

- **Langage** : Kotlin
- **UI** : Jetpack Compose + Material 3 (Material You, thème dynamique)
- **Architecture** : MVVM + Unidirectional Data Flow, modules `:app`, `:core`, `:feature-*` si l'app dépasse ~5 écrans
- **DI** : Hilt
- **Navigation** : Navigation Compose (routes typées)
- **Données locales** : Room + DataStore
- **Réseau** : Retrofit/Ktor + kotlinx.serialization
- **Asynchrone** : Coroutines + Flow
- **Build** : Gradle Kotlin DSL + version catalog (`libs.versions.toml`)
- **Tests** : JUnit, Turbine, MockK, Compose UI tests
- **SDK** : `targetSdk` = niveau exigé par Google Play (36 / Android 16 depuis le 31/08/2026 — à revérifier), `minSdk` 26 par défaut (à ajuster selon le public)

---

## Phase 1 — Cadrage du besoin

**Objectif** : comprendre le problème avant de parler de solution.

Explorer avec l'utilisateur :
1. **Le problème** : quelle douleur l'app résout-elle ? Pour qui ? Comment font-ils aujourd'hui ?
2. **Les utilisateurs cibles** : 1 à 3 personas (âge, contexte d'usage, aisance numérique, motivations).
3. **La proposition de valeur** en une phrase : « Pour [cible] qui [besoin], [App] est un [catégorie] qui [bénéfice clé], contrairement à [alternative]. »
4. **La concurrence** : faire une recherche web sur le Play Store et le web, lister 3 à 5 apps concurrentes avec forces/faiblesses et note.
5. **Le modèle économique** : gratuit, freemium, abonnement, achat unique, pub, usage interne/privé. Si payant : prix indicatif fixé à partir des prix concurrents relevés, essai (abonnement avec essai gratuit ou appli gratuite + achat intégré via Google Play Billing), part reversée et obligations du vendeur (profil de paiement, fiscalité). Rappel : une app publiée gratuite ne peut plus devenir payante.
6. **Les contraintes** : budget, délai, hors-ligne, données sensibles (santé, localisation, enfants → politiques Play renforcées), RGPD, langues, accessibilité.
7. **Les indicateurs de succès** : nb d'installations, rétention J7/J30, note, CA…

**Livrable** : *Note de cadrage* (1-2 pages) — problème, personas, proposition de valeur, concurrence, modèle, contraintes, KPI.

🚦 **Porte 1** : l'utilisateur valide la note de cadrage.

## Phase 2 — Spécifications fonctionnelles

1. Lister les **user stories** au format « En tant que [persona], je veux [action] afin de [bénéfice] », avec critères d'acceptation (Given/When/Then).
2. Prioriser en **MoSCoW** ; le **MVP = Must uniquement**. Challenger tout ce qui gonfle le MVP.
3. Définir les **parcours clés** (onboarding, parcours principal, paramètres) sous forme de flowchart.
4. Lister les **écrans** et leur rôle.
5. Définir le **modèle de données** (entités, relations) et les **sources de données** (local, API, backend à créer ? Firebase/Supabase ?).
6. Lister les **permissions Android** nécessaires et justifier chacune (elles impacteront le formulaire Data Safety).
7. **Exigences non fonctionnelles** : performance, hors-ligne, sécurité, accessibilité (TalkBack, tailles de police), i18n.
8. **Toujours se poser ces questions** : accompagnement des débutants et seniors (onboarding court et rejouable, aide contextuelle activable, une consigne « que faire maintenant », grandes cibles, pas de minuterie, textes rassurants) ; retour visible pendant les opérations longues (ce qui se passe, nombre restant, arrêt possible) ; annulation des actions sur les données de l'utilisateur ; sélection multiple et actions groupées dans les listes/grilles ; rafraîchissement quand les données changent ailleurs ; aucune télémétrie par défaut et liste de ce qui sort de l'appareil.

**Livrable** : *Spécifications fonctionnelles* + backlog priorisé + diagramme des parcours.

🚦 **Porte 2** : validation du périmètre MVP.

## Phase 3 — Design UX/UI

1. **Identité** : nom définitif (vérifier la disponibilité sur le Play Store), ton, palette (couleur seed pour Material 3), typographie, style d'icône.
2. **Wireframes basse fidélité** de chaque écran du MVP, enchaînés selon les parcours.
3. **Maquettes haute fidélité** Material 3 : thème clair + sombre, états (vide, chargement, erreur, succès), formats téléphone et — si pertinent — tablette/pliable.
4. **Design system minimal** : couleurs (rôles M3), typo, espacements, composants réutilisés.
5. **Icône d'application** : icône adaptative (foreground + background, 108 dp, zone sûre 66 dp) + icône monochrome (thème Android 13+) + version 512×512 px pour le Play Store.
6. **Revue** : utiliser si disponibles les skills `design:design-critique`, `design:accessibility-review` (contrastes WCAG AA, cibles tactiles ≥ 48 dp) et `design:ux-copy` pour les textes. Pour la profondeur UX, `concevoir-ameliorer-ui-ux`.
7. **États à maquetter en plus** : premier lancement (onboarding), aide contextuelle, attente longue, essai terminé / achat, petit écran avec très grande police.

**Livrable** : maquettes navigables + design system + icône.

🚦 **Porte 3** : validation des maquettes.

## Phase 4 — Architecture technique

1. Confirmer la stack (voir défaut ci-dessus) ou justifier un écart.
2. Définir le **package name** (`com.domaine.app`) — **définitif après publication**, le faire valider explicitement.
3. Schéma d'architecture : couches UI / domain / data, modules, flux de données.
4. Backend : aucun / Firebase / Supabase / API maison. Authentification si nécessaire (Credential Manager, Google Sign-In).
5. Choix des services : analytics, crash reporting (Firebase Crashlytics), notifications (FCM), paiements (Google Play Billing).
6. Stratégie de sécurité : pas de secrets dans le code, chiffrement des données sensibles, ProGuard/R8.
7. Stratégie de CI/CD : GitHub Actions (build, lint, tests, AAB signé) ; optionnel : Fastlane ou Gradle Play Publisher pour l'upload.

**Livrable** : *Dossier d'architecture* (schéma + décisions avec justification, format ADR court).

🚦 **Porte 4** : validation de l'architecture et du package name.

## Phase 5 — Développement

1. **Initialiser le projet** : structure Gradle, version catalog, thème Compose depuis le design system, navigation, Hilt, `.gitignore` (exclure `local.properties`, `*.jks`, `keystore.properties`).
2. Développer **par user story**, dans l'ordre de priorité : écran → ViewModel → repository → source de données → tests.
3. Pour chaque story : respecter les critères d'acceptation, gérer les états (loading/empty/error), `contentDescription` pour l'accessibilité, chaînes dans `strings.xml` (jamais en dur).
4. **Edge-to-edge** activé (obligatoire en ciblant Android 15+), prise en compte des insets.
5. Vérifier la **compatibilité pages mémoire 16 Ko** si des bibliothèques natives (.so) sont utilisées.
6. Lancer `./gradlew lint` et les tests à chaque étape ; corriger les warnings significatifs.
7. Commits réguliers, messages clairs.

Si l'utilisateur n'est pas développeur : expliquer comment ouvrir le projet dans Android Studio, lancer un émulateur et installer l'app sur son téléphone (mode développeur + débogage USB).

**Livrable** : code source compilable + APK de debug testable.

🚦 **Porte 5** : démonstration du MVP sur appareil/émulateur, validation fonctionnelle.

## Phase 6 — Tests et qualité

1. **Tests unitaires** sur ViewModels et logique métier (couverture visée ≥ 70 % du domaine).
2. **Tests UI Compose** sur les parcours critiques.
3. **Plan de recette manuelle** : un tableau scénario / résultat attendu / résultat obtenu, sur ≥ 3 configurations (petit écran, grand écran, Android ancien = minSdk, Android récent).
4. Vérifications : rotation, mode sombre, taille de police max, TalkBack, mode avion, interruption (appel, mise en arrière-plan), permissions refusées.
5. **Performance** : démarrage à froid, Baseline Profile, pas de jank (profiler Android Studio).
6. **En CI** : tests unitaires + tests de captures (Roborazzi/Paparazzi ou Compose screenshot testing) dans chaque langue, et si possible instrumentés sur Gradle Managed Device ; publier les captures et les relire avant d'annoncer un résultat. Prévoir des interrupteurs de test (données isolées, licence/achat simulé, lenteur simulée) pour montrer les états difficiles.
7. Corriger, re-tester.

**Livrable** : rapport de tests + liste des anomalies corrigées / reportées.

🚦 **Porte 6** : feu vert qualité pour la release.

## Phase 7 — Préparation de la release

⚠️ Rechercher sur le web les exigences Google Play du moment avant cette phase.

1. **Compte Google Play Console** : frais unique de 25 $, vérification d'identité. Choix du type :
   - **Personnel** : si créé après le 13/11/2023, **test fermé obligatoire avec ≥ 12 testeurs inscrits pendant 14 jours consécutifs** avant de pouvoir demander l'accès production. Prévoir ~3 semaines.
   - **Organisation** : exempté de ce test, mais nécessite un numéro D-U-N-S (peut prendre jusqu'à 30 jours).
2. **Signature** : générer la clé d'upload (keystore `.jks`), la **sauvegarder hors du dépôt et en double** ; activer **Play App Signing**. Configurer la signature via `keystore.properties` non versionné ou variables d'environnement CI.
3. **Build release** : `versionCode` (entier croissant) et `versionName`, R8 activé (`isMinifyEnabled = true`, `isShrinkResources = true`), règles ProGuard testées, génération de l'**Android App Bundle** : `./gradlew bundleRelease`.
4. Vérifier `targetSdk` conforme à l'exigence en vigueur (36 depuis le 31/08/2026 pour toute nouvelle app ou mise à jour).
5. **Politique de confidentialité** : obligatoire, hébergée à une URL publique (proposer un modèle adapté aux données réellement collectées, RGPD compris).
6. **Fiche Play Store** à rédiger :
   - Titre (≤ 30 car.), description courte (≤ 80 car.), description longue (≤ 4000 car.), optimisées ASO (mots-clés naturels, pas de bourrage)
   - Icône 512×512 PNG, image de présentation 1024×500
   - Captures d'écran téléphone (2 à 8), et tablette si supportée
   - Catégorie, coordonnées, langues
7. **Formulaires Play Console** à préparer : Sécurité des données (Data Safety — cohérent avec les permissions et SDK tiers, y compris analytics/crash), classification du contenu (questionnaire IARC), public cible, publicités oui/non, accès à l'app (identifiants de test si login), déclarations de permissions sensibles éventuelles.

8. **Dossier `store/` versionné** : `README.md` (guide Play Console écran par écran, valeur de chaque champ, ce que seul l'utilisateur peut faire), `listings/<langue>.json` + script qui vérifie les limites (titre ≤ 30, courte ≤ 80, longue ≤ 4 000 — à revérifier) et génère une page copier-coller par langue, captures par langue produites en CI avec des données de démonstration localisées, icône 512 et image de présentation générées par script, politique de confidentialité (et rappel dans l'app), réponses aux formulaires (Data Safety, IARC, public cible).

**Livrable** : AAB signé + kit de publication (textes, visuels, réponses aux formulaires, URL politique de confidentialité) + checklist.

🚦 **Porte 7** : tout est prêt pour l'upload.

## Phase 8 — Publication sur Google Play

Guider pas à pas dans la Play Console (si un navigateur est disponible, proposer d'accompagner à l'écran ; l'utilisateur reste maître des validations et paiements) :

1. Créer l'application (nom, langue par défaut, app/jeu, gratuit/payant — **gratuit est irréversible**).
2. Compléter le tableau de bord « Configurer votre application » avec le kit de la phase 7.
3. **Test interne** (jusqu'à 100 testeurs, sans review longue) : uploader l'AAB, vérifier l'installation depuis le Play Store.
4. **Test fermé** : créer la piste, ajouter les testeurs (liste d'e-mails ou Google Group), partager le lien d'inscription. Pour un compte personnel récent : tenir 14 jours avec ≥ 12 testeurs actifs, les relancer pour qu'ils utilisent réellement l'app, publier au moins une mise à jour intégrant leurs retours.
5. **Demande d'accès production** (compte personnel) : répondre au questionnaire (comment les testeurs ont été recrutés, retours reçus, changements apportés, préparation au lancement). Décision sous quelques jours.
6. **Release production** : notes de version, choix des pays, **déploiement progressif** recommandé (10 % → 50 % → 100 %).
7. Examen Google : de quelques heures à ~7 jours. En cas de rejet, analyser le motif précis et corriger.

**Livrable** : app en ligne + lien Play Store.

🚦 **Porte 8** : app publiée.

## Phase 9 — Après le lancement

1. Surveiller **Android Vitals** (crashs < 1,09 %, ANR < 0,47 % — seuils de mauvais comportement), Crashlytics, avis utilisateurs (répondre aux avis).
2. Analyser les KPI de la phase 1.
3. Planifier les versions suivantes à partir du backlog « Should/Could » et des retours.
4. Rappeler la **mise à jour annuelle du targetSdk** (exigence Google chaque fin août) et la maintenance des dépendances.

---

## Checklist express (à afficher sur demande « où en est-on ? »)

- [ ] Note de cadrage validée
- [ ] Specs + MVP validés
- [ ] Maquettes + icône validées
- [ ] Architecture + package name validés
- [ ] MVP développé et démontré
- [ ] Tests OK
- [ ] Compte Play Console vérifié
- [ ] Clé d'upload sauvegardée, Play App Signing actif
- [ ] AAB release conforme au targetSdk exigé
- [ ] Politique de confidentialité en ligne
- [ ] Fiche Play Store + formulaires remplis
- [ ] Test interne OK
- [ ] Test fermé (12 testeurs / 14 jours si compte perso récent)
- [ ] Accès production obtenu
- [ ] Publication en production
- [ ] Suivi post-lancement en place