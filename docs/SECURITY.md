# Sécurité et confidentialité — exigences et plan

Statut : **plan, rien d'implémenté**. Analyse : `RAPPORT_PHASE0.md` §A.4 ; règles RLS : §B.5.

| Exigence du dossier (§17) | Mesure prévue | Test prévu |
|---|---|---|
| Authentification sécurisée | Supabase Auth, confirmation d'e-mail, mots de passe compromis refusés, CAPTCHA à l'inscription, MFA pour les comptes admin | E2E |
| Rôles et permissions | Rôles → permissions, vérification dans chaque fonction admin | Tests base par rôle |
| RLS sur tables sensibles | Toutes les tables, droits par défaut révoqués, droits par colonne sur le profil | Tests RLS automatisés sous les rôles Supabase |
| Validation serveur | Schémas partagés côté serveur, plus contraintes en base | Unitaires et base |
| Limitation des requêtes et téléchargements | Limite par heure et par membre ; quotas ; plafond d'exposition | Tests base |
| Anti-énumération des numéros | Pas de recherche partielle ; messages génériques ; signalement limité aux mises en relation | Tests base |
| Journalisation admin | Journal en ajout seul, consultation d'une fiche comprise | Tests base |
| Secrets | Clé service_role uniquement dans les Edge Functions ; `.env` ignoré par Git | Revue, Snyk |
| Sauvegardes et restauration | PITR Supabase, test de restauration trimestriel | Procédure |
| Incidents | Procédure : coupure de la distribution, analyse du journal, notification APDP | — |
| Export et suppression | Fonctions dédiées ; paiements anonymisés | Tests base |
| Retrait du consentement | Effet immédiat sur les distributions et les re-téléchargements | Tests base |
| Conservation limitée | Purge planifiée (12 mois pour les événements) | Test |
| Webhooks | Signature, horodatage anti-rejeu, idempotence, contrôle du montant | Unitaires et base |
| Pas de scraping WhatsApp ni d'envoi massif | Aucune fonctionnalité de ce type | — |
| Obligations Bénin / APDP | Analyse par un juriste, déclaration, avis sur le transfert | Hors technique |
