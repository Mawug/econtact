# Modèle de données — proposition (Phase 0, non implémenté)

Statut : **proposé, en attente de validation**. Types PostgreSQL indicatifs. Toutes les tables du schéma `public` ont le RLS activé (règles : `RAPPORT_PHASE0.md` §B.5).

## Identité et consentement
**profiles** (1-1 avec `auth.users`, suppression en cascade)
| Colonne | Type | Contraintes / remarques |
|---|---|---|
| id | uuid | PK, FK auth.users |
| first_name, last_name | text | 1 à 60 caractères |
| email | text | copie de l'e-mail Auth |
| phone_e164 | text | **unique**, format `+[0-9]{8,15}` ; non modifiable par l'utilisateur |
| phone_verified_at | timestamptz | null = non distribuable ; remis à null si le numéro change |
| country_code | char(2) | |
| city, profession, company, bio | text | longueurs bornées |
| whatsapp_e164 | text | facultatif |
| links | jsonb | tableau de 5 liens maximum |
| avatar_path | text | Supabase Storage, bucket privé |
| account_type | enum personal/business | serveur uniquement |
| verification_status | enum unverified/phone_verified/identity_verified | serveur uniquement |
| status | enum active/suspended/deleted | serveur uniquement |
| share_email, share_city, share_profession, share_company, share_whatsapp, share_bio | boolean | contrôle de ce qui part dans le VCF |
| show_me_as_downloader | boolean | défaut false (C1) |
| sharing_paused_at, sharing_paused_reason | | suspension sur signalements |
| onboarding_completed_at | timestamptz | |
| created_at, updated_at | timestamptz | |

**consent_texts** : id, purpose (`terms` \| `privacy` \| `contact_sharing` \| `marketing_communications`), version, title, body, data_scope text[], finality, is_current (un seul texte courant par finalité), published_at. Unicité (purpose, version).

**consent_records** (**ajout seul**, toute modification refusée sauf effacement en cascade du compte) : id, user_id, purpose, consent_text_id, text_version, granted, data_scope, finality, source (web/mobile/admin/system), user_agent, created_at. Index (user_id, purpose, created_at desc). État courant = dernier enregistrement.

## Formules, abonnements, paiements
**subscription_plans** : code (PK : free/starter/premium/business), name, price_xof, period_days, initial_batch_size, per_run_quota, runs_per_week (0 à 7), priority, features jsonb, is_active, sort_order.
**subscriptions** : id, user_id, plan_code, status (pending/active/past_due/expired/cancelled/suspended), current_period_start, current_period_end, cancelled_at. Index unique partiel : **un seul abonnement vivant par membre**.
**payments** : id, user_id (mis à null à la suppression du compte, pièce conservée), subscription_id, plan_code, purpose (subscription/campaign), amount_xof, currency, provider, provider_reference, status (initiated/pending/succeeded/failed/cancelled/refunded), failure_reason, metadata, confirmed_at. Unicité (provider, provider_reference).
**payment_webhook_events** (schéma `private`) : provider, event_id (unicité : idempotence), payment_reference, payload, received_at, processed_at, outcome.

## Contacts et distribution
**contact_sources** : id, name, partner_organization, legal_basis, provenance_proof_path, authorization_reference, status (pending_review/approved/rejected/suspended), reviewed_by, reviewed_at.
**partner_contacts** : id, source_id, first_name, last_name, phone_e164 (**unique**), profession, city, country_code, consent_evidence (obligatoire), opted_out_at.
**distribution_runs** : id, kind (initial/periodic/manual), status, triggered_by, trigger_source (admin/schedule), started_at, finished_at, stats jsonb, error.
**contact_distributions** (un lot) : id, run_id, recipient_id, kind, plan_code, item_count, first_downloaded_at, created_at. Unicité : un seul lot `initial` par membre.
**distribution_items** : id, distribution_id, recipient_id, contact_profile_id **ou** partner_contact_id (exactement un des deux), contact_key (numéro E.164), created_at. **Unicité (recipient_id, contact_key)** : garantie anti-doublon. Index (contact_key, created_at) pour le calcul d'exposition.
**contact_download_events** : downloader_id, contact_profile_id, distribution_id, kind (vcf_download/import_confirmed), first_at, last_at, times. Unicité (downloader, contact, kind).
**profile_view_events** : viewer_id, profile_id, created_at (purge à 12 mois).

## Business
**businesses** : id, owner_id (unique), name, slug (unique), description, logo_path, website, whatsapp_e164, social_links, status (draft/published/suspended).
**business_offerings** : id, business_id, kind (product/service), title, description, price_xof, image_path, sort_order.
**campaigns** : id, business_id, title, status (draft/pending_review/approved/rejected/running/ended), starts_at, ends_at, budget_xof, payment_id, review_note, reviewed_by, reviewed_at.
**advertisements** : id, campaign_id, headline, body, image_path, cta_url (https), **is_sponsored toujours vrai** (contrainte), impressions, clicks.

## Transverse
**notifications** : user_id, type, title, body, data, read_at. **push_tokens** : token, user_id, platform.
**reports** : reporter_id, reported_profile_id, reason (spam/harassment/fake_profile/not_consenting/inappropriate_content/other), details, status, resolution_note, handled_by, handled_at. Un seul signalement ouvert par couple signalant-signalé.
**user_roles** (user_id, role), **role_permissions** (role, permission).
**admin_audit_logs** (**ajout seul**) : actor_id, action, target_table, target_id, details (valeurs avant et après), created_at.
**app_settings** : key, value jsonb, updated_by, updated_at. Clés autorisées : `distribution`, `payments.enabled_providers`, `retention`.
**rate_limit_events** (schéma `private`) : user_id, action, created_at.
