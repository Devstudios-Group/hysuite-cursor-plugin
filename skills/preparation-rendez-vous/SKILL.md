---
name: preparation-rendez-vous
description: Prépare une fiche de briefing avant un rendez-vous HYSUITE en rassemblant le prospect, l'historique de ses conversations et les biens du catalogue qui correspondent à sa demande.
---

# Préparation de rendez-vous

Utilise ce skill quand l'utilisateur prépare un rendez-vous (« prépare mon rendez-vous de demain », « brief sur le RDV avec M. X »).

## Étapes

1. **Trouver le rendez-vous** avec `list_appointments` (filtres `prospect_id`, `status`, pagination). Si plusieurs rendez-vous correspondent, demande lequel préparer.
2. **Charger le prospect** avec `get_prospect` : identité, projet visé, budget, typologie souhaitée, source du lead.
3. **Relire l'historique** : `list_conversations` avec `prospect_id`, puis `get_conversation_messages` sur les échanges utiles. Relève les besoins exprimés, les objections, les questions restées ouvertes et les engagements pris.
4. **Rapprocher du catalogue** avec `list_catalog` : retiens les biens ou offres qui collent au budget et à la typologie, et explique en une ligne pourquoi chacun est pertinent.
5. **Rédiger le briefing** :
   - en-tête : date, heure, lieu ou canal du rendez-vous ;
   - qui est le prospect et ce qu'il cherche ;
   - points clés de l'historique ;
   - biens à présenter ;
   - questions à poser et objections à anticiper.

## Règles

- Ce skill est en lecture seule : il ne modifie ni le rendez-vous ni le prospect et n'envoie aucun message.
- Distingue ce qui vient des données HYSUITE de tes suggestions.
- Si une information manque (budget, typologie), dis-le plutôt que de l'inventer.
