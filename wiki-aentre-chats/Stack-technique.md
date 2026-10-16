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
flowchart LR
    U["👤 Client / Pomme<br/>(navigateur)"]
    F["⚛️ Front React<br/>localhost:5173"]
    A["🟢 API Express<br/>localhost:3000"]
    D[("🐘 PostgreSQL<br/>conteneur Docker<br/>localhost:5439")]

    U -- "clique, remplit<br/>un formulaire" --> F
    F -- "requête HTTP<br/>(fetch, JSON)" --> A
    A -- "requête SQL<br/>(pool pg)" --> D
    D -- "lignes de résultat" --> A
    A -- "réponse JSON" --> F
    F -- "affiche la page" --> U
```

**Exemple concret : réserver une table**

1. Le client choisit un créneau et valide le formulaire dans le **front**.
2. Le front envoie une requête `POST` avec les infos en JSON à l'**API**.
3. L'API vérifie que le créneau est libre, puis enregistre la réservation dans **PostgreSQL**.
4. PostgreSQL confirme, l'API renvoie la réservation créée, le front affiche la confirmation.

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
