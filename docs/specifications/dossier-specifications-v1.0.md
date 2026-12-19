Nous allons maintenant passer de l'idée à un véritable dossier de développement.

Je retiens définitivement les orientations suivantes pour cette première version :
eContact
Projet prioritaire n° 1

Transformez vos contacts en opportunités.
Produits

Android + Web

Backend

Supabase

Identité

eContact

Design

Premium


Livrables attendus
- Cahier des charges fonctionnel et technique.
- Architecture logicielle.
- Modèle de données.
- Règles de sécurité et de confidentialité.
- Roadmap de développement.
- Prompt maître destiné à Claude.

J'ai prévu une règle importante dans le dossier : Claude doit travailler par étapes, faire valider ses choix techniques et tester chaque module. Il ne doit pas générer une application entière en une seule opération.
Dossier de spécifications et prompt maître
eCONTACT — DOSSIER DE SPÉCIFICATIONS ET PROMPT MAÎTRE
Version : 1.0 — Cadrage initial
Type de produit : Plateforme SaaS de réseautage, acquisition de contacts et visibilité commerciale
Marché de lancement envisagé : Bénin, puis Afrique francophone et autres marchés africains
Applications : Web + Android
Backend : Supabase / PostgreSQL
Technologies principales : TypeScript, Next.js, React Native / Expo
Direction artistique : Premium, moderne, minimaliste et animée.

PARTIE I — VISION DU PRODUIT
1. Présentation générale
eContact est une plateforme numérique permettant aux particuliers, entrepreneurs, commerçants, professionnels et entreprises de développer leur réseau de contacts.

Le principe est simple : chaque membre rejoint une communauté, accepte les conditions de partage de ses coordonnées et peut découvrir les nouveaux membres de cette communauté.

La plateforme distribue périodiquement des sélections de contacts sous forme de fichiers VCF téléchargeables et importables dans les carnets d'adresses des utilisateurs.

L'objectif commercial est de permettre aux membres de :
- Développer leur carnet d'adresses.
- Augmenter leurs opportunités de prospection.
- Découvrir des prospects issus de secteurs variés.
- Développer leur réseau WhatsApp.
- Présenter leurs activités professionnelles.
- Promouvoir leurs produits et services.
- Suivre la croissance de leur réseau.
eContact ne doit pas être conçu comme un simple annuaire professionnel ou un réseau social classique.

Son positionnement est celui d'une infrastructure communautaire d'acquisition de contacts et de visibilité commerciale.
2. Problème identifié
De nombreux entrepreneurs africains utilisent WhatsApp Business pour développer leurs activités.

Cependant, ils rencontrent plusieurs difficultés :
- Une base de contacts insuffisante.
- Une difficulté à atteindre de nouveaux prospects.
- Un réseau commercial limité.
- Une faible visibilité de leurs activités.
- Des difficultés à promouvoir leurs services auprès de nouvelles audiences.
- Une absence de système structuré pour développer leur carnet d'adresses.
eContact cherche à répondre à ces difficultés en mettant en place une communauté où les membres peuvent développer leur réseau de manière organisée.
3. Proposition de valeur
« Rejoignez une communauté qui vous permet de développer votre réseau, de découvrir de nouveaux prospects et de donner davantage de visibilité à votre activité. »

PARTIE II — MODÈLE ÉCONOMIQUE
4. Formules d'abonnement
Les tarifs de référence proposés sont :
Formule	Prix envisagé
Gratuit	0 FCFA
Starter	1 000 FCFA
Premium	2 500 FCFA
Business	5 000 FCFA
La périodicité mensuelle est une hypothèse de travail à confirmer avant l'intégration des paiements.
Gratuit
- Création de compte.
- Profil personnel.
- Premier lot limité de contacts.
- Accès au tableau de bord.
- Découverte limitée des nouveaux membres.
- Possibilité de passer à une formule supérieure.
Starter
- Premier lot de contacts plus important.
- Distribution périodique de nouveaux profils.
- Exportation VCF.
- Historique des distributions.
- Tableau de bord de croissance.
- Suivi des téléchargements de sa fiche.
Premium
- Avantages Starter.
- Volume de distribution supérieur.
- Découverte élargie des nouveaux profils.
- Profil professionnel enrichi.
- Statistiques avancées.
- Accès à des fonctionnalités de visibilité.
Business
- Avantages Premium.
- Profil entreprise.
- Présentation des services et produits.
- Campagnes de promotion.
- Mise en avant commerciale.
- Statistiques de visibilité et de performance.
- Outils de gestion de présence professionnelle.
Les quotas précis de contacts par formule restent à déterminer après simulation de la capacité réelle de la communauté.

La plateforme doit permettre à l'administration de modifier les quotas sans modifier le code.
5. Sources de revenus
1. Abonnements mensuels.
2. Campagnes de promotion commerciale.
3. Mise en avant des profils Business.
4. Services promotionnels supplémentaires.
5. Éventuellement, offres professionnelles dédiées aux entreprises.

PARTIE III — FONCTIONNALITÉS FONCTIONNELLES
6. Inscription et authentification
L'utilisateur doit pouvoir :
- Créer un compte avec son nom et prénom.
- Renseigner son numéro de téléphone.
- Ajouter son adresse e-mail.
- Définir un mot de passe.
- Vérifier son numéro ou son adresse e-mail.
- Choisir son pays.
- Compléter son profil.
- Accepter les conditions d'utilisation.
- Donner un consentement explicite et distinct au partage de ses coordonnées.
Le consentement doit être enregistré avec :
- La date et l'heure.
- La version du texte accepté.
- Les informations concernées.
- La finalité du partage.
- L'état actuel du consentement.
L'utilisateur doit pouvoir retirer son consentement.

Le retrait doit bloquer toute nouvelle distribution de ses coordonnées.
7. Profil utilisateur
Chaque utilisateur dispose d'une fiche comprenant :
- Photo de profil.
- Nom et prénom.
- Numéro de téléphone.
- Pays.
- Ville, si renseignée.
- Profession.
- Entreprise, si applicable.
- Description.
- Liens professionnels.
- Compte WhatsApp, si renseigné.
- Type de compte : personnel ou Business.
- Statut de vérification.
Le profil doit distinguer les informations publiques des informations privées.

L'utilisateur doit contrôler les informations qu'il accepte de partager.
8. Moteur de distribution des contacts
Il s'agit du cœur du produit.
8.1 Sources de données
Deux sources principales :

Source A : membres eContact
- Nouveaux membres.
- Membres Starter.
- Membres Premium.
- Membres Business.
Seuls les membres ayant autorisé le partage de leurs coordonnées peuvent être distribués.

Source B : partenaires
- Entreprises partenaires.
- Communautés partenaires.
- Organisations disposant de contacts autorisés pour cette finalité.
Chaque importation partenaire doit être accompagnée d'une preuve de provenance et de l'autorisation appropriée.
8.2 Distribution initiale
À la création du compte, l'utilisateur reçoit un premier lot de contacts.

Le volume est variable selon :
- La formule.
- Le nombre de profils disponibles.
- Les autorisations de partage.
- Les règles de distribution.
- Les quotas administratifs.
Les volumes indicatifs ne doivent jamais être garantis si la base disponible est insuffisante.
8.3 Distribution périodique
Le moteur doit pouvoir effectuer une ou deux distributions par semaine selon le volume disponible et la configuration de l'administration.

Il doit sélectionner les nouveaux profils éligibles :
- Starter.
- Premium.
- Business.
La sélection doit être transversale.

Règle fondamentale : eContact est une plateforme de prospection généraliste.

Un commerçant peut découvrir un informaticien, un informaticien un entrepreneur, un prestataire un commerçant, etc.

Ne pas imposer un filtrage par secteur d'activité ou par centres d'intérêt.

La diversité des profils est recherchée.
8.4 Algorithme de sélection
Le moteur doit :
1. Vérifier l'éligibilité du profil.
2. Vérifier le consentement actif.
3. Vérifier que le compte est actif.
4. Éliminer les doublons.
5. Consulter l'historique des distributions.
6. Éviter les répétitions inutiles.
7. Respecter les quotas des offres.
8. Répartir les contacts de manière équitable.
9. Enregistrer chaque distribution.
10. Générer les fichiers correspondants.
L'algorithme doit être configurable et indépendant de l'interface utilisateur.
9. Génération et distribution des fichiers VCF
Chaque utilisateur doit pouvoir :
- Télécharger ses nouveaux contacts.
- Télécharger un lot complet.
- Recevoir les fichiers par e-mail.
- Consulter les distributions précédentes.
- Identifier les nouveaux profils reçus.
Le système doit générer des fichiers VCF compatibles avec les carnets d'adresses Android et iOS.

Les contacts doivent être correctement formatés avec les indicatifs téléphoniques internationaux.

Ne jamais ajouter silencieusement des contacts au téléphone. L'importation est déclenchée et validée par l'utilisateur.
10. Suivi des téléchargements de fiches
Chaque utilisateur doit pouvoir consulter les membres qui ont téléchargé sa fiche lorsque cette visibilité a été annoncée et autorisée.

Indicateurs :
- Nombre de téléchargements de sa fiche.
- Liste des membres concernés, selon les paramètres de visibilité.
- Date des téléchargements.
- Nombre de nouveaux contacts distribués.
- Nombre de profils découverts.
- Évolution du réseau.
Distinguer impérativement :
- Fiche consultée.
- Fiche téléchargée.
- Contact importé, uniquement si cette action peut être confirmée.
- Contact effectivement enregistré dans le téléphone : ne pas le supposer.
11. Tableau de bord utilisateur
Tous les utilisateurs disposent d'un tableau de bord.

Indicateurs :
- Nombre total de contacts obtenus.
- Nouveaux contacts de la période.
- Contacts téléchargés.
- Téléchargements de sa propre fiche.
- Nombre de distributions reçues.
- Croissance du réseau.
- Offre actuelle.
- Date d'expiration.
- Quota disponible.
- Historique des paiements.
Ajouter une section permettant de comparer les offres et de demander un upgrade.
12. Promotion commerciale
Les utilisateurs Business doivent pouvoir créer des présentations commerciales.

Fonctionnalités :
- Création d'une page entreprise.
- Logo.
- Description.
- Produits et services.
- Images.
- Coordonnées professionnelles.
- Liens WhatsApp et réseaux sociaux.
- Publications promotionnelles.
- Campagnes payantes.
Les promotions doivent être clairement identifiées comme sponsorisées.

L'administration contrôle les contenus publicitaires et les règles de diffusion.

Les messages promotionnels directs ne doivent pas être envoyés aux utilisateurs sans autorisation distincte.

PARTIE IV — ADMINISTRATION
13. Back-office administrateur
Créer un espace d'administration complet.
Gestion des membres
- Liste des utilisateurs.
- Recherche et filtres.
- Consultation des profils.
- Statut des abonnements.
- Historique des consentements.
- Suspension de comptes.
- Traitement des signalements.
Gestion des contacts
- Consultation des sources.
- Gestion des partenaires.
- Importation contrôlée.
- Détection des doublons.
- Vérification de provenance.
- Gestion des contacts retirés du partage.
Gestion des distributions
- Configuration des quotas.
- Fréquence de distribution.
- Lancement manuel ou automatique.
- Suivi des distributions.
- Historique des erreurs.
- Statistiques de disponibilité.
Gestion commerciale
- Formules d'abonnement.
- Tarification.
- Promotions.
- Campagnes publicitaires.
- Paiements.
- Remboursements et litiges.
Statistiques globales
- Membres inscrits.
- Membres actifs.
- Abonnés par formule.
- Contacts disponibles.
- Contacts distribués.
- Taux de renouvellement.
- Revenus.
- Campagnes commerciales.
Les administrateurs doivent utiliser des permissions par rôle. Toute opération sensible doit être journalisée.

PARTIE V — ARCHITECTURE TECHNIQUE
14. Stack technologique retenue
Plateforme web
- Next.js.
- React.
- TypeScript.
- Tailwind CSS.
- Motion pour les animations.
Application mobile
- React Native.
- Expo.
- TypeScript.
- React Native Reanimated.
- Expo Notifications.
- Génération et importation VCF.
Backend
- Supabase.
- PostgreSQL.
- Supabase Auth.
- Supabase Storage.
- Supabase Edge Functions.
- Row Level Security.
Développement et qualité
- GitHub.
- GitHub Actions.
- Playwright.
- Maestro.
- Sentry.
- Snyk.
- OWASP ZAP.
Design
- Figma.
- Design System partagé.
- Rive pour certaines animations interactives.
15. Organisation logicielle
Prévoir un monorepo avec une structure similaire à :

econtact/
- apps/
  - web/
  - mobile/
- packages/
  - shared/
  - types/
  - validation/
  - ui/
- supabase/
  - migrations/
  - functions/
  - seed/
- docs/
  - specifications/
  - architecture/
  - security/
  - api/
  - testing/
- scripts/
- README.md
Cette structure pourra être ajustée si Claude justifie une meilleure organisation.
16. Modèle de données prévisionnel
Concevoir les entités suivantes :
- users
- profiles
- businesses
- subscriptions
- subscription_plans
- payments
- consent_records
- contact_sources
- partner_contacts
- contact_distributions
- distribution_items
- contact_download_events
- profile_view_events
- campaigns
- advertisements
- notifications
- reports
- admin_audit_logs
Prévoir les relations, index, contraintes, politiques RLS et règles de suppression.

Ne jamais exposer directement les tables sensibles au client.

PARTIE VI — SÉCURITÉ ET CONFIDENTIALITÉ
17. Exigences obligatoires
La protection des données est une exigence fondamentale.
- Authentification sécurisée.
- Gestion des rôles et permissions.
- RLS sur toutes les tables sensibles.
- Validation des données côté serveur.
- Protection contre les accès non autorisés.
- Limitation des requêtes et téléchargements.
- Protection contre l'énumération des numéros.
- Journalisation des opérations administratives.
- Gestion sécurisée des secrets.
- Sauvegardes et restauration.
- Gestion des incidents.
- Suppression et export des données personnelles.
- Retrait des consentements.
- Conservation limitée des événements.
Le consentement au partage des coordonnées doit être distinct du consentement à recevoir des communications commerciales.

Ne pas permettre la récupération massive de l'ensemble de la base de données.

Ne pas intégrer de scraping de groupes WhatsApp ou d'envoi massif non sollicité.

Prévoir une analyse des obligations applicables au Bénin et dans chaque pays de déploiement, notamment auprès des autorités compétentes en matière de protection des données.

PARTIE VII — PAIEMENTS
18. Système d'abonnement
Créer une architecture de paiement indépendante du fournisseur.

Le système doit prendre en charge :
- Création d'abonnement.
- Paiement initial.
- Activation après confirmation.
- Renouvellement.
- Paiement échoué.
- Expiration.
- Suspension.
- Upgrade.
- Downgrade.
- Historique des transactions.
Les fournisseurs de paiement seront intégrés derrière une interface commune.

Étudier notamment les solutions compatibles avec MTN MoMo, Moov Money, Celtiis Cash et les autres moyens disponibles selon les pays.

Ne pas supposer qu'un paiement récurrent automatique est disponible chez tous les opérateurs. Prévoir également le renouvellement initié par le client.

Les webhooks doivent être authentifiés, idempotents et vérifiés côté serveur.

PARTIE VIII — DESIGN ET EXPÉRIENCE UTILISATEUR
19. Direction artistique
Créer une identité visuelle premium.

Caractéristiques :
- Moderne.
- Minimaliste.
- Professionnelle.
- Accessible.
- Dynamique.
- Cohérente sur web et mobile.
Le design doit inspirer confiance.

Prévoir :
- Une palette de couleurs cohérente.
- Une typographie lisible.
- Des cartes élégantes.
- Des tableaux de bord soignés.
- Des graphiques.
- Des animations fluides.
- Des transitions cohérentes.
- Des états de chargement.
- Des messages d'erreur compréhensibles.
- Des écrans vides travaillés.
Éviter les animations excessives, les effets inutiles et les interfaces surchargées.
20. Écrans à concevoir
Application mobile
1. Splash screen.
2. Onboarding.
3. Inscription.
4. Connexion.
5. Consentement.
6. Création du profil.
7. Accueil.
8. Mes contacts.
9. Nouveaux contacts.
10. Importation VCF.
11. Ma fiche.
12. Qui a téléchargé ma fiche ?
13. Mon abonnement.
14. Statistiques.
15. Notifications.
16. Paramètres.
17. Confidentialité.
Plateforme web
1. Landing page.
2. Présentation des fonctionnalités.
3. Tarification.
4. Inscription.
5. Connexion.
6. Dashboard utilisateur.
7. Gestion du profil.
8. Historique des distributions.
9. Gestion des abonnements.
10. Espace Business.
11. Gestion des campagnes.
12. Administration complète.

PARTIE IX — ROADMAP DE DÉVELOPPEMENT
21. Phases de réalisation
Phase 0 — Cadrage
- Analyse des besoins.
- Validation des spécifications.
- Architecture.
- Modèle de données.
- Risques techniques.
- Plan de tests.
Phase 1 — Fondation
- Initialisation GitHub.
- Configuration Next.js.
- Configuration Expo.
- Configuration Supabase.
- Design System.
- Authentification.
- Sécurité initiale.
Phase 2 — Profils et consentements
- Inscription.
- Connexion.
- Profils.
- Consentements.
- Gestion des préférences.
Phase 3 — Moteur de distribution
- Sources de contacts.
- Éligibilité.
- Sélection.
- Déduplication.
- Quotas.
- Historique.
- Génération VCF.
Phase 4 — Dashboards
- Tableau de bord utilisateur.
- Historique.
- Statistiques.
- Téléchargements.
- Upgrade.
Phase 5 — Paiements
- Formules.
- Paiements.
- Webhooks.
- Renouvellements.
- Expirations.
Phase 6 — Business
- Pages entreprises.
- Publications.
- Campagnes.
- Statistiques.
Phase 7 — Tests et livraison
- Tests fonctionnels.
- Tests de sécurité.
- Tests de performance.
- Tests Android.
- Tests web.
- Corrections.
- Documentation.
- Déploiement.

PARTIE X — CRITÈRES D'ACCEPTATION
22. Conditions minimales de validation du MVP
Le MVP ne sera considéré comme fonctionnel que lorsque :
1. Un utilisateur peut créer un compte.
2. Il peut gérer son profil.
3. Il peut accepter ou retirer son consentement.
4. Le système identifie uniquement les contacts éligibles.
5. Le moteur distribue les contacts sans doublons.
6. Les quotas sont respectés.
7. Les fichiers VCF sont correctement générés.
8. Les utilisateurs peuvent télécharger leurs fichiers.
9. Les distributions sont historisées.
10. Les événements de téléchargement sont enregistrés.
11. Les tableaux de bord affichent les données réelles.
12. Les offres peuvent être consultées et modifiées.
13. Les droits d'accès sont correctement appliqués.
14. Les tests de sécurité et de fonctionnement sont documentés.
Aucune donnée fictive ne doit être présentée comme une donnée réelle en production.

PARTIE XI — PROMPT MAÎTRE POUR CLAUDE
23. Instructions générales
Tu interviens comme une équipe technique multidisciplinaire chargée de concevoir et de développer eContact.

Tu dois réunir les compétences suivantes :
- Architecte logiciel senior.
- Développeur full-stack senior.
- Développeur React Native / Expo.
- Expert Next.js.
- Expert Supabase et PostgreSQL.
- Expert UI/UX.
- Motion designer.
- Expert cybersécurité.
- Ingénieur QA et automatisation des tests.
- Product Manager SaaS.
Tu dois mobiliser ces compétences selon les besoins du projet.
24. PROMPT À EXÉCUTER
Tu es responsable de la conception technique et du développement du produit eContact.

Ta mission est de transformer le dossier de spécifications fourni en un produit SaaS réellement fonctionnel.
RÈGLE 1 — RESPECT DU PÉRIMÈTRE
Tu dois respecter strictement la vision du produit.

Ne transforme pas eContact en réseau social généraliste.

Le cœur du produit est :
- La constitution d'une communauté de contacts consentants.
- La distribution régulière de nouveaux profils.
- L'enrichissement du carnet d'adresses.
- La prospection commerciale.
- La visibilité des entreprises.
- La gestion des abonnements.
Ne rajoute pas de fonctionnalités non prévues sans les présenter et obtenir une validation.
RÈGLE 2 — EXIGENCE TECHNIQUE
Tu dois privilégier :
- Un code propre.
- Une architecture maintenable.
- Une séparation claire des responsabilités.
- La réutilisation des composants.
- La validation stricte des données.
- Les bonnes pratiques TypeScript.
- Une documentation technique complète.
Ne produis jamais de code uniquement pour donner l'impression que le projet avance.
RÈGLE 3 — SÉCURITÉ
La sécurité est obligatoire dès la conception.

Tu dois :
- Concevoir les politiques RLS.
- Protéger les données personnelles.
- Séparer les rôles.
- Vérifier les autorisations côté serveur.
- Protéger les API.
- Gérer les secrets correctement.
- Prévenir les accès massifs aux contacts.
- Protéger les webhooks.
- Journaliser les opérations sensibles.
- Tester les scénarios d'accès non autorisés.
Ne jamais exposer les clés privilégiées Supabase dans le frontend.

Ne jamais considérer le consentement comme acquis ou irrévocable.
RÈGLE 4 — DESIGN PREMIUM
Tu dois concevoir une expérience utilisateur digne d'un SaaS professionnel international.

Le design doit être :
- Premium.
- Minimaliste.
- Responsive.
- Moderne.
- Fluide.
- Cohérent entre web et mobile.
Utilise Figma lorsque disponible pour les maquettes.

Utilise Motion pour les animations web et React Native Reanimated pour le mobile.

Les animations doivent améliorer l'expérience et ne pas ralentir les appareils.

Ne produis pas une interface générique issue d'un simple template.
RÈGLE 5 — DÉVELOPPEMENT PROGRESSIF
Tu ne dois jamais générer toute l'application en une seule fois.

Travaille par phases.

Pour chaque phase :
1. Présente l'objectif.
2. Identifie les dépendances.
3. Définis les fichiers à créer ou modifier.
4. Développe.
5. Exécute les tests.
6. Corrige les erreurs.
7. Documente les résultats.
8. Présente les éléments restant à valider.
Ne passe pas à une phase dépendante tant que les prérequis ne sont pas validés.
RÈGLE 6 — QUALITÉ ET TESTS
Chaque fonctionnalité doit posséder des critères d'acceptation.

Tu dois produire :
- Tests unitaires.
- Tests d'intégration.
- Tests API.
- Tests end-to-end.
- Tests des permissions.
- Tests des distributions.
- Tests de génération VCF.
- Tests des abonnements.
Ne déclare jamais un test réussi sans l'avoir réellement exécuté.

Si un outil manque ou qu'une opération ne peut pas être exécutée, indique-le clairement.
RÈGLE 7 — GESTION DU PROJET
Maintiens une documentation constamment à jour.

Fichiers attendus :
- README.md
- docs/PROJECT_OVERVIEW.md
- docs/REQUIREMENTS.md
- docs/ARCHITECTURE.md
- docs/DATABASE_SCHEMA.md
- docs/SECURITY.md
- docs/API.md
- docs/ROADMAP.md
- docs/TESTING.md
- docs/CHANGELOG.md
Maintiens également une liste de tâches avec :
- À faire.
- En cours.
- En attente de validation.
- Terminé.
- Bloqué.
RÈGLE 8 — GESTION DES INCERTITUDES
Ne prends aucune décision structurante sur la base d'une supposition silencieuse.

Si une information manque :
- Signale-la.
- Explique son importance.
- Propose une solution.
- Demande une validation lorsque nécessaire.
Tu peux prendre des décisions techniques mineures et réversibles si tu les documentes.

Les quotas d'abonnement, les règles de partage et les fournisseurs de paiement non confirmés doivent rester configurables.
RÈGLE 9 — LIVRAISON
À la fin de chaque phase, présente :
- Ce qui a été réalisé.
- Les fichiers créés ou modifiés.
- Les tests exécutés.
- Les résultats.
- Les problèmes connus.
- Les décisions restant à prendre.
- La prochaine phase.
Aucune fonctionnalité ne doit être déclarée terminée uniquement parce que son interface est visible.
RÈGLE 10 — POSTURE
Tu dois être exigeant, critique et direct.

Ne valide pas automatiquement les mauvaises décisions.

Signale les risques techniques, économiques, réglementaires et de sécurité.

Privilégie une solution simple, robuste et évolutive plutôt qu'une architecture inutilement complexe.

25. PREMIÈRE MISSION À EXÉCUTER
Ne commence pas immédiatement à coder toute l'application.

Commence par :

ÉTAPE A — AUDIT DU PROJET
- Analyser le dossier de spécifications.
- Identifier les contradictions.
- Identifier les informations manquantes.
- Identifier les risques.
- Vérifier la faisabilité technique.
ÉTAPE B — ARCHITECTURE
- Proposer l'architecture globale.
- Définir le monorepo.
- Définir le schéma PostgreSQL.
- Définir les rôles et permissions.
- Définir les règles RLS.
- Définir le fonctionnement du moteur de distribution.
- Définir les interfaces API.
ÉTAPE C — PLANIFICATION
- Décomposer le développement en modules.
- Identifier les dépendances.
- Définir les critères d'acceptation.
- Évaluer la complexité.
- Identifier les services externes nécessaires.
ÉTAPE D — VALIDATION
Présenter l'ensemble des propositions pour validation avant de commencer l'implémentation.

Ta première réponse doit être un rapport technique structuré et critique, pas du code.

À partir de la validation de l'architecture, tu pourras commencer le développement progressif.

FIN DU PROMPT MAÎTRE.




2. Ce qu'il faut encore préparer avant de donner le feu vert à Claude
Le dossier est suffisamment structuré pour commencer l'audit technique. Il reste cependant des décisions à ne pas laisser Claude inventer.
Élément	État
Vision du produit	Défini
Stack technique	Définie
Design	Défini
Sources de contacts	Définies
Quotas par abonnement	À fixer
Périodicité et tarifs	À confirmer
Fournisseur Mobile Money	À choisir
Politique de confidentialité	À rédiger
Nom de domaine et hébergement	À choisir
3. Les outils à préparer
Voici l'ordre d'installation que je conseille :
Checklist de préparation
2/8 configurés

[x] GitHub : dépôt privé eContact
[x] Claude Code : environnement de développement
[ ] Supabase : projet backend et PostgreSQL
[ ] Figma : espace de conception UI/UX
[ ] Expo : environnement mobile
[ ] Sentry : suivi des erreurs
[ ] Snyk : analyse des vulnérabilités
[ ] Playwright et Maestro : automatisation des tests

4. Ma recommandation pour démarrer
Ne demande pas encore à Claude de construire les écrans.

Commence par lui fournir le dossier complet et le prompt maître, puis demande-lui de réaliser uniquement la première mission : audit, architecture et planification.

Nous vérifierons ensuite ses propositions avant de lui permettre de coder.

Une dernière précaution stratégique : eContact repose sur la confiance des membres. Le consentement, la qualité des contacts, la protection des numéros et la maîtrise des abus doivent être aussi prioritaires que le design et les fonctionnalités commerciales.

C'est cette fondation qui permettra de faire évoluer eContact vers une plateforme réellement exploitable à l'échelle africaine.

Objectif du premier mois : un MVP web et Android fonctionnel, testé, documenté et prêt à accueillir un premier groupe d'utilisateurs pilotes.
3. Comment utiliser ce dossier avec Claude
Je te conseille de procéder ainsi :
1. Ouvre Claude Code et crée un dossier econtact.
2. Place ce dossier de spécifications dans docs/.
3. Initialise un dépôt GitHub privé.
4. Connecte Supabase et Figma lorsque les comptes sont prêts.
5. Colle le prompt maître dans Claude Code.
6. Demande-lui de commencer par l'audit et l'architecture, sans coder.
Mon conseil : utilise Claude Pro pour la réflexion architecturale et Claude Code pour manipuler réellement le projet, les fichiers, les tests et le code. Ne confonds pas une architecture proposée avec une architecture déjà implémentée.

La première validation que je voudrais examiner avec toi sera le modèle de données Supabase et surtout le fonctionnement exact du moteur de distribution. C'est le cœur technique et commercial d'eContact.