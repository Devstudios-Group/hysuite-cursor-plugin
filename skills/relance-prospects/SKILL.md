---
name: relance-prospects
description: Identifie les prospects HYSUITE à relancer, résume leur dernier échange et prépare une relance WhatsApp Cloud par template approuvé, envoyée seulement après accord explicite de l'utilisateur.
---

# Relance de prospects

Utilise ce skill quand l'utilisateur veut relancer des prospects (« qui dois-je relancer ? », « relance les leads tièdes de la semaine »).

## Étapes

1. **Trouver les prospects** avec `search_prospects` (filtres `search`, `status`, pagination `page` / `per_page`). Si l'utilisateur ne précise rien, demande-lui le statut ou le projet visé plutôt que de tout lister.
2. **Comprendre le contexte** de chaque prospect retenu :
   - `get_prospect` pour la fiche (projet, budget, coordonnées) ;
   - `list_conversations` avec `prospect_id`, puis `get_conversation_messages` sur la plus récente.
   Résume en une ou deux phrases : dernier sujet abordé, date du dernier message, question restée sans réponse.
3. **Choisir le canal d'envoi** :
   - `list_sessions` renvoie les numéros WhatsApp Cloud du compte ; prends l'identifiant de la session ;
   - `list_whatsapp_templates` renvoie les templates approuvés par Meta. Propose le plus adapté et indique les variables à remplir.
4. **Présenter le brouillon** à l'utilisateur pour chaque prospect : destinataire, session, template, valeurs des variables (`body_parameters`).
5. **Envoyer** avec `send_whatsapp` (`to` au format international sans « + », `session`, `template`, `body_parameters`) uniquement après un « oui » explicite de l'utilisateur pour ce message, en passant alors `confirm: true`.

## Règles

- N'envoie jamais de message sans validation explicite, prospect par prospect ou lot clairement approuvé.
- Seuls les templates approuvés sont envoyables : ne rédige pas de texte libre à la place.
- Ne relance pas un prospect qui a demandé à ne plus être contacté ou dont la conversation indique un refus clair ; signale-le à l'utilisateur.
- Rapporte à la fin : envoyés, ignorés et pourquoi.
