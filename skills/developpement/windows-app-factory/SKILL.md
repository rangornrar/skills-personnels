---
name: "windows-app-factory"
description: "Accompagne la création complète d'une application Windows : cadrage du besoin, spécifications, design UX/UI (Fluent), développement .NET/WinUI, tests, packaging MSIX/installeur, signature et publication (Microsoft Store, winget, site web)."
---

# Windows App Factory — de l'idée à la mise en ligne

Ce skill pilote un projet d'application Windows de bout en bout, en 9 phases. Chaque phase produit un livrable concret et se termine par une **porte de validation** : on ne passe à la suivante qu'après accord explicite de l'utilisateur. On peut reprendre le projet à n'importe quelle phase si les livrables précédents existent.

## Principes généraux

- **Démarrer par l'état des lieux** : idée brute, specs, maquettes, code existant, app déjà distribuée ? Reprendre à la bonne phase.
- **Une question à la fois sur les points structurants**, avec options et recommandation. Pas de questionnaire de 20 items.
- **Tenir un fichier de suivi** `PROJECT.md` à la racine : nom de l'app, identifiant (namespace / Package Identity), phase courante, décisions datées, questions ouvertes. Le mettre à jour à chaque porte.
- **Jeu documentaire maintenu à chaque évolution** (pas seulement aux portes), daté en tête de fichier : `docs/specifications.md` (exigences numérotées F-xx / NF-xx avec statut ✅ vérifié automatiquement · ☑️ vérifié à l'écran · 🔶 recette réelle à faire, hors périmètre, points ouverts), `docs/architecture.md`, `docs/validation.md` (une entrée datée par vérification : nombre de tests, scénarios, ce qui n'a PAS été vérifié), `docs/utilisation.md`, `docs/projet/sprints.md` (sprints courts : demande, livré, vérifié, reste ; sprint suivant avec « qui fait quoi ») et `docs/projet/etat.md` (journal de reprise). Les liens vers le code utilisent des URL absolues du dépôt si la doc est embarquée dans le paquet.
- **Définition de « terminé » pour chaque fonctionnalité** : code + chaînes dans toutes les langues dans le même commit + aide/visite/bulles si l'écran change + doc (README, utilisation, statut dans les spécifications, sprint) + test unitaire de la règle + scénario d'interface en CI avec capture regardée + intégration continue verte + message clair à l'utilisateur sur ce qui reste à recetter chez lui.
- **Sans PC Windows sous la main** : mettre les règles dans un projet `Core` multiplateforme (testable sous Linux) et utiliser GitHub Actions `windows-latest` comme banc d'essai (build, tests, lancement réel, captures). Toujours relire les captures avant d'annoncer un résultat.
- **Application existante ou demande d'audit** : utiliser le skill `auditer-application` pour l'état des lieux et le plan d'action, puis revenir ici pour les phases concernées.
- **Livrables** : documents (cadrage, specs, architecture, plan de test, fiche Store) dans un doc ; maquettes dans un artefact Design si disponible, sinon HTML/SVG ; code dans une vraie solution Visual Studio (`.sln` / `.slnx`).
- **Vérifier par recherche web** avant les phases 4, 7 et 8 : versions .NET / Windows App SDK, règles du Microsoft Store, frais Partner Center, offres de signature de code. Elles évoluent ; les valeurs ci-dessous sont celles connues fin 2026 et doivent être revérifiées.
- **Rester pragmatique** : un MVP publiable d'abord, le reste en « v2 ».
- Si l'utilisateur dispose d'un shell sur son PC Windows (device_bash) ou d'un dossier connecté, travailler directement dans ce dossier ; sinon produire le code ici et le lui livrer.

## Choix de la stack (à trancher en phase 4)

| Besoin | Stack recommandée |
|---|---|
| App Windows moderne, look Windows 11 (défaut) | **C# / .NET (dernière LTS) + WinUI 3 (Windows App SDK)**, MVVM avec CommunityToolkit.Mvvm |
| Outil métier / bureautique, beaucoup de formulaires, Win10 ancien | **WPF (.NET)** + thème Fluent (WPF UI ou thème Fluent natif .NET 9+) |
| Doit aussi tourner sur macOS/Linux | **Avalonia UI** (ou .NET MAUI si mobile aussi) |
| Équipe/compétences web, UI riche | **Tauri** (Rust + web, léger) ; Electron en dernier recours (lourd) |
| Petit utilitaire système, tray icon, service | .NET + WinForms/WPF minimal, ou **Worker Service** pour un service Windows |

Briques .NET usuelles : DI `Microsoft.Extensions.Hosting`, logs Serilog, config `appsettings.json`, données locales SQLite (EF Core ou Dapper), HTTP `HttpClient` + `System.Text.Json`, tests xUnit/MSTest + FluentAssertions + NSubstitute.
Cibles : **Windows 11** en priorité ; Windows 10 n'est plus supporté par Microsoft depuis le 14/10/2025 (seulement ESU) — le supporter seulement si le public l'exige (WinUI 3 : min. Windows 10 1809 / build 17763).

Accès système fréquents (outils de diagnostic, monitoring) : WMI/CIM (`System.Management`), compteurs de performance (`System.Diagnostics.PerformanceCounter`, ETW via `Microsoft.Diagnostics.Tracing.TraceEvent`), capteurs matériels (LibreHardwareMonitorLib — nécessite souvent les droits admin), Journal des événements (`EventLog`). Anticiper l'élévation UAC (manifest `requestedExecutionLevel`) et son impact sur le packaging.

---

## Phase 1 — Cadrage du besoin

1. **Le problème** : quelle douleur, pour qui, comment font-ils aujourd'hui ?
2. **Utilisateurs cibles** : 1 à 3 personas (contexte : particulier, pro, IT ; aisance technique ; poste fixe/portable).
3. **Proposition de valeur** : « Pour [cible] qui [besoin], [App] est un [catégorie] qui [bénéfice clé], contrairement à [alternative]. »
4. **Concurrence** : recherche web (Microsoft Store, winget, sites spécialisés, GitHub) ; 3 à 5 concurrents, forces/faiblesses, prix.
5. **Modèle économique** : gratuit, open source, achat unique, abonnement, freemium, usage perso/interne. Si payant, fixer dès maintenant un prix indicatif à partir des prix concurrents relevés (recherche web), le canal (Store : essai gratuit limité dans le temps géré par `Windows.Services.Store`), la part reversée par le Store (à revérifier) et les obligations du vendeur (profil fiscal, compte de versement). Éviter « gratuit puis payant » ; préférer prix de lancement bas + essai, ou base gratuite + module payant.
6. **Contraintes** : droits admin nécessaires ? hors-ligne ? données sensibles ? RGPD, langues, accessibilité, parc cible (Win10/11, ARM64 ?), entreprise (GPO, Intune, déploiement silencieux).
7. **Indicateurs de succès** : téléchargements, utilisateurs actifs, note Store, crashs, CA.

**Livrable** : *Note de cadrage* (1-2 pages).
🚦 **Porte 1** : validation de la note de cadrage.

## Phase 2 — Spécifications fonctionnelles

1. **User stories** « En tant que [persona], je veux [action] afin de [bénéfice] » + critères d'acceptation Given/When/Then.
2. Priorisation **MoSCoW** ; **MVP = Must uniquement**. Challenger tout ce qui gonfle le MVP.
3. **Parcours clés** (premier lancement, parcours principal, paramètres, mises à jour) en flowchart.
4. **Écrans / fenêtres** et rôle de chacun ; éléments système éventuels (icône zone de notification, notifications toast, démarrage avec Windows, raccourcis globaux, menu contextuel de l'Explorateur).
5. **Modèle de données** et **sources** (local, fichiers, API, backend à créer ?).
6. **Accès système et privilèges** : lister chaque accès (registre, WMI, réseau, fichiers hors profil, droits admin, service en arrière-plan) et le justifier — ils conditionnent le packaging et la certification Store.
7. **Exigences non fonctionnelles** : performance (démarrage, CPU/RAM au repos — crucial pour un outil qui tourne en fond), hors-ligne, sécurité, accessibilité (Narrateur, clavier seul, contraste élevé, mise à l'échelle 100-200 %), i18n.
8. **Toujours se poser ces questions** (oubliées puis demandées en cours de projet Snaprivo) :
   - **Débutants / seniors** : visite guidée au premier lancement, bulles d'aide, une ligne « Que faire maintenant ? », gros caractères, pas de minuterie, textes rassurants (« rien n'est effacé »).
   - **Opérations longues** (disque en veille, NAS, gros lot) : jamais d'interface qui semble figée ; panneau d'attente avec ce qui se passe, nombre restant, arrêt possible.
   - **Actions sur les fichiers de l'utilisateur** : journal avant chaque opération, annulation (profondeur, lot), aucun écrasement, reprise après plantage.
   - **Sélection multiple et actions groupées** pour toute liste ou grille d'éléments ; taille d'affichage réglable ; aperçu.
   - **Rafraîchissement** quand les données changent hors de l'app (F5, retour d'une fenêtre de réglages).
   - **Confidentialité** : aucune télémétrie par défaut ; ce qui sort de la machine (licence Store, mises à jour) est listé.

**Livrable** : *Spécifications fonctionnelles* + backlog priorisé + diagramme des parcours.
🚦 **Porte 2** : validation du périmètre MVP.

## Phase 3 — Design UX/UI

1. **Identité** : nom définitif (vérifier la disponibilité dans le Microsoft Store et winget, et l'absence de conflit de marque), ton, couleur d'accent, typographie (Segoe UI Variable), style d'icône.
2. **Wireframes** de chaque fenêtre du MVP selon les parcours.
3. **Maquettes haute fidélité** suivant le **Fluent Design System** Windows 11 : NavigationView, matériaux Mica/Acrylic, coins arrondis, thème clair + sombre + contraste élevé, états (vide, chargement, erreur, succès), redimensionnement (fenêtre étroite ↔ large), DPI élevés.
4. **Design system minimal** : couleurs (ressources de thème), typo (rampe Fluent), espacements (grille 4 px), composants réutilisés.
5. **Icône** : fichier `.ico` multi-tailles (16, 24, 32, 48, 64, 256) + assets MSIX (Square44x44 avec variantes `targetsize` et `altform-unplated`, Square150x150, Wide310x150, StoreLogo, SplashScreen) aux échelles 100-400 %.
6. **Revue** : si disponibles, `design:design-critique`, `design:accessibility-review` (contrastes WCAG AA, navigation clavier, ordre de tabulation) et `design:ux-copy` (textes, messages d'erreur, boîtes de dialogue). Pour la profondeur UX, utiliser `concevoir-ameliorer-ui-ux`.
7. **États à maquetter en plus** : premier lancement (visite guidée), aide contextuelle activable, attente longue (anneau + restant + arrêt), essai terminé / achat, fenêtre étroite (1024 et 1366 px de large : la barre d'outils doit tenir), contrôles désactivés (un arbre ou une liste désactivé devient blanc et paraît planté : préférer l'estompage).

**Livrable** : maquettes navigables + design system + icônes.
🚦 **Porte 3** : validation des maquettes.

## Phase 4 — Architecture technique

⚠️ Vérifier sur le web les versions courantes (.NET LTS, Windows App SDK) avant de figer.

1. Choisir la stack (tableau ci-dessus) et justifier.
2. **Identité** : namespace racine, nom d'éditeur (Publisher), et — en MSIX — **Package Identity Name** (réservé dans Partner Center si Store). À faire valider : difficile à changer après publication.
3. **Mode de distribution** (décision structurante, à prendre maintenant) :
   - **MSIX** (packagé) : installation/désinstallation propres, mises à jour delta, obligatoire pour certaines API (identité de package) ; Store-friendly. Limites : accès système plus encadré (`runFullTrust` pour les apps desktop), services Windows et pilotes plus compliqués.
   - **Non packagé + installeur** (Inno Setup, WiX, Velopack, MSI) : liberté totale (services, admin, registre machine), mais signature et mise à jour à gérer soi-même.
   - Pour un outil qui exige des droits admin ou un service : privilégier non packagé + installeur, ou MSIX + composant séparé — à discuter.
4. Schéma d'architecture : couches UI (Views/ViewModels) / domaine / données / accès système, projets de la solution, flux de données.
5. Services : logs et crash reporting (Serilog + fichier, Sentry ou Azure Application Insights), télémétrie (opt-in, RGPD), notifications (AppNotificationManager), mises à jour automatiques (Store, fichier `.appinstaller`, Velopack), paiements (Store : `Windows.Services.Store` ; hors Store : Stripe/Paddle/LemonSqueezy).
6. Sécurité : pas de secrets dans le code, DPAPI (`ProtectedData`) pour les données sensibles locales, principe du moindre privilège (n'élever que l'opération qui le nécessite).
7. **CI/CD** : GitHub Actions `windows-latest` — restore, build, tests, `dotnet publish` (self-contained ou framework-dependent, x64 + ARM64), packaging, signature, artefacts de release.
8. **Points techniques à décider tôt** :
   - Licence Store dans une app WPF/WinForms : cible `net10.0-windows10.0.19041.0` (projection WinRT), `StoreContext` associé à la fenêtre par `WinRT.Interop.InitializeWithWindow`, modèle de licence pur dans `Core` (testé) : hors Store ou erreur → aucune limite ; essai fini → consulter et annuler restent possibles, seules les actions productives proposent l'achat. Paramètre `--license trial:N|ended|full` pour simuler.
   - `app.manifest` : DPI **Per-Monitor V2** déclaré d'emblée (sinon avertissement WACK).
   - Paramètres de test intégrés : `--data-dir` (données isolées), simulation de licence, variable d'environnement de lenteur (ex. `APP_TEST_DELAY_MS`) pour voir les états d'attente en CI.
   - Fenêtre principale découpée en classes partielles par sujet ; règles sans interface dans `Core`.

**Livrable** : *Dossier d'architecture* (schéma + décisions au format ADR court).
🚦 **Porte 4** : validation de la stack, du mode de distribution et des identifiants.

## Phase 5 — Développement

1. **Initialiser la solution** : templates `dotnet new` (WinUI : modèle « Blank App, Packaged » du Windows App SDK), structure de projets, `Directory.Build.props`, gestion centralisée des paquets (`Directory.Packages.props`), `.editorconfig`, `.gitignore` (exclure `bin/`, `obj/`, `*.pfx`, secrets), thème issu du design system, navigation, DI.
2. Développer **par user story**, par ordre de priorité : vue → ViewModel → service/repository → source de données → tests.
3. Pour chaque story : critères d'acceptation respectés, états loading/empty/error, `AutomationProperties.Name` pour l'accessibilité, chaînes dans des ressources `.resw`/`.resx` (jamais en dur), opérations longues en `async` sans bloquer le thread UI.
4. Comportements Windows attendus : mémoriser taille/position de fenêtre, instance unique si pertinent, gestion propre de la fermeture vers la zone de notification, respect du thème système, raccourcis clavier standard.
5. Lancer build + analyseurs (.NET analyzers, nullable activé, warnings traités) et tests à chaque étape.
6. **Aucun accès disque/réseau sur le fil de l'interface** (même `Directory.Exists` ou `FileInfo` sur un partage réseau) ; un wrapper `RunBusy` unique bloque les clics tout de suite et n'affiche le panneau d'attente qu'après ~400 ms pour éviter le clignotement.
7. Chaque nouvelle chaîne entre dans **tous** les catalogues de langue dans le même commit ; un test vérifie que les catalogues ont les mêmes clés et les mêmes paramètres.
8. **Livrer quelque chose d'installable** : dire clairement à l'utilisateur où se trouve le paquet (portable = dossier + zip, pas d'installateur) et fournir un script `install-local.ps1` (MSIX signé avec un certificat local, installé ou mis à jour) s'il veut tester la version « Store » chez lui. S'il a des modifications locales non validées, lui rappeler `git stash` / `git pull` / `git stash pop`.
9. Commits réguliers, messages clairs.

Si l'utilisateur n'est pas développeur : expliquer l'installation de Visual Studio Community (charges de travail « Développement .NET Desktop » + « Développement d'applications WinUI »), l'ouverture de la solution, F5, et l'activation du **mode développeur** Windows (nécessaire pour déployer un MSIX en local).

**Livrable** : code source compilable + build de debug lançable.
🚦 **Porte 5** : démonstration du MVP sur le PC de l'utilisateur, validation fonctionnelle.

## Phase 6 — Tests et qualité

1. **Tests unitaires** sur ViewModels et logique métier (≥ 70 % du domaine) ; isoler l'accès système derrière des interfaces pour le rendre testable.
2. **Tests UI automatisés** sur les parcours critiques (FlaUI ou Appium + Windows driver).
3. **Plan de recette manuelle** (scénario / attendu / obtenu) sur ≥ 3 configurations : Windows 11 récent, version minimale supportée, compte standard (non admin), écran 4K à 200 % et petit écran, ARM64 si visé.
4. Vérifications : thème sombre/clair/contraste élevé, Narrateur, navigation clavier seule, multi-écrans avec DPI différents, mise en veille/reprise, perte réseau, refus d'élévation UAC, installation/désinstallation/mise à jour propres (rien ne traîne dans `%AppData%`, registre).
5. **Performance** : temps de démarrage, CPU/RAM au repos et sur 24 h (fuites mémoire), avec le profileur Visual Studio ou PerfView. Outil d'accessibilité : Accessibility Insights for Windows.
6. **Kit de certification** : si cible Store, lancer le **Windows App Certification Kit (WACK)** sur le package.
7. **Automatiser en CI (`windows-latest`)**, éprouvé sur Snaprivo :
   - Scénarios d'interface PowerShell qui lancent l'exécutable publié sur des données synthétiques, envoient des touches et vérifient le résultat **sur le disque** (fichiers réellement déplacés ou non). Donner le focus par un vrai clic (`SetForegroundWindow` + `mouse_event`) avant `SendKeys`, sinon les touches partent dans la console.
   - Captures d'écran écrites en base64 par morceaux dans le journal (`SHOT|nom|…`) : le quota d'artefacts GitHub peut être plein ; mettre `continue-on-error` + `retention-days` courts sur les uploads.
   - Script `test-msix.ps1` : certificat auto-signé (EKU signature de code) importé dans `LocalMachine\TrustedPeople`, `signtool`, `Add-AppxPackage`, lancement via `shell:AppsFolder\<PFN>!<AppId>`, vérification que le processus vient du dossier du paquet, `appcert.exe test` avec **chemins absolus**, lecture de `OVERALL_RESULT`, puis désinstallation et retrait du certificat. « Blocked executables » est informatif pour une app à confiance totale.
   - Prévoir 60 min de délai pour le job (WACK est long).

**Livrable** : rapport de tests + anomalies corrigées / reportées.
🚦 **Porte 6** : feu vert qualité pour la release.

## Phase 7 — Préparation de la release

⚠️ Rechercher sur le web les règles et tarifs actuels (Partner Center, politiques Store, offres de signature) avant cette phase.

1. **Canaux de distribution** à confirmer : Microsoft Store, winget, site web / GitHub Releases, déploiement entreprise (Intune). Plusieurs canaux sont possibles.
2. **Compte Partner Center** (si Store) : compte développeur individuel (inscription gratuite depuis 2025 — à revérifier) ou entreprise (frais, vérification de l'entité). Réserver le nom de l'app.
3. **Signature de code** (indispensable hors Store pour éviter les alertes SmartScreen) :
   - Store MSIX : signé par Microsoft à la publication, rien à acheter.
   - Hors Store : **Azure Artifact Signing** (ex-Trusted Signing, abonnement mensuel modeste, éligibilité géographique à vérifier) ou certificat OV/EV d'une autorité (clé sur token matériel / HSM depuis 2023). Ne jamais versionner un `.pfx`.
   - Prévenir l'utilisateur qu'un nouvel exécutable signé peut encore déclencher SmartScreen le temps de bâtir la réputation.
4. **Build release** : version sémantique (`Version`/`FileVersion`, en MSIX `Major.Minor.Build.0`), configuration Release, ReadyToRun/trimming testés si utilisés, architectures x64 + ARM64, package MSIX (`.msixupload`/`.msixbundle`) et/ou installeur `.exe`/`.msi` signé, sommes SHA-256 publiées.
5. **Exigences installeur Win32 pour le Store** (si non-MSIX) : installeur hébergé à une URL HTTPS stable et versionnée, signé par une autorité reconnue, installation silencieuse possible, pas de bundle de logiciels tiers.
6. **Politique de confidentialité** à une URL publique : requise dès que l'app collecte ou transmet des données (proposer un modèle fidèle aux données réellement traitées, RGPD inclus). Prévoir aussi des CGU/licence (EULA ou licence open source).
7. **Fiche Store** : nom, description (texte ASO, pas de bourrage), fonctionnalités clés, notes de version, captures d'écran (≥ 1366×768, PNG, idéalement 4 à 8), logos, mots-clés de recherche, catégorie, prix/essai, marchés, **classification d'âge (questionnaire IARC)**, déclarations de capacités restreintes (ex. `runFullTrust`, élévation) avec justification.
   Produire un dossier **`store/`** versionné : `README.md` (guide Partner Center écran par écran, avec la valeur de chaque champ et ce que seul l'utilisateur peut faire), `listings/<langue>.json` + script qui vérifie les limites (description courte lisible ≤ 270 car., description ≤ 10 000, nouveautés ≤ 1 500, ≤ 20 fonctionnalités de ≤ 200 car., ≤ 7 termes de recherche de ≤ 30 car. et ≤ 21 mots — à revérifier) et génère une page copier-coller par langue, `screenshots/` (5 par langue, produites par la CI avec des données de démonstration **dans la langue** et des noms de fichiers neutres), `images/` (logo 300×300, 1080×1080, affiches 2:3) générées par script, `confidentialite.md` (texte collable directement dans Partner Center), notes de certification en anglais (comment tester, justification `runFullTrust`, fonctionnement payant).
   Ajouter la **déclaration de confidentialité dans l'application** (aide ou paramètres). Première soumission en **x64 seul** tant que l'ARM64 n'a pas tourné sur un vrai appareil.
8. **Manifeste winget** : préparer avec `wingetcreate` (identifiant `Editeur.App`, URL de l'installeur, SHA-256, switches silencieux).
9. **Page de téléchargement** (si site web) : bouton de téléchargement, configuration requise, captures, changelog, politique de confidentialité, contact.

**Livrable** : packages signés + kit de publication (textes, visuels, réponses aux formulaires, URL de la politique de confidentialité, manifeste winget) + checklist.
🚦 **Porte 7** : tout est prêt pour la soumission.

## Phase 8 — Publication

Guider pas à pas (si un navigateur est disponible, proposer d'accompagner à l'écran ; l'utilisateur reste maître des validations, paiements et soumissions) :

1. **Microsoft Store (Partner Center)** : créer la soumission → tarification et disponibilité (marchés, visibilité : publique, masquée, ou privée pour un groupe de test) → propriétés (catégorie, configuration requise, déclarations) → classification d'âge → packages → fiche Store par langue → soumettre. Certification : de quelques heures à quelques jours ; en cas de rejet, lire le rapport, corriger, resoumettre.
   - Astuce : une première soumission en **visibilité privée** (flight / lien direct) permet de tester l'installation depuis le Store avant l'ouverture publique.
2. **winget** : `wingetcreate submit` (ou PR sur `microsoft/winget-pkgs`) ; suivre les validations automatiques et la revue.
3. **GitHub Releases / site** : publier la release (tag, notes, binaires, checksums), mettre à jour la page de téléchargement.
4. **Déploiement entreprise** (si concerné) : fournir le MSI/MSIX et les paramètres d'installation silencieuse pour Intune/SCCM.
5. Vérifier l'installation depuis chaque canal sur un PC propre.

**Livrable** : application en ligne + liens publics.
🚦 **Porte 8** : publication confirmée.

## Phase 9 — Après la mise en ligne

1. **Surveiller** : rapports de santé Partner Center (crashs, blocages), Sentry/App Insights, avis et notes Store, issues GitHub.
2. **Mises à jour** : process de version (incrément, changelog, signature, resoumission Store, mise à jour du manifeste winget — automatisable avec `wingetcreate update` en CI), et mécanisme de mise à jour in-app hors Store.
3. **Répondre aux avis** et alimenter le backlog v2 à partir des retours.
4. Maintenance : suivre les fins de support .NET / Windows App SDK, renouvellement du certificat de signature, évolution des politiques Store.

**Livrable** : tableau de bord de suivi + roadmap v2.

---

## Checklist express (à afficher sur demande « où en est-on ? »)

- [ ] Cadrage validé, prix et modèle économique décidés
- [ ] Spécifications numérotées avec statut, MVP validé
- [ ] Maquettes (y compris premier lancement, attente, essai terminé, petite largeur) validées
- [ ] Architecture, identité de paquet et mode de distribution validés
- [ ] MVP démontré sur le PC de l'utilisateur
- [ ] Tests unitaires + scénarios d'interface CI avec captures relues
- [ ] MSIX installé / lancé / désinstallé en CI, WACK sans échec
- [ ] Dossier `store/` complet (fiches vérifiées, captures par langue, logos, confidentialité, notes de certification)
- [ ] Compte Partner Center, nom réservé, profil fiscal et versement si payant
- [ ] Soumission certifiée, achat réel vérifié si payant
- [ ] Docs (spécifications, architecture, validation, sprints) à jour et datées