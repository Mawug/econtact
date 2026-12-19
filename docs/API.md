# Interfaces API — proposition (Phase 0, non implémenté)

Principe : les applications appellent des **fonctions SQL exposées** (RPC Supabase). Chacune vérifie l'identité de l'appelant et, pour l'admin, une permission précise. Les numéros ne sortent que par `get_distribution_contacts`.

| Fonction | Appelant | Effet |
|---|---|---|
| set_consent(finalité, accordé, source) | membre | Ajoute un consentement avec la version courante du texte (CGU et confidentialité ne se retirent pas : il faut supprimer le compte) |
| get_my_consents() | membre | État et version de chaque consentement |
| complete_onboarding() | membre | Vérifie CGU, confidentialité et profession |
| request_initial_batch() | membre | Lot initial, une seule fois. Réponse : livré / déjà reçu / non éligible (avec raisons) / aucun contact disponible |
| get_my_dashboard() | membre | Formule, échéance, totaux, croissance par semaine, paiements récents, ce qui bloque |
| get_my_distributions() | membre | Historique des lots, sans numéros |
| get_distribution_preview(lot) | membre | Noms et métiers d'un lot, sans numéros |
| **get_distribution_contacts(lot \| tous)** | membre | Contacts complets pour le VCF : propriété vérifiée, consentement revérifié, limite par heure, téléchargement journalisé |
| confirm_contacts_imported(lot) | app Android | Enregistre l'import confirmé |
| get_my_profile_audience() | membre | Compteurs, plus les téléchargeurs ayant accepté d'être visibles |
| report_profile(membre, motif) | membre | Seulement pour une personne avec qui il a été mis en relation |
| create_payment_intent(formule, fournisseur) | membre | Paiement « initié » |
| export_my_data() / delete_my_account() | membre | Droits des personnes |
| admin_* (membres, signalements, formules, paramètres, distribution, capacité, paiements, sources, campagnes, rôles, statistiques) | admin | Permission vérifiée, action journalisée |
| process_payment_webhook(…) | serveur | Idempotent, contrôle du montant |
| run_scheduled_distribution(), run_subscription_maintenance(), run_retention_purge() | serveur | Tâches planifiées |

Routes HTTP : `GET /api/contacts/vcf?lot=` (web), `GET /api/me/export`, `GET /auth/callback`, `POST /functions/v1/payments-webhook?provider=` (signature HMAC + horodatage), `POST /functions/v1/scheduler` (secret partagé).
