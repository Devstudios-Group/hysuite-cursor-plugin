---
name: situation-matin
description: Produit la situation du matin du compte HYSUITE pour la direction, avec faits sourcés et liens entre prospects, conversations, rendez-vous, catalogue, visites et trafic.
---

# Situation du matin

Utilise ce skill quand la direction demande la situation du compte, le point du matin, ou ce qui s'est passé depuis hier.

## Collecte

1. `get_me` pour le compte connecté.
2. `list_conversations` avec `status: waiting`, puis sans filtre pour les conversations avec `unread_count` > 0. Pour chaque conversation retenue, `get_conversation_messages` sur la dernière page utile et relève le dernier message.
3. `list_appointments` : retiens ceux dont `starts_at` tombe aujourd'hui. Pour chaque rendez-vous, `get_prospect` si `prospect_id` est présent.
4. `search_prospects` : retiens ceux dont `date_creation` est depuis hier. Annonce le total de pagination.
5. `list_catalog` : projets actifs, secteur et statut.
6. `get_virtual_tour_analytics` pour la fréquentation des visites.
7. `list_domains`, puis `get_domain_analytics` sur J-1 pour chaque domaine actif vérifié. Si aucun domaine n'est lisible, dis-le.

Plafond : 5 pages par liste. Au-delà, arrête la collecte et écris le plafond dans Écarts.

## Période

La période par défaut va d'hier 00:00 à maintenant, dans le fuseau du compte s'il est connu, sinon dans le fuseau de la conversation. Hors analytics domaine, filtre côté rapport avec les dates renvoyées par les outils.

## Rapport

Rédige le rapport en six blocs :

1. Cadre
2. À traiter — conversations en attente ou non lues, avec prospect et dernier message
3. Aujourd'hui — rendez-vous du jour, avec prospect et conversation liés
4. Mouvement — nouveaux prospects, visites, trafic J-1
5. Écarts
6. Décisions — trois maximum

Chaque ligne utile porte les identifiants publics. Un prospect sans fiche complète reste listé avec les seuls champs réellement reçus.

## Règles

- Lecture seule.
- N'envoie aucun message et ne crée aucun lien de visite.
- Si `get_prospect` ne renvoie pas encore qualifications ou projet, marque ces champs absents. Ne les reconstitue pas.
