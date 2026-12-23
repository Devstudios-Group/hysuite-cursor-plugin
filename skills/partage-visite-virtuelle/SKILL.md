---
name: partage-visite-virtuelle
description: Crée un lien de visite virtuelle HYSUITE pour un prospect et le partage par WhatsApp Cloud avec un template approuvé, après accord explicite de l'utilisateur à chaque étape qui écrit.
---

# Partage de visite virtuelle

Utilise ce skill quand l'utilisateur veut envoyer une visite virtuelle à un prospect (« envoie la visite du T3 à Mme Y »).

## Étapes

1. **Choisir la visite** avec `list_virtual_tours` (filtres `status`, `project_id`). Confirme la visite avec `get_virtual_tour` si plusieurs se ressemblent.
2. **Identifier le prospect** avec `search_prospects` puis `get_prospect` pour récupérer son identifiant et son numéro.
3. **Proposer les paramètres de session** à l'utilisateur :
   - `mode` : `self_explore` (visite libre), `ai_guided` (guidée par l'assistant) ou `commercial_guided` (avec un commercial) ;
   - `with_otp` : protéger l'accès par code à usage unique ;
   - `ttl_hours` : durée de validité du lien, de 1 à 720 heures.
4. **Créer la session** avec `create_virtual_tour_session` (`id` de la visite, `prospect_id`, paramètres validés) en passant `confirm: true` seulement après accord explicite. Récupère le lien renvoyé.
5. **Préparer l'envoi WhatsApp Cloud** : `list_sessions` pour le numéro d'envoi, `list_whatsapp_templates` pour un template approuvé qui accepte un lien en variable. Présente le message complet.
6. **Envoyer** avec `send_whatsapp` (`to`, `session`, `template`, `body_parameters` contenant le lien) et `confirm: true`, uniquement après un nouveau « oui » de l'utilisateur.

## Règles

- Deux validations distinctes : une pour créer la session, une pour envoyer le message.
- Si aucun template approuvé n'accepte de lien, n'envoie rien : donne le lien à l'utilisateur pour qu'il le partage lui-même.
- Pour suivre l'intérêt après l'envoi, `get_virtual_tour_analytics` donne les statistiques des visites.
