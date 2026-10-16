# Roadmap

```text
   Conception          V1                     Versions suivantes
 ─────────────●──────────────●────────────────────────────────────────►
   ✅ fait          🔄 en cours                       ⏳ prévu
```

## ✅ Conception

- [x] Idée du projet et problématique
- [x] Persona (Pomme) et identification des acteurs
- [x] User stories et critères d'acceptation
- [x] Priorisation MoSCoW
- [x] Maquettes et wireframes du parcours de réservation
- [x] Analyse des risques
- [x] Conventions d'équipe : ADR 001, 002, 003

## 🔄 V1 : réservation de tables et de salons

**Socle technique**

- [x] Initialisation du projet React + Vite
- [x] Serveur Express et middleware d'erreur
- [x] Connexion PostgreSQL (pool `pg`, variables d'environnement)
- [x] Conteneur PostgreSQL avec Docker
- [ ] Schéma de base de données (`migration_up.sql` / `migration_down.sql`)
- [ ] Données de test (`seed.sql`)

**Fonctionnalités**

- [ ] Réserver une table ou un salon depuis la page d'accueil
- [ ] Vérifier la disponibilité d'un créneau côté serveur (aucune double réservation)
- [ ] Consulter sa réservation
- [ ] Permettre à Pomme de saisir une réservation reçue par téléphone

**Qualité**

- [ ] Documentation de l'API avec Swagger
- [ ] Protection de la branche `main` sur GitHub
- [ ] Test des maquettes avec une personne extérieure à l'équipe

## ⏳ Versions suivantes

- [ ] Gestion des chats pensionnaires (fiches, page « Nos chats »)
- [ ] Planning des tâches de l'équipe et des bénévoles
- [ ] Espace client
- [ ] Parcours d'adoption
- [ ] Espace administrateur

## 💡 Pistes d'amélioration

- [ ] Vérification automatique des messages de commit (commitlint)
- [ ] Intégration continue : linter et tests à chaque Pull Request
- [ ] Prettier pour le formatage automatique
