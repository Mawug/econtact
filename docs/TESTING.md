# Plan de tests

Statut : **plan**, aucun test exécuté (pas encore de code).

| Niveau | Outil | Portée |
|---|---|---|
| Unitaires | Vitest | Normalisation des numéros (9 pays, ancien plan béninois), génération VCF, schémas de validation |
| Base de données | Vitest + PostgreSQL embarqué reproduisant les rôles Supabase | RLS, droits par colonne, consentements, moteur (doublons, quotas, cadence, exposition, retrait), paiements, admin |
| Intégration | Projet Supabase de staging | Relance des tests base sur Postgres 17 |
| API | Tests des fonctions et des Edge Functions | Webhooks (signature, rejeu, montant), scheduler |
| E2E web | Playwright | Inscription → onboarding → lot → VCF ; admin |
| E2E Android | Maestro | Connexion, lot, import confirmé |
| Appareils réels | 2 ou 3 Android d'entrée de gamme et un iPhone | Import VCF, accents, performance |
| Sécurité | Snyk, OWASP ZAP | Dépendances, application déployée |
| Performance | Seed de 50 000 membres | Durée d'une exécution du moteur |

Règle : un test n'est déclaré réussi que s'il a été exécuté. Les résultats seront consignés ici à chaque phase.
