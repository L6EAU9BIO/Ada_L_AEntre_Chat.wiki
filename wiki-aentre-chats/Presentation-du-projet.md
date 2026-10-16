# Présentation du projet

## Quoi ?

**L'Æntre Chats** est une application web de gestion pour un bar à chats (*Coffee Cat*) : un café où les clients consomment au milieu de chats, souvent confiés par une association et proposés à l'adoption.

Le projet porte le nom de code **Lovelace Factory**.

La **V1** se concentre sur **la réservation de tables et de salons** : le client choisit un créneau et réserve sa place, l'équipe du café visualise les réservations en un coup d'œil.

## Pour qui ?

| Public | Ce qu'il attend |
|---|---|
| **Les clients** du bar | Réserver simplement, découvrir les chats présents |
| **L'équipe du café** (gérante, salariés, bénévoles) | Organiser l'accueil, les tâches et le soin des animaux |
| **Les futurs adoptants** | Rencontrer un chat avant de s'engager |

## Pourquoi ?

Un bar à chats mêle deux activités :

```text
┌─────────────────────────┐     ┌─────────────────────────────┐
│       Un commerce       │     │  Une mission de protection  │
│                         │     │          animale            │
│  accueil, réservations, │     │  soins, bénévolat,          │
│  service                │     │  adoptions                  │
└───────────┬─────────────┘     └──────────────┬──────────────┘
            │                                  │
            └──────────►  outils dispersés  ◄──┘
                 téléphone, carnet, tableurs, réseaux sociaux
                               │
                               ▼
                 ┌──────────────────────────┐
                 │   L'Æntre Chats : un     │
                 │   seul outil pour tout   │
                 └──────────────────────────┘
```

L'application vise à :

- éviter les **surréservations** et fluidifier l'accueil ;
- **libérer du temps** à l'équipe pour s'occuper des chats et des clients ;
- donner plus de **visibilité aux chats adoptables**.

---

## Problématique

> Comment aider Pomme, gérante d'un bar à chats, à **gérer et organiser les réservations** de sa clientèle, pour éviter les conflits, réduire sa charge mentale et améliorer la satisfaction de ses clients ?

## Persona : Pomme

| | |
|---|---|
| **Âge** | 38 ans |
| **Rôle** | Gérante et fondatrice du bar à chats L'Æntre Chats |
| **Parcours** | Ancienne salariée en restauration, passionnée par la protection animale. A ouvert son café il y a 2 ans, en partenariat avec une association qui lui confie des chats à l'adoption. |
| **Aisance numérique** | Moyenne : smartphone et réseaux sociaux au quotidien, mais aucun outil dédié à la gestion de son commerce |

> « Je passe ma journée à courir entre le téléphone, le comptoir et les chats… et malgré ça, il y a toujours une réservation qui m'échappe. »

### Son quotidien

- Elle gère seule, ou avec un ou deux employés, l'accueil, le service, l'entretien et le soin des chats.
- Sa clientèle est **irrégulière** : calme en semaine, pics le week-end et pendant les vacances.
- Les réservations arrivent **par téléphone**, souvent pendant le service, et sont notées sur un carnet papier.
- Le nombre de places est limité, pour le confort des chats comme des clients.

### Ses frustrations

- **Conflits de réservation** : deux groupes sur la même table au même créneau.
- **Interruptions constantes** : décrocher en plein service ralentit l'accueil.
- **Charge mentale** : la peur permanente d'avoir oublié une réservation.
- **Clients insatisfaits** : attente, places indisponibles, mauvais avis en ligne.
- **Inquiétude pour l'avenir** : si la clientèle se détourne, c'est le commerce, et donc la mission pour les chats, qui est en jeu.

### Son besoin

Un **moyen simple et fiable** de gérer et d'organiser les réservations de ses clients.

---

## Risques identifiés

| Risque | Probabilité | Impact | Parade |
|---|---|---|---|
| Les clients continuent de réserver par téléphone | Élevée | Élevé | Rendre la réservation en ligne plus rapide qu'un appel (peu d'étapes, pas de compte obligatoire) ; permettre à Pomme de saisir elle-même les réservations téléphoniques |
| Des conflits de réservation persistent | Moyenne | Élevé | Bloquer un créneau dès qu'il est réservé ; vérifier la disponibilité **côté serveur** au moment de la validation |
| L'outil est trop compliqué pour Pomme | Moyenne | Élevé | Interface simple, centrée sur ses tâches réelles ; tester les maquettes avec une personne extérieure au groupe avant de développer |

---

📁 Sources dans le dépôt (branche `dev`) : `build/dossier/Section-1/`, `build/dossier/Section-3.1/`, `build/dossier/Section-3.2/`
