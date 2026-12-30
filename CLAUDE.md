# VillageLink — contexte du projet pour Claude

## En bref

VillageLink est une application web installable (PWA) pour les associations de ressortissants
qui financent le développement de leur village d'origine : membres, cotisations, finances
transparentes, projets, annonces, réunions et discussion.

- Le propriétaire, Alpha, n'est pas développeur et travaille uniquement depuis son téléphone.
  Claude écrit, vérifie et met en ligne le code.
- Répondre en français simple, sans jargon. À la fin de chaque changement, dire précisément
  quoi tester sur le téléphone.
- Version actuelle : **2.8.1 (30/12/2026, textes seulement, aucune migration : `conditions.html` et `confidentialite.html` réécrites, `suppression-compte.html` alignée, avec l'essai, les tarifs, l'offre fondatrice, les sauvegardes et les prestataires ; tableaux dans `legal.css` ; la phrase sur `dues_private` reste sur le site de test tant que ce réglage n'est pas dans la vraie app) ; avant 2.8.0 (24/12/2026, venue de la 2.11.0 du site de test ; migration v2_11_0_finances_par_section appliquée avant la fusion, copie avant changement dans `sauvegarde_20261224._fonctions` (reverse_transaction, approve_expense, sections_release) et `sauvegarde_20261224._contraintes` : finances par section (antenne) : `section_id` sur `transactions` et `expense_requests`, une cotisation prend toujours la section du membre (`tx_section_check`), une contre-écriture et une dépense approuvée gardent leur section, une section qui a des opérations ne se supprime plus, vue `v_section_totals`, écran « Finances par section » ; la caisse reste unique (solde d'une section = répartition, peut être négatif) ; monnaies dalasi (GMD) et kwanza (AOA) ; export avec la section et la monnaie d'origine)** ; avant : **2.7.0 (23/12/2026, venue de la 2.10.1 du site de test ; migrations v2_10_0_devis_plus_de_500 et v2_10_1_devis_corrections à appliquer avant la fusion, copie avant changement dans `sauvegarde_20261223._fonctions` : tarif sur devis à partir de 501 membres, Premium = 201 à 500 au même prix ; `tier_for` renvoie `devis`, `sub_quote` sans montant, `request_subscription` refuse ; carte « Sur devis » avec WhatsApp (`VL_WA` dans app.js) et email ; bouton « Activer sur devis » du propriétaire → `owner_activate_quote` (code à 6 chiffres ; plus de 200 membres, pour qu'un devis payé reste activable si l'association perd des membres ; ne raccourcit jamais un abonnement payé ; le montant n'est pas compté dans les revenus) ; règle `subreq_select` passée à `owner_mfa_ok()`. Si une limite de taille change : `tier_for`, `owner_insights` (near_tier) et `TIERS` dans app.js)** ; avant : **2.6.0 (22/12/2026, PR 40 ; copie avant changement dans `sauvegarde_20261222._fonctions` (members_log + 10 owner_*) ; migration v2_9_0_rattachement_par_numero appliquée avant la fusion, v2_5_1_owner_mfa juste après qu'Alpha a activé son code : code à 6 chiffres (MFA TOTP Supabase, niveau aal2) obligatoire pour les fonctions owner_* via `owner_mfa_ok()` ; `am_owner` reste aal1 ; connexion par numéro + code WhatsApp présente mais masquée (`config.js` `phone: false`) tant que WhatsApp/Meta n'est pas prêt : garder le fournisseur Phone DÉSACTIVÉ dans Supabase Auth de la vraie base, et « Enable phone confirmations » ACTIVÉ le jour où on l'allume ; `claim_by_phone` relie un simple membre ajouté par le bureau à son numéro prouvé ; le journal note les changements de numéro. Récupération si Alpha perd son appli de codes : supprimer son facteur dans Supabase › Authentication › Users (ou la ligne dans `auth.mfa_factors`), puis il réactive son code.)** ; avant : 2.5.4 (17/12/2026, migration v2_5_4_rappels_justes appliquée avant la fusion, copie de l'ancienne fonction dans `sauvegarde_20261217._fonctions` : rappels de cotisation justes (`due_reminders` : tarif `fee_of`, tous les mois dus, paiements déclarés en attente exclus), carte « Recevez vos rappels » sur l'accueil, carte « Relancer tout le monde » dans Cotisations › En retard ; venue de la 2.6.0 du site de test ; si `dues()` change dans app.js (mois dus, dispenses), changer aussi `due_reminders`)** ; avant : 2.5.3 (16/12/2026, migration v2_5_3 appliquée avant la fusion, copie dans `sauvegarde_20261216` : offre fondatrice −50 % la 1re année payée à l’année, 3 formules, 10 places, plus de nouvelle fondatrice après le 30/04/2027 ; venue de la 2.9.1 du site de test); avant : 2.5.2 (12/12/2026, migrations v2_8_0 et v2_8_1 appliquées avant la fusion, copie dans `sauvegarde_20261212` : alerte quand les numéros de paiement changent vraiment : `changed_at`/`changed_by`/`changed_what` dans `pay_numbers`, carte pour tout le bureau, bandeau 7 jours pour les membres et sur l'écran Payer ; venue de la 2.8.0 du site de test)** ; avant : 2.4.6 (24/11/2026 ; migrations v2_4_3, v2_4_4 et v2_4_6 appliquées sur la vraie base avant la fusion ; sauvegarde avant migration : schéma `sauvegarde_20261124` (tables members et member_exemptions)) (design v2, suspension d'association, photo de couverture, nouvelle icône, export CSV, rapport annuel, feuille de présence, verrou par code).

## Stack

- HTML, CSS et JavaScript **sans compilation** : pas de npm, pas de framework, pas de build.
- **Supabase** (projet `ncghmfwfnzgdddnqgnnl`) : connexion email + mot de passe ou Google (client OAuth du projet Google Cloud `villagelink-512200`, `signInWithOAuth`), Postgres avec
  RLS, stockage de fichiers.
- `supabase-js` **2.45.4** chargé depuis jsDelivr (version figée).
- Hébergement : **GitHub Pages** depuis la branche `main`. Un push sur `main` = mise en ligne.
- Police **Inter** hébergée dans `fonts/` (depuis v2.2.12, plus de Google Fonts ; licence OFL dans `fonts/OFL.txt`). Thème **clair par défaut**, sombre ou automatique au choix dans « Mon profil » (`data-theme` sur `<html>`, réglage `vl:theme`).

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Coquille de la page, politique de sécurité (CSP), chargement des scripts avec `?v=N` |
| `config.js` | URL et clé publique (anon) Supabase. Jamais la clé `service_role` |
| `app.js` | Toute l'application (environ 2 750 lignes) |
| `styles.css` | Styles du design v2 : jetons (`--color-primary`…), composants, version ordinateur. **Une seule couleur de marque (#1B3A8C), aucun dégradé, aucun flou.** Les anciens noms de variables (`--accent`, `--muted`…) restent comme alias |
| `manifest.webmanifest`, `icon*` | Installation sur l'écran d'accueil |
| `sw.js` | Service worker du mode hors ligne (réseau d'abord, copie de secours) |
| `confidentialite.html`, `conditions.html`, `legal.css` | Politique de confidentialité et conditions d'utilisation (exigées par Google et le Play Store) |
| `supabase/schema.sql` | Structure complète de la base, à jour (vérifiée le 12/11/2026, version 2.2.4 : 27 tables, 5 vues, 90 fonctions identiques à la base) : référence et secours |

## Organisation de `app.js`

Une seule fonction auto-exécutée (`'use strict'`), découpée en sections dans cet ordre :
Démarrage → Outils → Rôles et droits → Contexte d'une association → Routeur → Connexion →
Accueil sans association → Cadre d'une association → Écrans → Formulaires → Événements → Session.

- **Routage par hash** : `#/`, `#/bienvenue`, `#/mot-de-passe`, `#/a/<id>/<écran>`.
- **Liens courts** (partage WhatsApp, `shortLink`) : `#/r/<8 car.>` réunion, `#/v/<8 car.>` vote, `#/rapport/<8 car. de l'asso>?m=AAAA-MM`. `openShort` retrouve la ligne (la RLS filtre) puis ouvre l'adresse complète. Lien gardé pendant la connexion Google (`sessionStorage vl:next`).
- **Écrans** : objet `V` (`home`, `membres`/`m`, `cotisations`, `encaisser`, `finances`,
  `operation`/`op`, `transparence`, `projets`/`p`, `annonces`, `reunions`/`r`, `discussion`,
  `journal`, `plus`, `parametres`). Code à lancer après l'affichage : `AFTER[écran]`.
- **Formulaires** : attribut `data-form="…"`, traités par l'objet `FORMS`.
  **Boutons d'action** : attribut `data-act="…"`.
- **Contexte** : `loadCtx(id)` charge l'association, les membres, les paiements et les soldes
  dans `S.ctx`. Rechargé si les données ont plus de 15 secondes.
- **Navigation v2** : barre du bas à 5 onglets (Accueil, Membres, Cotisations, Caisse, Vie) ; sur ordinateur (≥ 900 px) barre latérale de 272 px avec sous-pages. Le modèle est `NAV` / `SUBS` dans `app.js` : une page se rattache à un onglet par sa clé. Caisse = Mouvements, Dépenses à valider, Projets, Solidarité, Transparence, Rapport, Journal. Vie = Annonces, Discussion, Réunions, Votes, Documents (écran `vie`). Le profil (`plus`) contient Paramètres, Abonnement, Mes associations, rappels, langue, apparence.
- **Accueil selon le rôle** (`V.home`) : président / vice-président (caisse en grand, dépenses à valider, où va l'argent), trésorier ou trésorier de section (tâches, retardataires, raccourcis, bouton « Encaisser » fixe), autres membres (leur situation de cotisation d'abord).
- Pas de temps réel Supabase.
- **Service worker** `sw.js` : réseau d'abord pour tout ; sans connexion, renvoie la dernière copie. Données : seulement les lectures `/rest/v1/` (GET) et les fonctions de lecture `my_memberships`, `poll_results` ; jamais les écritures. Cache des données vidé à la déconnexion (`clearOfflineData`). Changer `SHELL`/`DATA` dans `sw.js` pour forcer un nouveau cache.

## Données (Supabase, schéma `public`)

- **27 tables** (au 12/11/2026), par thème :
  - association et membres : `associations`, `members`, `sections`, `member_categories`,
    `member_category_history`, `member_exemptions`, `join_attempts` (essais de code d'invitation) ;
  - argent : `transactions`, `fee_history` (montant de cotisation par mois de départ), `pay_numbers`
    (numéros Wave / Orange / Free), `payment_claims` (paiements déclarés par les membres),
    `expense_requests` (dépenses à valider), `collections` (solidarité, collectes) ;
  - projets : `projects`, `project_updates` ;
  - vie de l'association : `announcements`, `meetings`, `meeting_attendance`, `polls`, `poll_options`,
    `poll_votes`, `documents`, `messages` ;
  - système : `activity_log`, `push_subscriptions`, `subscription_requests`, `app_admins`.
- **Vues** (toutes en `security_invoker = true`) : `v_balances`, `v_member_paid`,
  `v_project_totals`, `v_category_totals`, `v_collection_totals`, `v_section_totals` (totaux par section, année et monnaie d'origine, depuis 2.8.0).
- **Fonctions** : 90 au 12/11/2026, liste complète dans `supabase/schema.sql`. Les plus utilisées par l'app :
  `create_association`, `join_association`, `review_join`, `regenerate_invite_code`, `my_memberships`,
  `member_contacts`, `reverse_transaction`, `declare_payment`, `confirm_payment_claim`, `hide_message`,
  `create_poll`, `cast_vote`, `close_poll`, `poll_results`, `transfer_presidency` (un seul président), `server_now` (heure du serveur pour les retards)
  (votes : aucune écriture directe dans les tables).
- **Stockage** : buckets privés `proofs` (justificatifs de paiement, 5 Mo maximum), `docs`
  (documents de l'association, 10 Mo maximum), `voice` (messages vocaux, 3 Mo) et `covers` (photo de couverture, 2 Mo, réduite sur le téléphone avant l'envoi). Chemin : `<id association>/<fichier>`.
- **Définition exacte** de chaque table, fonction et règle : `supabase/schema.sql`. Le lire avant
  de toucher à la base.

## Rôles et droits

Rôles : `president`, `vice_president`, `secretaire`, `tresorier`, `projets`, `membre`.

| Droit (`CAN` dans `app.js`) | Rôles autorisés |
|---|---|
| Gérer les membres | président, vice-président, secrétaire, trésorier |
| Changer les rôles, paramètres | président |
| Encaisser des cotisations | trésorier, président, vice-président |
| Dépenser, annuler une opération | trésorier |
| Projets | président, vice-président, responsable des projets |
| Annonces, réunions, votes | président, vice-président, secrétaire |
| Documents (déposer, retirer) | président, vice-président, secrétaire, trésorier |

## Règles de sécurité — non négociables

1. **La base décide.** Chaque droit est vérifié par la RLS et les triggers `*_guard` / `*_check`.
   `can()` dans `app.js` ne fait que cacher des boutons. Un changement de droit se fait dans la
   base **d'abord**, puis dans `CAN`.
2. Toute nouvelle table : RLS activée et politiques limitées aux membres de l'association
   (`has_role` pour écrire ; pour lire, `association_id = any ((select public.my_assoc_ids())::uuid[])`, calculé une fois par requête, depuis v2.2.10).
3. Fonctions `security definer` : toujours `set search_path = public`, et vérifier l'appartenance
   ou le rôle à l'intérieur de la fonction.
4. Toute nouvelle vue : `with (security_invoker = true)`.
5. **Les opérations financières sont définitives** (trigger `tx_no_update`) : jamais de UPDATE ni
   de DELETE sur `transactions`. Une erreur se corrige par contre-écriture avec
   `reverse_transaction`.
6. `activity_log` est en ajout seul (trigger `log_no_update`).
7. Tout texte venant d'un utilisateur ou de la base passe par `esc()` avant `innerHTML`.
8. Tout nouveau domaine externe doit être ajouté à la CSP de `index.html`, sinon il est bloqué.
9. Le dépôt est **public** : aucune clé `service_role`, mot de passe ou jeton dedans.

## Mettre en ligne un changement

1. **Base de données** : écrire la migration dans
   `supabase/migrations/<AAAAMMJJHHMMSS>_vX_Y_description.sql`, puis l'appliquer avec
   `apply_migration` (même nom, même contenu, ex. `v1_5_...`). La base d'abord, le code ensuite.
   Ajouter aussi le même SQL à la fin de `supabase/schema.sql`, qui doit rester la photo complète de la base.
2. **Cache** : augmenter le numéro `?v=` dans `index.html` pour chaque fichier modifié
   (aujourd'hui `styles.css?v=51`, `config.js?v=3`, `i18n-ff.js?v=1`, `receipt.js?v=3`, `app.js?v=102`, `fonts/inter.css?v=1`, `projet.js?v=3` dans `projet.html`). Sinon les téléphones gardent
   l'ancienne version.
3. **Vérification** : `node tests/verification.cjs` (avec Playwright, préparé au démarrage de chaque session cloud par `.claude/hooks/session-start.sh`, qui met aussi la branche à jour depuis `main` ou prévient si elle a du travail non fusionné) contrôle l'écriture du code, les fichiers appelés et leur `?v=` (rouge si un fichier a changé depuis `main` sans nouveau numéro), l'absence de clé secrète dans le dépôt, les empreintes SRI, le lecteur de reçus et l'ouverture des pages à 360 px. GitHub Actions (`.github/workflows/verification.yml`) la lance sur chaque demande de fusion et chaque envoi vers `main` : ne pas fusionner si elle est rouge. Ajouter un contrôle quand une nouvelle fonction le mérite.
4. **Commit** en français : `Version X.Y : <ce qui change>`. Sur le **site de test**, envoi direct sur `main`.
5. **Vraie app : jamais d'envoi direct sur `main`**. Étapes :
   a. une branche `version-X-Y-Z`, envoyée sur GitHub ;
   b. une demande de fusion, titre = message du commit (`gh api repos/kowly1998-ai/villagelink/pulls -f title=… -f head=<branche> -f base=main -f body=…` : les commandes `gh pr` ne marchent pas dans les sessions cloud) ;
   c. relecture par un **autre agent qui n'a pas écrit le changement** (agent `agent-protocols:code-reviewer`, avec seulement le numéro de la demande et ce fichier) ; corriger ce qu'il trouve ;
   d. la vérification GitHub (`verification`, `affichage`) doit être verte (`gh api repos/kowly1998-ai/villagelink/commits/<branche>/check-runs`) ;
   e. fusion (`gh api -X PUT repos/kowly1998-ai/villagelink/pulls/<N>/merge -f merge_method=squash`, puis supprimer la branche) : le garde-fou demande l'accord d'Alpha. GitHub Pages met en ligne en quelques minutes.
   Toute écriture sur la **vraie base** (`ncghmfwfnzgdddnqgnnl` : migration, SQL qui écrit, fonction Edge) demande aussi l'accord d'Alpha ; les lectures et la base de test passent sans question.
   **Garde-fou** (`.claude/hooks/garde-fou.cjs`, crochet `PreToolUse`, depuis v2.3.10) : refuse un envoi sur `main` de la vraie app ; demande l'accord d'Alpha pour toute écriture sur la vraie base (seule une requête unique `select`/`with` sans fonction inconnue passe sans question), une fusion, une écriture par l'API GitHub, une commande ambiguë qui pousse (`eval`, `bash -c`, `$(…)`, alias), et toute modification de lui-même ou de `.claude/settings.json`. C'est un **filet contre les erreurs, pas une serrure** : s'il plante ou dépasse 15 s, Claude Code laisse passer, et dans une session sans personne (tâche programmée) « demander » revient à bloquer. Essais : 68 cas (`/tmp/gft/run.cjs` le 17/11/2026, à refaire après chaque changement du garde-fou).
   **La serrure est la protection de `main` sur GitHub** (demande de fusion obligatoire, `verification` et `affichage` verts, aussi pour les administrateurs, pas d'envoi forcé ni de suppression). Elle ne peut pas être activée depuis une session cloud (le proxy refuse) : **à activer par Alpha** dans GitHub ; vérifier avec `gh api repos/kowly1998-ai/villagelink/branches/main --jq .protected`.
6. Dire à Alpha quoi tester sur son téléphone.
7. **Site de test** : `test.villagelinkafrica.com` (dépôt `kowly1998-ai/villagelink-test`, base Supabase de test `phkiovzhlmozpdoiigpf`). Toute nouveauté y passe d'abord ; `tests/affichage.cjs` (GitHub Actions) l'ouvre à 360 px avec une fausse base, et `tests/ecrans.cjs` ouvre les 39 écrans (président en clair et en sombre, membre) avec de longs noms et des montants au milliard : rouge si une erreur apparaît ou si un texte dépasse de l'écran ou de sa carte (`CAPTURES=1` garde une capture de chaque écran). Ajouter à sa liste `PRES` tout nouvel écran.

## Conventions produit

- Interface 100 % en français, phrases courtes. Utilisateurs non techniciens, souvent sur
  téléphone d'entrée de gamme avec une connexion lente.
- Mobile d'abord. Partage par WhatsApp (`waShare`, `waTo`).
- Montants entiers, format `fr-FR`, devise de l'association (FCFA par défaut ; aussi GNF, EUR,
  USD, XAF, CAD, GBP, GMD (dalasi) et AOA (kwanza) depuis 2.8.0).
- Paiements saisis à la main avec leur mode : Espèces, Wave, Orange Money, Free Money,
  MTN Mobile Money, Virement, Autre.
- Cotisation mensuelle : `fee_amount`, `fee_due_day`, `dues_start`. Le calcul des retards est
  dans `dues()`.

## Design v2 (2.0)

- Source : canevas « VillageLink v2 — Design system et maquettes » et guide de développement (jetons, composants, règles de rédaction, checklist de recette).
- Règles : fond clair, textes ≥ 16 px, cibles tactiles ≥ 48 px, statuts toujours avec un mot (et une icône), entrées en vert avec +, sorties en rouge avec −, animations ≤ 200 ms, pas de `backdrop-filter`.
- Ne pas réintroduire de dégradé, de verre dépoli ni de couleur de marque supplémentaire.

## Feuille de route

- **Fait** : v1.4 réunions (convocation, appel, compte rendu, partage WhatsApp) ; v1.4.1 bouton « Retirer de l'association » / « Réintégrer » sur la fiche membre (`active = false` : plus d'accès, plus de cotisation due, historique conservé) ; v1.4.2 sécurité (search_path, droits EXECUTE retirés sur les fonctions de trigger) ; v1.5 votes (secret ou à main levée, changement d'avis possible tant que le vote est ouvert).
- v1.6 documents (statuts, règlement, PV, rapports, reçus ; lecture par tous les membres).
- v1.7 rapport mensuel (écran `rapport?m=AAAA-MM`, PDF par l'impression du navigateur, résumé WhatsApp ; styles `@media print`).
- v1.8 notifications dans l'appli : la cloche (en-tête) compte les lignes de `activity_log` faites par les autres depuis la dernière visite (`localStorage vl:notif:<asso>`), écran `notifications`, pastille d'icône (`navigator.setAppBadge`). Les vraies notifications push viendront avec la version Play Store.
- v1.9 mode hors ligne (`sw.js`).
- v1.10 bouton « Continuer avec Google » sur l'écran de connexion (masquable avec `google: false` dans `config.js`).
- **Ensuite** : pilote réel avec Kansaghel, politique de confidentialité, page de présentation, Play Store.
- v2.2 lot 2 : export CSV des membres et des opérations (Paramètres, `exportData`), rapport annuel (`V.rapportannuel`), feuille de présence à imprimer (`r/<id>/feuille`), verrou par code PIN sur le téléphone (`vl:pin`, PBKDF2, effacé à la déconnexion). Politique de sécurité : plus de `'unsafe-inline'` pour `style-src` (seulement `style-src-attr`). Aucune migration de base.
- v2.2.3 (audit) : montants avec point/virgule refusés ; monnaie bloquée dès qu'il y a des montants (`associations_guard`) ; historique des cotisations (`fee_history`, `member_category_history`, `feeOf(m, période)`) ; paiement réparti sur plusieurs mois (`spread`) ; téléphone et e-mail des membres réservés au bureau (colonnes `phone`/`email` non lisibles, fonction `member_contacts`) : **toute nouvelle colonne de `members` doit être ajoutée au `grant select (...)`** ; on ne confirme pas son propre paiement déclaré ; `loadCtx` en parallèle ; verrou par code avec compteur d'essais gardé (`vl:pin:try`).
- v2.2.4 (suite de l'audit) : B6, les retards de cotisation utilisent la date du serveur (`server_now`, écart gardé dans `clockSkew` si plus de 2 minutes) ; B9, documentation remise à jour ; B8, test d'affichage étendu.
- v2.2.5 (audit B7) : numéro de saisie `client_ref` sur `transactions` et `expense_requests` (index unique par association). Les formulaires `pay` et `op` le reçoivent (`refField()`) ; un doublon refusé (`isDup`) s'affiche « déjà enregistré ». Un paiement réparti sur plusieurs mois envoie `<numéro>:1`, `:2`… **Tout nouveau formulaire qui crée de l'argent doit porter `refField()`.**
- v2.2.6 (audit S9) : relecture des 44 fonctions à droits élevés, aucune faille. Alerte « Numéros de paiement changés » sur l'accueil du président et du vice-président quand quelqu'un d'autre modifie `pay_numbers` (60 jours, jusqu'à confirmation : `vl:paynum:<asso>`, action `paynum-ok`). Entrées / sorties du mois au milliard lisibles dans la carte de la caisse.
- v2.2.7 (audit A7) : onglets du bas en 16 px sur téléphone, chaque onglet prend la largeur de son nom (`grid-template-columns:repeat(5,auto)`), même graisse pour l'onglet actif ; sur moins de 360 px, pastille d'icône à 46 px et marges réduites. Vérifié à 320 et 360 px.
- v2.2.8 : la page publique d'un projet (`public_project`, `projet.js`) n'affiche plus le texte libre des dépenses, seulement catégorie (liste fixe), date et montant ; retiré côté base, pas seulement à l'écran. Les « nouvelles du chantier » restent publiques (le bureau est prévenu de ne pas y mettre de nom). **Tout nouveau champ ajouté à `public_project` devient visible par tout le monde.**
- v2.2.9 (test de résistance du 14/11/2026) : un mois déjà payé ne peut plus être encaissé une 2e fois, quelle que soit la voie (trigger `tx_month_paid_check`, cotisation calculée par `fee_of(membre, mois)` = même calcul que `feeOf`) ; `declare_payment` refuse un mois déjà payé ; la carte d'une déclaration prévient si le mois est déjà payé. Limite de 50 membres de la formule Village aussi à la réintégration et à l'acceptation d'une demande (`members_plan_cap`). **Si `feeOf` change dans app.js, changer `fee_of` dans la base.** Association de démo sur la base de test : « Association de démo — Village de Sintiou » (comptes `<rôle>@demo.villagelink.test`).
- v2.2.10 (bug 4, lenteur) : les 24 règles de lecture utilisent `my_assoc_ids()` (associations où l'on est membre actif et validé, calculée une fois par requête) au lieu de `is_member()` ligne par ligne, et 8 index ajoutés (dont `tx_dues_idx` pour `v_member_paid`). Testé sur la base de test : droits identiques (319 vérifications, 11 comptes × 29 tables et vues), 38 pages de `v_member_paid` en 0,8 s au lieu de 36 s pour 10 ans d'historique. `is_member` et `has_role` restent pour les écritures, les fonctions et le stockage. Retour arrière : remettre `using (is_member(association_id))` sur chaque règle. Préparé par l'agent database-architect.
- v2.2.11 (relecture de l'agent database-architect) : une catégorie de cotisation déjà utilisée ne se supprime plus (`a_member_categories_in_use`, elle changerait les mois passés) ; **la caisse ne passe jamais sous zéro** (`tx_balance_check` sur toute sortie, verrou par association ; les contre-écritures restent permises) ; `cover_path` et `created_by` ne changent que par les fonctions prévues (`set_cover` passe en `vl.system`) et une association suspendue ne se modifie plus (`associations_guard`) ; association suspendue ou en lecture seule : plus de messages, présences, sections, catégories, votes ni numéros de paiement (`zz_subscription`, `assert_writable`) ; limite de 50 membres sous verrou et comptée pareil partout (actifs et validés) ; contraintes `NOT VALID` validées. Rappel : une association ne peut pas être supprimée (journal et opérations définitifs).
- v2.2.12 (audit juridique) : suppression de compte anonymisée (`delete_my_account` : fiches → « Ancien membre », contacts effacés, fiche retirée, messages supprimés ; l'app efface d'abord les fichiers vocaux, règle de stockage `voice_delete_own`) ; police Inter hébergée sur VillageLink (CSP sans Google Fonts) ; politique de confidentialité, conditions et page de suppression réécrites (responsabilités association / VillageLink, téléphone et email réservés au bureau, transferts, durées, âge minimum **15 ans**, pages publiques, suspension et fermeture). **Toute nouvelle donnée personnelle doit être ajoutée à la politique et à la suppression de compte.** Reste à faire par Alpha : déclaration à la CDP, statut juridique, relecture par un juriste.
- v2.3.2 (test) : tableau de bord du propriétaire enrichi (`#/admin`, fonction `owner_insights`, lecture seule) : argent (encaissé du mois, revenu régulier, 12 mois, passage essai → payant, essais qui finissent dans 7 jours avec bouton WhatsApp vers le président), alertes (sans trésorier, dépense en attente depuis plus de 7 jours, essai fini sans paiement, proche de la taille supérieure), usage (fonctions utilisées en 30 jours, associations endormies depuis 14 jours, membres sans compte, nouveaux comptes par semaine), pays / villes / monnaies, santé (place de la base et des fichiers face aux limites gratuites de Supabase, dernière sauvegarde). Nouvelle table `backup_runs` (RLS sans politique) : **à la mise en ligne, ajouter dans `backup-export` une ligne `insert into backup_runs (tables, accounts, checked)`** à chaque export. Le propriétaire voit le nom et le téléphone du président (ajouté à la politique de confidentialité). `tests/ecrans.cjs` ouvre aussi `#/admin`.
- v2.3.3 (test) : rapport mensuel, retardataires lisibles avec beaucoup de membres (`unpaidBlock`) : le nombre, 10 noms par ordre alphabétique (un par ligne), le reste dans « Voir les N autres » ; dans le PDF toute la liste en 3 colonnes (`.print-only`, `.names.cols`) ; le résumé WhatsApp donne seulement le nombre de retardataires, jamais les noms.
- v2.3.8 : index sur 20 clés étrangères et règle `push_select` calculée une fois par requête (alertes de performance Supabase). Aucun changement de droits.
- v2.3.9 (audit du 16/11/2026 : 52 essais d'attaque et 19 essais sur l'argent, sur la base de test) : un paiement déclaré plus grand que la cotisation du mois est réparti sur les mois suivants à la confirmation (`confirm_payment_claim`, même règle que `spread()` : 24 mois au plus, mois dispensés sautés ; **si `spread` change dans app.js, changer `confirm_payment_claim`**) ; une opération ou une dépense ne peut plus porter une date future (`tx_check`, `expense_requests_check`, un jour de marge) ; l'historique des cotisations est chargé en entier (`fetchAll`, plus de limite à 2 000 / 5 000 lignes). Connu et accepté : une contre-écriture d'entrée peut faire passer la caisse sous zéro ; les dates anciennes restent permises (reprise d'historique). Pour lancer les tests sans accès au CDN : servir une copie locale de supabase-js (`npm pack @supabase/supabase-js@2.45.4`).
- v2.3.10 : garde-fou `PreToolUse` et nouvelle méthode de mise en ligne de la vraie app (branche, demande de fusion, relecture par un autre agent, vérification verte, fusion avec l'accord d'Alpha). Relu par l'agent `agent-protocols:code-reviewer` (4 critiques et 6 importants corrigés). Aucun changement de l'application.
- v2.4.0 : lien d'invitation qui remplit le code (`#/rejoindre/<code>`, `joinLink`, `inviteText`) ; le code est gardé dans `localStorage vl:join` pendant la création du compte, la confirmation par email et Google, puis prérempli une seule fois dans « Rejoindre » (formulaire placé en premier) ; carte « Premiers pas » sur l'accueil du président seulement (cotisation, numéro Wave / Orange / Free, trésorier, membres, invitation ; « invité » = bouton WhatsApp touché `vl:invited:<asso>` ou un autre compte relié), cachée quand les 5 sont faites. Aucune migration. `tests/ecrans.cjs` vérifie le lien et la carte (`FIRSTSTEPS=1` pour la voir).
- v2.4.1 : grille **Starter / Pro / Premium** (décision d'Alpha du 18/11/2026). Clés internes inchangées (`petite` / `moyenne` / `grande`, `plan_label()` donne le nom affiché) : Starter 1-30 membres 3 000 FCFA/mois ou 30 000/an, Pro 31-200 membres 7 500 ou 75 000, Premium 201 et plus 15 000 ou 150 000 (plus de devis ; **remplacé par la v2.7.0 : Premium jusqu'à 500, puis sur devis**). Offre fondatrice : **Pro à 50 000 FCFA/an chaque année** tant que l'association est fondatrice (prix bloqué à vie, `founder_used` n'enlève plus la remise), 20 places, bouton « Rendre fondatrice » dans `#/admin`. Essai : 30 jours (déjà par défaut). Paiement par les **7 liens SasPay** de VillageLink (`SAS_LINKS` dans app.js, compte SasPay d'Alpha), Wave direct en secours ; le bureau déclare toujours la référence, le propriétaire active. **Si un prix change : changer `plan_price` ET le lien SasPay correspondant (montant fixe).** Toutes les fonctions restent incluses dans chaque formule. Relecture (PR 33) : un lien SasPay n'est proposé que si son montant (dans `SAS_LINKS`) est égal au devis du serveur, sinon seul Wave reste ; la carte du propriétaire affiche le montant attendu ; une demande `pending`, `verifying` ou `confirmed` cache le formulaire ; retirer le titre de fondatrice demande deux appuis ; `vl:join` est effacé à la déconnexion. Connu : le montant déclaré est le montant attendu, seule la vérification d'Alpha dans SasPay protège (le webhook réglera ça). Étape suivante prévue : activation automatique par webhook SasPay (`transaction.success`, signature HMAC SHA-256 `X-Webhook-Signature` sur `<timestamp>.<corps>`, sessions `POST /checkout-sessions/` avec `metadata`), d'abord en sandbox.
- v2.5.3 (16/12/2026, décision d'Alpha) : **remplace l'offre fondatrice de la v2.4.1** : −50 % sur la 1re année payée à l'année, 3 formules (Starter 15 000, Pro 37 500, Premium 75 000 FCFA), une seule fois (`sub_quote` : `founder and not founder_used` ; `owner_activate` refuse une 2e demande remisée), **10 places**, plus de nouvelle fondatrice après le **30/04/2027** (`owner_set_founder`). Plus de lien SasPay fondateur (`f12` vide) : il faut en créer un par formule dans SasPay (15 000 / 37 500 / 75 000) et l'ajouter à `SAS_LINKS` ; en attendant, Wave direct devient le bouton principal pour les fondatrices.
- v2.4.2 à v2.4.5 (24/11/2026) : « Payer ma cotisation » en cases à cocher (plusieurs mois d'un coup, ligne « Ce paiement couvre », frais de l'opérateur à la charge du membre) ; **un seul président** (`members_one_president_check`) et passation par `transfer_presidency` (carte « Passer la présidence ») ; **au plus 3 vice-présidents et 3 trésoriers** (`role_cap` + `members_role_cap_check`, `ROLE_CAP` dans app.js : changer les deux ensemble) ; récapitulatif « Encaisser » lisible (`monthsLabel`, largeur des titres `.recap`). Les doublons existants restent, seul le fait de devenir est bloqué.
- v2.4.6 (24/11/2026) : « Il reprend » sur une dispense qui commence ce mois-ci ou plus tard : choisir le mois d'avant le début **annule** la dispense (`end_exemption` retire la ligne et l'écrit au journal ; refusé si la dispense a déjà touché un mois passé).
- **Mis de côté** : paiement mobile directement dans l'app (agrégateurs type SasPay).
- **Plus tard** : publication sur le Play Store.
- La colonne `associations.plan` existe déjà pour de futures offres.

## Compétence « supabase-postgres-best-practices »

- `.claude/skills/supabase-postgres-best-practices/` (guide officiel Supabase, licence MIT, via davila7/claude-code-templates, copié tel quel le 14/11/2026) : 32 règles (index, RLS, blocages, connexions). À lire avant tout changement de base, avec l'agent database-architect.
- A servi pour le **bug 4** (v2.2.10) : règle `security-rls-performance` (fonction appelée une fois au lieu de pour chaque ligne).
- **Les règles de ce fichier passent avant les siennes** : on garde `set search_path = public` (règle de sécurité 3), les identifiants uuid, et pas de `FORCE ROW LEVEL SECURITY` sans test sur la base de test (les fonctions `security definer` en dépendent).

## Agents « ux-researcher » et « legal-advisor »

- `.claude/agents/ux-researcher.md` et `.claude/agents/legal-advisor.md` (davila7/claude-code-templates, licence MIT, copiés tels quels le 14/11/2026). Ils lisent, cherchent sur le web et rédigent ; ils ne touchent ni au code ni à la base.
- **ux-researcher** : pilote avec Kansaghel (guides d'entretien, questionnaires courts à envoyer par WhatsApp, analyse des retours). Utilisateurs francophones, souvent peu à l'aise avec le numérique, sur téléphone d'entrée de gamme. Noms et numéros anonymisés dans les rapports.
- **legal-advisor** : `confidentialite.html`, `conditions.html`, exigences du Play Store. Partir d'abord de la **loi sénégalaise n° 2008-12 sur les données personnelles (CDP)**, puis des pays où vivent les membres (Guinée, France/UE pour le RGPD…). Toujours un brouillon à faire relire, jamais un avis d'avocat.

## Agents « product-strategist » et « customer-support »

- `.claude/agents/product-strategist.md` et `.claude/agents/customer-support.md` (davila7/claude-code-templates, licence MIT, copiés tels quels le 14/11/2026). Ils lisent et rédigent (le premier cherche aussi sur le web) ; ils ne touchent ni au code ni à la base.
- **product-strategist** : positionnement de VillageLink, offres et prix (formule Village limitée à 50 membres, formule Diaspora), plan de lancement après le pilote Kansaghel. Cibles : bureaux d'associations de ressortissants (Sénégal, Guinée, diaspora), décision souvent prise en assemblée, paiement par Wave / Orange Money. **Aucun chiffre de marché ou de prix inventé** : écrire « à sourcer » ou demander à Alpha.
- **customer-support** : FAQ, guides de dépannage et réponses toutes prêtes à copier dans WhatsApp, en français très simple, pour des membres et trésoriers peu à l'aise avec le numérique. Vérifier dans `app.js` et ce fichier comment l'app marche avant d'écrire une réponse ; ne jamais promettre une fonction ou un délai. Suppression de compte, erreur d'argent, accès perdu ou soupçon de fraude : renvoyer vers Alpha (contact@villagelinkafrica.com). Aucun nom ni numéro de membre dans la FAQ.

## Agent « database-architect »

- `.claude/agents/database-architect.md` (davila7/claude-code-templates, licence MIT, copié tel quel le 14/11/2026) : à utiliser pour tout changement ou relecture de la base.
- **Les règles de ce fichier passent avant les siennes** (identifiants uuid, triggers `*_check` pour l'appartenance à l'association, nommage des migrations, ajout à `schema.sql`).
- Ses tests (« Prove it ») se font sur la **base de test** `phkiovzhlmozpdoiigpf`, jamais sur la vraie base `ncghmfwfnzgdddnqgnnl`. Il ne fait que proposer et tester ; la mise en ligne suit « Mettre en ligne un changement ».

## Points d'attention connus

- **Espaces parasites dans la base** : le code des fonctions stocké dans Supabase commence par des
  centaines d'espaces sur chaque ligne. Sans effet sur le fonctionnement, mais illisible : lire
  plutôt `supabase/schema.sql`, où il est ré-aligné.
- **Empreintes d'intégrité (SRI)** sur `supabase-js` (`index.html`) et `tesseract.js` (`TESS_SRI` dans `receipt.js`). Si une version change, recalculer : `curl -sL <url> | openssl dgst -sha384 -binary | openssl base64 -A`, et changer `SHELL` dans `sw.js`. Le moteur interne de Tesseract (worker, wasm, langue) reste chargé sans empreinte.
- `app.js` est long : faire des modifications ciblées, ne jamais le réécrire en entier.
