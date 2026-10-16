# Installation

## Prérequis

| Outil | Pourquoi |
|---|---|
| **Node.js** (version LTS) | Faire tourner l'API et le serveur de développement du front |
| **Docker** + Docker Compose | Lancer PostgreSQL dans un conteneur |
| **Git** | Récupérer le code et contribuer |

## Vue d'ensemble

```text
 1. Cloner          2. Configurer        3. Lancer la base      4. Lancer le projet
┌──────────┐      ┌──────────────┐     ┌──────────────────┐   ┌───────────────────┐
│ git clone│ ───► │ .env         │ ──► │ docker compose up│ ─►│ API  : port 3000  │
│ npm i    │      │ compose.yml  │     │ (PostgreSQL)     │   │ Front: port 5173  │
└──────────┘      └──────────────┘     └──────────────────┘   └───────────────────┘
```

---

## 1. Cloner le dépôt

```bash
git clone https://github.com/L6EAU9BIO/Ada_L_AEntre_Chat.git
cd Ada_L_AEntre_Chat
git checkout dev
npm install
```

> On travaille à partir de `dev`, la branche d'intégration (voir [Guide de contribution](Guide-de-contribution)).

## 2. Configurer les variables d'environnement

Copier le modèle puis le compléter :

```bash
cp .env.exemple .env
```

| Variable | Rôle | Exemple |
|---|---|---|
| `DB_HOST` | Adresse de la base | `localhost` |
| `DB_PORT` | Port exposé par Docker | `5439` |
| `DB_USER` | Utilisateur PostgreSQL | *à définir* |
| `DB_PASSWORD` | Mot de passe PostgreSQL | *à définir* |
| `DB_NAME` | Nom de la base | `lovelacefactory` |
| `PORT` | Port de l'API Express | `3000` |

⚠️ Le fichier `.env` contient des identifiants : il est dans le `.gitignore` et **ne doit jamais être commité**.

## 3. Lancer la base de données

Le fichier `db/docker-compose.yml` n'est **pas versionné** : chaque membre le crée en local. Modèle à adapter (les identifiants doivent correspondre à ceux du `.env`) :

```yaml
services:
  db:
    image: postgres:16
    container_name: lovelacefactory_db
    restart: unless-stopped
    environment:
      POSTGRES_USER: <DB_USER>
      POSTGRES_PASSWORD: <DB_PASSWORD>
      POSTGRES_DB: lovelacefactory
    ports:
      - "5439:5432"   # port de ta machine : port du conteneur
    volumes:
      - ./migration_up.sql:/docker-entrypoint-initdb.d/migration_up.sql
      - ./seed.sql:/docker-entrypoint-initdb.d/seed.sql
      - lovelacefactory_data:/var/lib/postgresql/data

volumes:
  lovelacefactory_data:
```

Puis :

```bash
cd db
docker compose up -d
```

Au **premier démarrage**, Docker exécute automatiquement `migration_up.sql` (création des tables) puis `seed.sql` (données de test).

> 💡 Les scripts d'initialisation ne tournent qu'une fois, quand le volume est vide. Pour repartir de zéro après avoir modifié les migrations : `docker compose down -v` puis `docker compose up -d` (⚠️ efface les données locales).

## 4. Lancer le projet

Dans deux terminaux, à la racine du projet :

```bash
# Terminal 1 — API  →  http://localhost:3000
node back/server/server.js

# Terminal 2 — Front  →  http://localhost:5173
npm run dev
```

## Scripts disponibles

| Commande | Action |
|---|---|
| `npm run dev` | Lance le front en mode développement |
| `npm run build` | Compile le front pour la production |
| `npm run preview` | Prévisualise la version compilée |
| `npm run lint` | Vérifie le code avec ESLint |

---

## Problèmes fréquents

| Symptôme | Piste |
|---|---|
| `ECONNREFUSED` sur le port 5439 | Le conteneur n'est pas lancé : `docker compose ps` dans `db/` |
| `password authentication failed` | Les identifiants du `.env` ne correspondent pas à ceux du `docker-compose.yml` |
| Les tables n'existent pas | Le volume existait déjà avant l'ajout des migrations : voir l'astuce `down -v` ci-dessus |
| Port 3000 ou 5173 déjà utilisé | Un autre serveur tourne déjà : le fermer ou changer de port |
