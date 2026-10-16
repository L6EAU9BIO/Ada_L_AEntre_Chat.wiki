# API

🚧 *Page à compléter au fil du développement. La documentation détaillée sera générée avec **Swagger**.*

## Informations générales

| | |
|---|---|
| URL locale | `http://localhost:3000` |
| Format | JSON (requêtes et réponses) |
| Point d'entrée | `back/server/server.js` |
| Connexion base | `back/server/db.js` (pool `pg`) |

## Ressources prévues

Chaque ressource a son fichier dans `back/routes/`.

| Ressource | Route | Fichier | Statut |
|---|---|---|---|
| Réservations | `/reservations` | `reservation.js` | 🔄 V1 |
| Clients | `/clients` | `client.js` | ⏳ à définir |
| Chats | `/chats` | `chat.js` | ⏳ à définir |
| Équipe | `/staff` | `staff.js` | ⏳ à définir |
| Tâches | `/tasks` | `task.js` | ⏳ à définir |
| Administration | `/admin` | `admin.js` | ⏳ à définir |

## Modèle pour documenter une route

Copier ce bloc pour chaque route implémentée :

```markdown
### POST /reservations

Crée une réservation si le créneau est libre.

**Corps de la requête**
| Champ | Type | Obligatoire | Description |
|---|---|---|---|
| … | … | … | … |

**Réponses**
| Code | Signification |
|---|---|
| 201 | Réservation créée |
| 400 | Données invalides |
| 409 | Créneau déjà réservé |
```

## Gestion des erreurs

Un middleware d'erreur centralisé renvoie une réponse `500` au format :

```json
{ "erreur": "Une erreur est survenue" }
```
