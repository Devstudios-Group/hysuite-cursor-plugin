---
name: rapport-direction
description: Produit un rapport de direction HYSUITE à la demande, pipeline, conversations, rendez-vous, catalogue, visites ou trafic, avec chaque chiffre relié à sa source.
---

# Rapport de direction

Utilise ce skill quand la direction demande un rapport, un point pipeline, une lecture d'activité, ou un dossier avant arbitrage.

## Cadrage

1. `get_me`.
2. Reformule la demande en une période et un périmètre : pipeline, conversations, rendez-vous, offre, visites, trafic, ou compte entier.
3. Si la période manque, prends les 7 derniers jours et dis-le.

## Collecte

Selon le périmètre, appelle uniquement les outils utiles :

- pipeline : `search_prospects` par statut, puis `get_prospect` sur les fiches citées ;
- conversations : `list_conversations`, puis `get_conversation_messages` pour les fils retenus ;
- rendez-vous : `list_appointments`, liés au prospect et à la conversation ;
- offre : `list_catalog` ;
- visites : `list_virtual_tours`, `get_virtual_tour`, `get_virtual_tour_analytics` ;
- trafic : `list_domains`, `get_domain_analytics` avec `start_date` et `end_date`.

Pagination `per_page` 100, plafond 5 pages par liste. Au-delà, déclare la troncature.

## Rapport

Rédige le rapport en six blocs : cadre, faits, liens, écarts, lecture, décisions. Chaque chiffre vient d'une réponse d'outil.

Ajoute, quand les données existent :

- répartition des prospects par statut et par source ;
- scores seulement s'ils sont renvoyés ;
- qualifications ouvertes, projet et champs de qualification ;
- conversations en attente et non lues ;
- rendez-vous par statut ;
- visites et trafic sur la période demandée.

## Règles

- Lecture seule.
- Un total de pagination (`total`) peut être cité tel quel. Un total recalculé doit indiquer le nombre de lignes réellement lues.
- Ne compare pas deux périodes si l'une des deux n'a pas pu être lue.
- N'appelle aucun outil d'écriture.
