# HYSUITE pour Cursor

HYSUITE est la plateforme de DEVSTUDIOS GROUP qui réunit le CRM, les conversations clients, les rendez-vous, le catalogue de biens, les visites virtuelles et l'envoi WhatsApp Cloud. Ce plugin connecte Cursor à votre compte HYSUITE : vous retrouvez un prospect, relisez ses échanges, préparez un rendez-vous ou partagez une visite virtuelle sans quitter la conversation.

## Contenu

- **Connecteur** `hysuite` : serveur MCP distant `https://mcp.hysuite.net/mcp`. La connexion se fait par OAuth avec votre compte HYSUITE. Aucune clé n'est stockée dans le plugin.
- **Skills** :
  - `relance-prospects` : repère les prospects à relancer, résume le dernier échange et prépare une relance WhatsApp Cloud par template approuvé.
  - `preparation-rendez-vous` : rassemble prospect, historique et biens du catalogue dans un briefing avant rendez-vous.
  - `partage-visite-virtuelle` : crée un lien de visite virtuelle pour un prospect et le partage par template WhatsApp Cloud.
  - `situation-matin` : produit la situation du matin pour la direction, avec faits sourcés et données liées.
  - `rapport-direction` : produit un rapport d'activité ou de pipeline à la demande.
- **Commands** : `/hysuite:relance-prospects`, `/hysuite:preparation-rendez-vous`, `/hysuite:partage-visite-virtuelle`, `/hysuite:situation-matin`.
- **Agents** : `conseiller-crm`, pour un suivi commercial de bout en bout ; `assistant-direction`, pour la situation du matin et les rapports de direction.

## Prérequis

- Un compte HYSUITE actif.
- Pour l'envoi de messages : un numéro WhatsApp Cloud connecté au compte et au moins un template approuvé par Meta.

Après l'installation, ouvrez le serveur `hysuite` et connectez-vous avec le compte HYSUITE. Cursor ouvre la page de consentement, puis revient dans l'application.

## Sécurité

Les actions qui écrivent (création de session de visite, vérification de domaine, envoi WhatsApp) demandent un paramètre `confirm`, et les skills n'envoient rien sans votre accord explicite. L'assistant de direction reste en lecture seule. Les données restent limitées au compte HYSUITE connecté.

## Liens

- [Documentation](https://hysuite.net/legal/documentation-mcp.html)
- [Support](https://hysuite.net/legal/contact.html)
- [Confidentialité](https://hysuite.net/legal/politique-confidentialite.html)
- [Conditions d'utilisation](https://hysuite.net/legal/cgu.html)

## Licence

Le code de ce plugin est publié sous licence MIT. Voir [LICENSE](LICENSE).

L'usage du service HYSUITE reste réservé aux comptes HYSUITE actifs, selon les [Conditions d'utilisation](https://hysuite.net/legal/cgu.html). Le nom HYSUITE et le logo restent la propriété de DEVSTUDIOS GROUP.
