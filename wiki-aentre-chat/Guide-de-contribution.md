# Guide de contribution

Ce guide résume, étape par étape, comment intégrer une tâche dans le projet. Les règles viennent des trois [décisions d'équipe (ADR)](ADR).

## Le cycle d'une tâche

```text
        dev ─────────────●─────────────────────────●──────────►
                          \                        ▲
   1. créer la branche     \                       │ 5. merge après relecture
                            ▼                      │
   feat/booking-form        ●────●────●──── 4. Pull Request
                                 ▲    ▲
                       2-3. coder + commits normalisés
```

---

## 1. Créer sa branche depuis `dev`

```bash
git checkout dev
git pull origin dev                 # partir de la dernière version
git checkout -b feat/booking-form   # type/short-description
```

### Format du nom : `type/short-description`

| Morceau | Règle | Exemple |
|---|---|---|
| `type` | Un des 7 types autorisés (tableau ci-dessous) | `feat` |
| `/` | Séparateur | `/` |
| `short-description` | En **anglais**, **2 à 4 mots**, en **kebab-case** (minuscules, tirets, sans accent) | `booking-form` |

### Types autorisés

| Type | Usage | Exemple de branche |
|---|---|---|
| `feat` | Nouvelle fonctionnalité | `feat/booking-form` |
| `fix` | Correction de bug | `fix/booking-slot-conflict` |
| `docs` | Documentation (README, ADR, Swagger) | `docs/branch-naming-adr` |
| `chore` | Configuration, dépendances, outils | `chore/docker-setup` |
| `refactor` | Réécriture sans changement de comportement | `refactor/booking-service` |
| `test` | Ajout ou modification de tests | `test/booking-api` |
| `style` | Mise en forme du code, sans changement de logique | `style/format-components` |

✅ `feat/booking-form` · ❌ `marin-v2` · ❌ `Feat/Formulaire_Réservation` · ❌ `feat/42-booking`

> Une tâche mélange plusieurs types ? On prend le **type principal**. Si la partie secondaire est importante, on **découpe** en plusieurs branches.

---

## 2. Écrire ses commits : `type(scope): description`

### Le format, morceau par morceau

Exemple : `fix(api): prevent double booking of a table`

| Morceau | Ici | Signification |
|---|---|---|
| `type` | `fix` | La **nature** du changement (mêmes types que les branches) |
| `(scope)` | `(api)` | La **partie du projet** touchée, **obligatoire** |
| `:` + espace | `: ` | Séparateur |
| `description` | `prevent double booking of a table` | **Ce que fait** le commit, en anglais, à l'impératif |

### Scopes autorisés

| Scope | Partie concernée |
|---|---|
| `front` | Application React |
| `api` | Serveur Node / Express |
| `db` | Base de données PostgreSQL (schéma, migrations, seed) |
| `docker` | Fichiers Docker et configuration des conteneurs |
| `docs` | Documentation (README, ADR) |
| `config` | Configuration du dépôt (ESLint, Prettier, Git, CI) |

### Règles d'écriture

- **Impératif** anglais : `add`, `fix`, `remove` (pas `added`, ni `adds`).
- **Minuscule** au début, **pas de point** à la fin.
- Première ligne : **72 caractères maximum** environ.
- **Un commit = un changement logique.** Des modifications indépendantes → plusieurs commits.
- Besoin d'expliquer ? Une ligne vide, puis un corps qui dit **pourquoi** (pas comment).

### Exemples

```text
✅ feat(front): add booking form on home page
✅ fix(api): prevent double booking of a table
✅ chore(docker): add postgres service to docker compose
✅ docs(docs): add branch naming adr

❌ update
❌ modif front
❌ feat: Added the form.        ← pas de scope, passé, majuscule, point
```

### Changement cassant

Si un commit casse la compatibilité (ex. une route renommée), on ajoute `!` et un pied `BREAKING CHANGE` :

```text
feat(api)!: rename booking route to reservations

BREAKING CHANGE: /bookings is now /reservations
```

---

## 3. Rester à jour avec `dev`

Pour éviter les gros conflits, récupérer régulièrement les changements de `dev` :

```bash
git pull origin dev
```

## 4. Ouvrir une Pull Request vers `dev`

```bash
git push -u origin feat/booking-form
```

Puis sur GitHub : **Compare & pull request**, en vérifiant bien la cible :

```text
base: dev  ◄──  compare: feat/booking-form
```

⚠️ **Jamais** vers `main` depuis une branche de tâche.

## 5. Relecture et fusion

L'autre membre de l'équipe relit la PR avant toute fusion. Il vérifie :

- [ ] le code fonctionne et répond à la tâche ;
- [ ] les noms de branche et les messages de commit respectent les conventions ;
- [ ] le code est compréhensible par quelqu'un qui ne l'a pas écrit.

Après la fusion, **supprimer la branche** (bouton *Delete branch* sur GitHub, puis en local) :

```bash
git checkout dev
git pull origin dev
git branch -d feat/booking-form
```

## Et `main` ?

`main` est **protégée** : aucun push direct. Elle ne reçoit `dev` que par Pull Request, quand `dev` est stable et testée.
