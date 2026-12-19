# eContact — Rapport technique de Phase 0 (audit, architecture, planification)

Version 1.0 — 19/12/2026 · Statut : **soumis à validation, aucun code écrit.**
Réponse à la « Première mission » du prompt maître (§25), étapes A à D.

> Note de transparence : avant ce rapport, un prototype exploratoire a été produit hors procédure, par erreur. Il n'est **pas** dans ce dépôt et ne sera repris qu'après validation de ce rapport, module par module. Il a quand même servi à vérifier la faisabilité de trois points cités ici : le moteur de distribution en SQL, le RLS sous les rôles Supabase et le format VCF.

---

## A. Audit du projet

### A.1 Verdict
Le dossier est solide sur la vision, la stack et les exigences de sécurité. Il est réalisable avec Supabase, Next.js et Expo. **Trois points mettent pourtant le produit en danger dès le lancement** s'ils ne sont pas tranchés :

1. **Numéro non vérifié = distribution sans consentement.** Une personne peut s'inscrire avec le numéro d'un tiers. Ce tiers serait alors distribué à toute la communauté, sur la base d'un consentement qui n'est pas le sien. → *Proposition P1 : aucun profil n'est distribuable tant que son numéro n'est pas vérifié.*
2. **Exposition illimitée des premiers membres.** Avec une distribution transversale sans plafond, chaque membre inscrit tôt finit dans le carnet de *tous* les abonnés suivants. Il est alors sollicité sans fin sur WhatsApp, retire son consentement et la base se vide. → *P2 : plafond d'expositions par fiche et par semaine, réglable par l'admin.*
3. **Contacts partenaires (Source B).** Prouver que des tiers ont consenti, pour cette finalité précise, à être envoyés à des inconnus est très difficile. Le risque devant l'APDP est maximal. → *P3 : source B développée mais désactivée par défaut ; approbation impossible sans preuve de provenance et sans référence d'autorisation.*

### A.2 Contradictions et ambiguïtés
| # | Constat | Proposition |
|---|---|---|
| C1 | « Qui a téléchargé ma fiche ? » révèle l'identité de celui qui télécharge, alors qu'il n'a pas forcément accepté d'être révélé. | Compteur toujours visible. Le nom n'est affiché que si le téléchargeur l'a autorisé (désactivé par défaut). |
| C2 | « Contact importé, uniquement si confirmable » : sur le web, l'import d'un VCF n'est jamais confirmable. | Web : on enregistre seulement « téléchargé ». Android : import par l'application après confirmation explicite → « import confirmé ». On ne prétend jamais savoir qu'un contact est « enregistré dans le téléphone ». |
| C3 | Formule Gratuite qui reçoit un premier lot : un membre peut prendre le lot puis retirer son consentement. | Règle de **réciprocité** configurable : pour recevoir des contacts, il faut être soi-même distribuable. Activée par défaut ? → *à valider.* |
| C4 | « Recevoir les fichiers par e-mail » : une pièce jointe fait sortir les données de la plateforme, sans contrôle ni retrait possible. | L'e-mail contient un **lien** vers le téléchargement authentifié, pas de pièce jointe. |
| C5 | Source A : « nouveaux membres » d'un côté, « Starter/Premium/Business » de l'autre. On ne sait pas si les membres gratuits consentants sont distribués. | Paramètre « formules dont les fiches sont distribuées » (par défaut : toutes). *À trancher commercialement.* |
| C6 | « Ne pas filtrer par secteur » face à « découverte élargie » (Premium). | « Élargie » = un **volume** plus grand, jamais un ciblage. Aucun filtre sectoriel dans le moteur. |
| C7 | « Une ou deux distributions par semaine » écrit comme une règle globale, alors que les formules diffèrent. | Cadence définie **par formule** (`lots par semaine`), appliquée à chaque destinataire. |
| C8 | Objectif : MVP web et Android complet en un mois, avec Business, campagnes et admin. | Irréaliste à qualité égale. Réaliste en un mois : Phases 0 à 5 et un Business minimal (page entreprise). Les campagnes viennent ensuite (voir §C). |

### A.3 Informations manquantes
| Information | Pourquoi c'est important | Proposition en attendant |
|---|---|---|
| Quotas par formule | Ils déterminent la promesse commerciale et l'épuisement de la base | Valeurs de simulation, modifiables par l'admin sans code |
| Périodicité des tarifs | Calcul des échéances | 30 jours (hypothèse du dossier) |
| Fournisseur Mobile Money | Intégration des paiements | Paiement « manuel » confirmé par l'admin pour le pilote, plus une interface commune |
| Fournisseur SMS / OTP | Vérification des numéros (P1) | Vérification manuelle par l'admin, journalisée, pour le pilote |
| Fournisseur d'e-mails transactionnels | Confirmation de compte, notifications | E-mail intégré de Supabase en développement uniquement |
| Région d'hébergement | Transfert de données hors du Bénin | **Bloquant pour la production**, à décider avec l'avis de l'APDP |
| CGU et politique de confidentialité | Obligation légale avant ouverture | Brouillons techniques à faire valider par un juriste |
| Durées de conservation | Obligation légale, purge automatique | Événements : 12 mois ; journaux d'audit et paiements : 5 ans |
| Âge minimum | Validité du contrat | 18 ans |
| Nom de domaine, éditeur légal | Mentions légales, liens d'e-mail | — |

### A.4 Risques
**Réglementaires (les plus élevés)**
- Bénin — Code du numérique (loi 2017-20, Livre V, modifiée par la loi 2020-35), Autorité de protection des données personnelles (APDP). Le principe directeur est le consentement préalable. Il faut prévoir la déclaration ou l'autorisation du traitement, l'information des personnes, une éventuelle analyse d'impact et la désignation d'un délégué. **À faire valider par un juriste avant toute ouverture.**
- Transfert hors du Bénin : Supabase n'héberge pas en Afrique de l'Ouest.
- WhatsApp : ajouter massivement des contacts puis envoyer des messages non sollicités entraîne le bannissement de comptes WhatsApp Business. Il faut un guide de bonnes pratiques pour les membres et une clause dans les CGU.

**Sécurité**
- Énumération des numéros : aucune recherche par numéro partiel, messages d'inscription génériques.
- Extraction massive : quotas, plafond d'exposition, limitation de débit des téléchargements, une seule « porte » de sortie des numéros.
- Usurpation : vérification du téléphone, signalements, suspension automatique au-delà d'un seuil.
- Escalade de privilèges : l'utilisateur ne peut pas modifier son statut, sa vérification ou son type de compte (droits par colonne).

**Économiques**
- Démarrage à froid : avec 50 membres, la promesse « des nouveaux contacts chaque semaine » ne tient pas. Les volumes affichés sont des **plafonds**, jamais une garantie, et l'admin dispose d'un écran « capacité : offre contre demande ».
- Des quotas trop généreux épuisent le vivier en quelques semaines.
- Le Mobile Money n'offre en général pas de prélèvement récurrent : le renouvellement doit être initié par le client.

**Techniques**
- Coût du SMS pour l'OTP.
- Performance du moteur au-delà d'environ 30 000 membres : il faudra alors des compteurs matérialisés (le chemin est prévu).

### A.5 Faisabilité technique
| Exigence | Faisable | Remarque |
|---|---|---|
| VCF compatibles Android et iOS | Oui | vCard 3.0, fins de ligne CRLF, échappement, repli des lignes à 75 octets, numéros E.164 |
| Import Android sans ajout silencieux | Oui | `expo-contacts` après écran de confirmation, ou partage du `.vcf` vers l'application Contacts |
| Moteur configurable et indépendant de l'UI | Oui | Fonctions SQL transactionnelles, paramètres en base |
| RLS sur toutes les tables sensibles | Oui | Testable automatiquement en reproduisant les rôles Supabase |
| MTN MoMo, Moov Money, Celtiis Cash | Oui, via un agrégateur | Choix à faire (FedaPay, KKiaPay ou autre) |
| Notifications push | Oui | Expo Notifications, nécessite un projet EAS et FCM |
| Numéros béninois | Oui | Plan à 10 chiffres (préfixe 01) depuis le 30/11/2024. Conversion des anciens mobiles à 8 chiffres ; anciens fixes refusés pour ne pas deviner |

---

## B. Architecture proposée

### B.1 Vue d'ensemble
```
 Web Next.js (SSR)          Android Expo (React Native)
        │  clé publique + session utilisateur  │
        ▼                                      ▼
 ┌──────────────────────────── Supabase ───────────────────────────┐
 │ Auth (e-mail, OTP téléphone)   API PostgREST (RPC + tables RLS) │
 │ PostgreSQL : schéma public (tables RLS, fonctions-API)          │
 │              schéma private (moteur, limites, webhooks)         │
 │ Edge Functions : webhook paiement (signé), tâches planifiées    │
 └─────────────────────────────────────────────────────────────────┘
        ▲ webhooks signés                ▲ Supabase Cron
 Agrégateur Mobile Money           distribution, expirations, purge
```
**Principes**
1. La base de données est la frontière de sécurité. Les clients n'ont que la clé publique ; toute règle sensible s'exécute dans PostgreSQL.
2. Les numéros ne sortent que par **une seule fonction**. Elle vérifie la propriété du lot, revérifie le consentement, limite le débit et journalise.
3. Le moteur est indépendant de l'interface, et paramétré par des tables (formules, règles).
4. Les paiements sont indépendants du fournisseur : adaptateur par fournisseur, puis traitement idempotent en base.

### B.2 Monorepo
```
econtact/
  apps/web          Next.js : site public, espace membre, back-office
  apps/mobile       Expo : Android d'abord
  packages/shared   téléphone E.164, VCF, schémas de validation, types, jetons de design
  supabase/         migrations, Edge Functions, tests base, seed
  docs/             documentation (Règle 7)
```
Écart proposé au dossier : **un seul paquet `shared`** au lieu de `shared`, `types`, `validation` et `ui`. Au démarrage, quatre paquets ajoutent de la configuration sans bénéfice ; on les scindera si le volume le justifie. *À valider.*

### B.3 Schéma PostgreSQL
Détail colonne par colonne : `docs/DATABASE_SCHEMA.md`. Les 18 entités du dossier sont reprises, avec quatre ajouts :

| Entité | Rôle | Ajout ? |
|---|---|---|
| `profiles` | Fiche (1-1 avec les utilisateurs Auth), choix de partage par champ, statut, vérification | |
| `consent_texts` | Textes versionnés : finalité, données concernées | **ajout** (nécessaire pour enregistrer « la version du texte accepté ») |
| `consent_records` | Registre en ajout seul : date, version, finalité, données, source, état | |
| `subscription_plans` | Formules et **quotas modifiables sans code** | |
| `subscriptions`, `payments` | Abonnements et paiements, indépendants du fournisseur | |
| `payment_webhook_events` | Idempotence des webhooks | **ajout** |
| `contact_sources`, `partner_contacts` | Source B, désactivée par défaut | |
| `distribution_runs` | Exécutions du moteur : statistiques, erreurs | **ajout** (« historique des erreurs ») |
| `contact_distributions`, `distribution_items` | Lots reçus et leur contenu ; unicité destinataire-numéro | |
| `contact_download_events`, `profile_view_events` | Téléchargé, import confirmé, consulté | |
| `campaigns`, `advertisements`, `businesses` | Espace Business. Annonce toujours « sponsorisée » | |
| `notifications`, `reports` | | |
| `user_roles`, `role_permissions` | Rôles admin → permissions | **ajout** (« permissions par rôle ») |
| `admin_audit_logs` | Journal en ajout seul | |
| `app_settings` | Règles globales du moteur, rétention, moyens de paiement | |

La table « users » du dossier correspond à la table d'authentification de Supabase. On ne la duplique pas.

**Règles de suppression** : supprimer un compte efface le profil, les consentements, les lots, les événements et les notifications. Les paiements sont conservés mais **anonymisés** (obligation comptable).

### B.4 Rôles et permissions
| Rôle | Permissions |
|---|---|
| `super_admin` | toutes, plus la gestion des rôles |
| `admin` | membres, contacts, distribution, commerce, paiements, signalements, paramètres, audit |
| `moderator` | lecture des membres, signalements, commerce (relecture des campagnes) |
| `support` | lecture des membres (numéros masqués) |
| `finance` | lecture des membres, paiements, commerce |

Chaque fonction d'administration vérifie elle-même sa permission en base et écrit dans le journal. La simple **consultation** d'une fiche membre est aussi journalisée.

### B.5 Règles RLS
| Table | Lecture | Écriture |
|---|---|---|
| `profiles` | sa propre ligne ; admin `members.read` | sa ligne, **colonnes autorisées seulement** (jamais : numéro, vérification, statut, type de compte, suspension) |
| `consent_records` | les siens | uniquement via la fonction de consentement (ajout seul) |
| `distribution_items`, événements | **aucune lecture directe** | moteur uniquement |
| `contact_distributions` | ses lots (sans numéros) | moteur uniquement |
| `subscriptions`, `payments` | les siens ; admin finance | serveur uniquement |
| `subscription_plans`, `consent_texts` | public | admin via fonction |
| `businesses`, offres | pages publiées ; propriétaire | propriétaire abonné Business |
| `campaigns`, annonces | propriétaire ; annonces diffusées | propriétaire tant que la campagne n'est pas validée ; validation par l'admin |
| tables d'administration et de paramètres | aucune lecture directe | fonctions admin |

Les droits accordés par défaut par Supabase sont **révoqués** sur toutes les tables, puis réaccordés au strict nécessaire. Ces révocations seront vérifiées par des tests automatisés.

### B.6 Moteur de distribution
**Vivier** : une fiche est distribuable si le compte est actif, l'onboarding terminé, le **numéro vérifié**, le **consentement de partage actif**, le partage non suspendu, et si la formule du membre figure parmi les formules distribuées. Les contacts partenaires s'y ajoutent seulement si la source est activée et approuvée ; ils sont dédoublonnés contre les membres.

**Destinataires** : compte actif et onboardé ; s'il y a réciprocité, être soi-même distribuable ; formule avec un quota par lot et une cadence non nuls.

**Déroulement d'une exécution** (dans l'ordre) :
1. Prise d'un verrou global : une seule exécution à la fois.
2. Pour chaque destinataire éligible, trié par priorité de formule puis au hasard :
   1. vérifier la cadence : au plus *N* lots sur 7 jours glissants, espacés d'au moins 7 jours ÷ *N* (avec 12 h de tolérance) ;
   2. retirer du vivier : soi-même, les contacts déjà reçus (unicité garantie en base), les contacts qu'on a signalés, et les fiches qui ont atteint leur plafond d'exposition de la semaine ;
   3. ordonner : membres avant partenaires, puis les moins exposés d'abord (équité), puis au hasard. **Aucun filtre sectoriel** ;
   4. prendre au plus le quota de la formule ; enregistrer le lot et son contenu ; notifier.
3. Historiser l'exécution : membres servis, membres sans nouveau contact disponible, contacts distribués, erreurs par destinataire.

**Lot initial** : déclenché par le membre en fin d'onboarding, une seule fois. Taille = lot initial de sa formule, dans la limite du disponible. Il n'est jamais promis au-delà.

**Téléchargement** : le fichier VCF est généré **à la demande** à partir des données actuelles. Un membre qui a retiré son consentement disparaît donc aussi des re-téléchargements.

**Paramètres modifiables par l'admin** : quotas et cadence par formule, réciprocité, plafond d'exposition, formules distribuées, activation des partenaires, seuil de suspension sur signalements, limite de téléchargements par heure.

### B.7 Interfaces API
Fonctions appelables par les applications (détail : `docs/API.md`) :
- **Membre** : enregistrer un consentement, lire ses consentements, terminer l'onboarding, demander le lot initial, tableau de bord, historique des lots, aperçu d'un lot sans numéros, **télécharger les contacts** (seule sortie des numéros), confirmer un import, voir l'audience de sa fiche, signaler, créer une intention de paiement, exporter ses données, supprimer son compte.
- **Admin** : membres (liste à numéros masqués, fiche, statut, vérification manuelle, suspension du partage), signalements, formules, paramètres, lancer une distribution, capacité, paiements manuels et remboursements, sources partenaires, campagnes, rôles, statistiques globales.
- **Serveur seulement** : traitement des webhooks de paiement, distribution planifiée, maintenance des abonnements, purge de rétention.
- **HTTP** : téléchargement VCF (web), export des données, retour de confirmation d'e-mail, webhook paiement signé (HMAC, horodatage anti-rejeu, idempotent, contrôle du montant), déclencheur des tâches planifiées (secret partagé).

---

## C. Planification

### C.1 Modules, dépendances, complexité
| # | Module | Dépend de | Complexité | Estimation |
|---|---|---|---|---|
| M1 | Fondation : monorepo, CI, projet Supabase de staging, design system | Validation de ce rapport, comptes | M | 2 j |
| M2 | Schéma de base, RLS, rôles, journal d'audit, banc de test RLS | M1 | L | 3 j |
| M3 | Inscription, connexion, profil, consentements (web) | M2 | M | 3 j |
| M4 | Bibliothèque téléphone et VCF | M1 | S | 1 j |
| M5 | Moteur de distribution, lot initial, téléchargement | M2, M4 | L | 4 j |
| M6 | Tableaux de bord membre et audience | M5 | M | 2 j |
| M7 | Back-office admin | M2, M5 | L | 3 j |
| M8 | Paiements (interface commune, manuel, webhook, cycle de vie) | M2 + **choix du fournisseur** | L | 3 j + intégration |
| M9 | Android : parcours membre et import | M3, M5 | L | 5 j |
| M10 | Business : page entreprise, offres | M8 | M | 2 j |
| M11 | Campagnes sponsorisées | M10 | M | 3 j (après le premier mois) |
| M12 | Tests E2E (Playwright, Maestro), sécurité, performance, déploiement | tous | L | 4 j |

**Chemin critique** : M1 → M2 → M5 → M7 / M9 → M12, soit environ 25 jours ouvrés pour M1 à M10 et M12. Cela tient en un mois **si** les décisions de §D arrivent dans la première semaine.

### C.2 Critères d'acceptation par module (extraits)
- **M2** : pour chaque table sensible, des tests prouvent qu'un membre ne lit que ses données, que les rôles API ne peuvent pas lire les tables internes, et qu'un membre ne peut pas modifier son statut ni sa vérification.
- **M3** : un consentement est enregistré avec date, version, finalité, données et source ; le retrait est possible ; le registre refuse toute modification ; le partage et les communications commerciales sont deux consentements distincts.
- **M5** : des tests prouvent l'absence de doublons sur plusieurs exécutions, le respect des quotas et de la cadence par formule, le plafond d'exposition, l'exclusion immédiate après un retrait de consentement, et qu'aucun numéro non vérifié n'est distribué.
- **M4** : les VCF générés s'importent sur un Android et un iPhone réels, accents compris.
- **M7** : toute action admin sensible apparaît dans le journal ; un rôle `support` ne peut rien modifier.
- **M8** : un webhook mal signé est refusé ; un webhook rejoué n'a aucun effet ; un montant différent du montant attendu fait échouer le paiement ; upgrade immédiat, downgrade en fin de période.
- **M9** : aucun contact n'est ajouté sans confirmation ; l'import confirmé est remonté ; la session est stockée chiffrée.
- **MVP** : les 14 critères du §22 du dossier, chacun relié à au moins un test exécuté.

### C.3 Services externes nécessaires
| Service | Usage | État |
|---|---|---|
| GitHub (dépôt privé) | Code, CI | Compte prêt ; **dépôt à créer** |
| Supabase | Base, Auth, Edge Functions | Compte prêt ; **projet à créer après le choix de la région** |
| Figma | Maquettes, design system | Compte prêt (équipe Starter) |
| Expo / EAS | Builds Android, notifications push | À créer |
| Fournisseur SMS/OTP | Vérification des numéros | À choisir |
| Agrégateur Mobile Money | Paiements | À choisir |
| E-mail transactionnel | Confirmations, notifications | À choisir |
| Sentry | Suivi des erreurs | À créer |
| Snyk, OWASP ZAP | Analyses de sécurité | Phase 7 |
| Hébergement web (Vercel ou autre) + domaine | Site | À choisir |

---

## D. Validation demandée

Merci de répondre point par point. Sans réponse, la proposition indiquée sera retenue **uniquement si elle est réversible**.

**Décisions de sécurité (je recommande « oui »)**
1. P1 — Numéro vérifié obligatoire avant toute distribution ?
2. P2 — Plafond d'exposition par fiche et par semaine (valeur de départ : 50) ?
3. P3 — Source partenaires désactivée au lancement ?

**Décisions produit**

4. C1 — Nom du téléchargeur visible seulement s'il l'autorise ?
5. C3 — Réciprocité obligatoire pour recevoir des contacts ?
6. C5 — Les fiches des membres Gratuit sont-elles distribuées ?
7. Quotas de départ par formule (lot initial / contacts par lot / lots par semaine) :
   Gratuit 20/0/0 · Starter 50/30/1 · Premium 100/60/2 · Business 150/100/2 ?
8. Tarifs mensuels (période de 30 jours) confirmés ?
9. Âge minimum de 18 ans ?

**Décisions techniques**

10. Un seul paquet partagé au lieu de quatre (B.2) ?
11. Moteur de distribution dans la base (fonctions SQL) plutôt que dans une Edge Function ?
12. Pilote : vérification manuelle des numéros et paiements confirmés à la main par l'admin, en attendant les fournisseurs ?
13. Report des campagnes sponsorisées (M11) après le premier mois ?

**Décisions bloquantes, hors technique**

14. Région d'hébergement Supabase (après consultation APDP / juriste).
15. Fournisseur SMS, agrégateur Mobile Money, fournisseur d'e-mails.
16. Nom de domaine et entité légale éditrice.

**Prochaine étape après validation** : Phase 1 (M1). Création du projet Supabase de staging, initialisation du monorepo et de la CI, design system dans Figma. Un compte rendu au format de la Règle 9 suivra à la fin de la phase.
