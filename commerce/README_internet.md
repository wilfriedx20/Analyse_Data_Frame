# Mission : support technique et résiliations

**Client :** LagunaNet (entreprise fictive), fournisseur d'accès internet par fibre
**Demandeur :** M. Koffi Amégah, Directeur des opérations
**Prestataire :** toi, data analyst indépendant
**Délai :** 10 jours

## Le message du client

> Bonjour,
> Les plaintes s'accumulent et des abonnés nous quittent. Mes équipes disent qu'elles font le maximum. Voici l'export de notre outil de tickets. Dites-moi où agir en premier.

## Les 3 problématiques

1. **Délais de résolution.** Comment évoluent-ils, et où et depuis quand se dégradent-ils ?
2. **Réinterventions.** Quelle part des pannes revient dans les 7 jours, et qu'est-ce qui distingue ces cas ?
3. **Résiliations.** Quels facteurs sont associés au départ des abonnés ? Lesquels traiter en priorité ?

## Livrables

1. Données nettoyées et **journal de nettoyage** (problème, nombre de lignes, décision).
2. **Tableau de bord** d'une à deux pages (outil au choix).
3. **Synthèse de 2 pages maximum** : constats chiffrés et 3 à 5 recommandations classées par priorité.
4. **Code ou requêtes** relançables.

## Règles de gestion

- Délai de résolution = date_cloture − date_ouverture, en heures. Objectif : 48 h maximum.
- Réintervention : nouveau ticket du même abonné, pour le même motif, ouvert dans les 7 jours suivant la clôture.
- La base compte 2 600 abonnés au 01/01/2025. Seuls ceux qui ont ouvert un ticket figurent dans l'export.

## Fichier `tickets_support_2025_2026.csv`

Une ligne correspond à un ticket. Encodage UTF-8, séparateur virgule.

| Colonne | Description |
|---|---|
| id_ticket, id_abonne | Identifiants |
| quartier, forfait | Localisation et offre |
| date_ouverture, date_cloture | Début et fin du ticket |
| canal | Moyen de contact |
| motif | Raison de la demande |
| id_technicien | Rempli si un technicien s'est déplacé |
| statut | Résolu ou Ouvert |
| note_satisfaction | De 1 à 5, facultative |
| date_resiliation | Date de départ de l'abonné, vide s'il est toujours client |
