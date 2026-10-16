# Stack technique et architecture

## Les technologies

| Couche | Technologie | Rôle dans le projet |
|---|---|---|
| Front | **React 19** + **Vite** | Interface utilisateur (pages, formulaires de réservation) |
| API | **Node.js** + **Express 5** | Serveur qui reçoit les requêtes du front et parle à la base |
| Base de données | **PostgreSQL 16** | Stockage des salles, tables, réservations, clients, chats… |
| Lien API ↔ base | **pg** (pool de connexions) + **dotenv** | Connexion à PostgreSQL avec les identifiants du `.env` |
| Environnement | **Docker** / Docker Compose | Lance PostgreSQL dans un conteneur identique sur chaque poste |
| Documentation API | **Swagger** *(à venir)* | Description des routes et de leurs paramètres |
| Maquettes | **Figma** | Maquettes, prototype, composants et variables de design |
| Qualité | **ESLint** (+ Prettier envisagé) | Vérification et formatage du code |
| Versionnement | **Git** / **GitHub** | Branches, Pull Requests, relecture de code |

## Comment les morceaux communiquent

```mermaid
flowchart TB
    U["Client ou Pomme<br/>navigateur"]
    F["Front React<br/>port 5173"]
    A["API Express<br/>port 3000"]
    D[("PostgreSQL<br/>Docker, port 5439")]

    U -->|HTTP| F
    F -->|JSON| A
    A -->|SQL| D
```

Chaque couche ne parle qu'à sa voisine : le front ne touche jamais directement la base, il passe toujours par l'API. Les réponses remontent par le même chemin, en sens inverse.

### Exemple concret : réserver une table

```mermaid
sequenceDiagram
    actor C as Client
    participant F as Front React
    participant A as API Express
    participant D as PostgreSQL

    C->>F: choisit un créneau et valide
    F->>A: POST /reservations (JSON)
    A->>D: le créneau est-il libre ?
    D-->>A: oui
    A->>D: enregistre la réservation
    D-->>A: réservation créée
    A-->>F: 201 + réservation (JSON)
    F-->>C: affiche la confirmation
```

| Étape | Qui | Ce qui se passe |
|---|---|---|
| 1 | Front | Le client remplit le formulaire, le front envoie une requête `POST` en JSON |
| 2 | API | Elle vérifie dans la base que le créneau est libre |
| 3 | Base | Elle enregistre la réservation et la renvoie à l'API |
| 4 | API → Front | L'API répond `201` (créé), le front affiche la confirmation |

> La vérification « créneau libre » se fait **côté serveur** : c'est la parade au risque de double réservation (voir [Présentation du projet](Presentation-du-projet#risques-identifiés)).

## Organisation du code

```text
Ada_L_AEntre_Chat/
├── front/                  ← interface React
│   ├── assets/             ← logo et visuels
│   └── src/                ← composants React (App.jsx, main.jsx…)
│
├── back/                   ← API Express
│   ├── server/
│   │   ├── server.js       ← point d'entrée de l'API
│   │   └── db.js           ← connexion à PostgreSQL (pool pg)
│   └── routes/             ← une route par ressource
│       ├── reservation.js
│       ├── client.js
│       ├── chat.js
│       ├── staff.js
│       ├── task.js
│       └── admin.js
│
├── db/                     ← base de données
│   ├── docker-compose.yml  ← conteneur PostgreSQL (non versionné)
│   ├── migration_up.sql    ← création des tables
│   ├── migration_down.sql  ← suppression des tables
│   └── seed.sql            ← données de test
│
├── docs/                   ← README et ADR
├── build/                  ← dossier de projet, captures, wireframes
├── .env.exemple            ← modèle des variables d'environnement
└── package.json
```

Les **scopes** des messages de commit reprennent ce découpage (`front`, `api`, `db`, `docker`, `docs`, `config`) : voir le [Guide de contribution](Guide-de-contribution).
