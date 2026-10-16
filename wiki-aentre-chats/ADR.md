# Décisions d'équipe (ADR)

## C'est quoi, un ADR ?

Un **ADR** (*Architecture Decision Record*) est une trace écrite d'une décision importante. Chaque ADR répond à quatre questions :

| Section | Question |
|---|---|
| **Contexte** | Quel problème avions-nous ? |
| **Options** | Quelles solutions avons-nous comparées ? |
| **Décision** | Qu'avons-nous choisi ? |
| **Conséquences** | Qu'est-ce que ça nous apporte, et qu'est-ce que ça nous coûte ? |

Les ADR complets sont dans le dépôt, dossier [`docs/adr/`](https://github.com/L6EAU9BIO/Ada_L_AEntre_Chat/tree/dev/docs/adr). Cette page en donne le résumé.

## Comment les trois ADR s'enchaînent

```text
ADR 001  Workflow Git          →  « une branche par tâche »
   │                                   │
   ▼                                   ▼
ADR 002  Nommage des branches  →  « type/short-description »
   │                                   │  mêmes types
   ▼                                   ▼
ADR 003  Messages de commit    →  « type(scope): description »
```

---

## ADR 001 : Workflow Git

📄 [`0001-choix-de-workflow.md`](https://github.com/L6EAU9BIO/Ada_L_AEntre_Chat/blob/dev/docs/adr/0001-choix-de-workflow.md) · Alison, Marin · 13/10/2026

**Contexte.** Mises en production peu fréquentes, plusieurs personnes sur le même dépôt : il faut protéger le code stable et relire le travail de chacun.

**Options comparées.**

| Option | Verdict |
|---|---|
| GitHub Flow : branches courtes fusionnées directement dans `main` | ❌ Pensé pour des déploiements fréquents ; `main` change trop souvent |
| **Gitflow simplifié** : une branche `dev` entre les branches de tâche et `main` | ✅ **Retenu** |

**Décision.**

- `main` : version stable, **protégée**, modifiée uniquement par Pull Request.
- `dev` : branche d'intégration et de test.
- Une **branche par tâche**, créée depuis `dev`, fusionnée par **Pull Request relue**.
- Pas de branches `release/` ni `hotfix/` pour l'instant.

**Conséquences.** ➕ `main` toujours fonctionnelle, historique lisible, partage de connaissances. ➖ Plus complexe (risque de partir de la mauvaise branche), relecture qui peut ralentir.

---

## ADR 002 : Nommage des branches

📄 [`0002-convention-nommage-branche.md`](https://github.com/L6EAU9BIO/Ada_L_AEntre_Chat/blob/dev/docs/adr/0002-convention-nommage-branche.md) · Alison, Marin · 13/10/2026

**Contexte.** Sans règle, les branches s'appellent `essai`, `marin-v2`, `correction`… et on ne sait plus ce qu'elles contiennent.

**Décision.** Format `type/short-description`, basé sur les types de **Conventional Commits** (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `style`). Description en anglais, 2 à 4 mots, kebab-case, sans numéro d'issue. Branche supprimée après la fusion. Liste de types **fermée**.

**Conséquences.** ➕ Contenu visible dès le nom, convention reconnue en entreprise, dépôt propre. ➖ Temps d'adaptation, effort de formulation en anglais.

---

## ADR 003 : Messages de commit

📄 [`0003-convention-nomage-commit.md`](https://github.com/L6EAU9BIO/Ada_L_AEntre_Chat/blob/dev/docs/adr/0003-convention-nomage-commit.md) · Alison, Marin · 13/10/2026

**Contexte.** Un historique fait de `update` et `modif` ne permet pas de savoir quand ni pourquoi le code a changé.

**Décision.** **Conventional Commits** avec **scope obligatoire** : `type(scope): description`. Scopes : `front`, `api`, `db`, `docker`, `docs`, `config`. Anglais, impératif, ~72 caractères, un commit = un changement logique, `!` + `BREAKING CHANGE` pour les changements cassants. Listes **fermées**.

**Conséquences.** ➕ Historique filtrable par type ou par couche (ex. tous les `fix(api)`), vocabulaire commun branches/commits/PR, changelog automatisable. ➖ Plus long à écrire, rien ne vérifie automatiquement la convention pour l'instant.

---

## Pistes d'amélioration envisagées

- Vérification automatique des messages de commit (ex. **commitlint**).
- **Intégration continue** qui lance le linter et les tests à chaque Pull Request.

## Ajouter ou modifier une règle

Les listes de types et de scopes sont fermées : pour les faire évoluer, on **met d'abord à jour l'ADR concernée** (branche `docs/...`, Pull Request relue), puis on applique la nouvelle règle.
