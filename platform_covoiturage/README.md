# Plateforme de Covoiturage au Maroc

## 1. Présentation du projet

La **Plateforme de Covoiturage au Maroc** est une application web permettant de mettre en relation des passagers souhaitant effectuer un déplacement et des conducteurs disposant de places libres dans leurs véhicules.

Les déplacements entre les villes marocaines peuvent présenter certaines difficultés, notamment les horaires fixes des transports traditionnels, les temps d'attente, les déplacements vers les gares routières et le coût du transport.

La plateforme propose une alternative flexible permettant aux passagers d'organiser leurs déplacements directement depuis leur téléphone, selon leurs besoins et leurs disponibilités.

Contrairement au fonctionnement classique du covoiturage, les demandes de trajet sont créées par les passagers. Les conducteurs peuvent consulter ces demandes et décider de les accepter ou de les refuser.

Une fois la demande acceptée par un conducteur, le trajet devient confirmé et accessible aux autres passagers, qui peuvent rechercher et réserver les places disponibles.

La plateforme couvre les différentes villes du Maroc et vise à faciliter les déplacements, à réduire les frais de transport, à limiter les temps d'attente et à encourager la mobilité collaborative.

## 2. Objectifs du projet

### Objectif principal

Développer une plateforme web de covoiturage permettant de faciliter les déplacements au Maroc grâce à la mise en relation des passagers et des conducteurs, en proposant une solution de transport flexible, économique et accessible depuis un téléphone.

### Objectifs spécifiques

- Permettre aux passagers de créer des demandes de trajet.
- Permettre aux conducteurs de consulter et de traiter les demandes de trajet.
- Faciliter la recherche des trajets confirmés.
- Permettre la réservation des places disponibles.
- Assurer une gestion efficace des trajets et des réservations.
- Réduire les frais de déplacement grâce au partage des coûts.
- Réduire les contraintes liées aux horaires fixes et aux temps d'attente.
- Offrir davantage de flexibilité dans le choix des horaires et des lieux de départ.
- Permettre aux utilisateurs d'organiser leurs déplacements directement depuis leur téléphone.
- Proposer une interface simple, intuitive et responsive.
- Centraliser la gestion de la plateforme dans un espace d'administration.

## 3. Acteurs et fonctionnalités

### Passager

- Créer un compte et se connecter.
- Créer une demande de trajet.
- Modifier ou annuler sa demande de trajet.
- Consulter le statut de ses demandes.
- Rechercher des trajets confirmés.
- Consulter les détails d'un trajet.
- Réserver une place disponible.
- Consulter et annuler ses réservations.

### Conducteur

- Créer un compte et se connecter.
- Ajouter un véhicule.
- Consulter les demandes de trajet des passagers.
- Consulter les détails des demandes de trajet.
- Accepter ou refuser une demande de trajet.
- Consulter les réservations reçues.
- Accepter ou refuser les réservations.

### Administrateur

- Se connecter à l'espace d'administration.
- Consulter le tableau de bord et les statistiques.
- Gérer les comptes des passagers et des conducteurs.
- Superviser les véhicules enregistrés.
- Superviser les demandes de trajet et les trajets confirmés.
- Superviser les réservations.

## 4. Fonctionnement général de la plateforme

1. Un passager crée une demande de trajet en précisant les informations nécessaires à son déplacement.
2. La demande possède initialement le statut « En attente » et n'est pas visible dans les résultats de recherche des autres passagers.
3. Les conducteurs consultent les demandes disponibles et leurs détails.
4. Lorsqu'un conducteur accepte une demande, le trajet devient confirmé.
5. Le trajet confirmé apparaît dans les résultats de recherche des autres passagers.
6. Les passagers peuvent réserver les places restantes.
7. Le conducteur accepte ou refuse les réservations reçues.
8. Chaque réservation acceptée réduit le nombre de places disponibles.
9. Lorsque toutes les places sont occupées, aucune nouvelle réservation ne peut être effectuée.

## 5. Points d'entrée — Sprint 0

### Cadrage et produit

- [Note de cadrage](./docs/cadrage/note-cadrage.md)
- [Stack technique](./docs/cadrage/stack-technique.md)
- [Vision produit](./docs/produit/vision-produit.md)
- [Product Backlog](./scrum/product-backlog.md)

### Analyse et conception

- [Empathie](./docs/analyse/empathie.md)
- [Personas](./docs/analyse/personas.md)
- [User Flow](./docs/conception/user-flow.md)
- [UI Kit](./docs/conception/ui-kit.md)
- [Maquette HTML responsive](./docs/conception/maquettes/index.html)

### Socle technique

- [Application Laravel](./src/)

### Revue et rétrospective

- [Procès-verbal de revue du Sprint 0](./sprints/pv-review-0.md)
- [Rétrospective du Sprint 0](./sprints/retrospective-0.md)

## 6. Stack technique

| Catégorie | Technologie |
|---|---|
| Langage Backend | PHP 8.5 |
| Framework Backend | Laravel 13 |
| Base de données | MySQL |
| ORM | Eloquent |
| Moteur de templates | Blade |
| Frontend | HTML5, JavaScript |
| Framework CSS | Tailwind CSS v4 |
| Tests automatisés | PHPUnit |
| Gestion des dépendances PHP | Composer |
| Gestion des dépendances Frontend | NPM |
| Gestion de versions | Git et GitHub |

## 7. Architecture de l'application

L'application adopte une architecture **MVC + Service** afin de séparer les responsabilités, de faciliter la maintenance du code et de favoriser sa testabilité.

- **Routes :** reçoivent les requêtes HTTP et les dirigent vers les contrôleurs appropriés.
- **Controllers :** traitent les requêtes et coordonnent les échanges avec les services et les vues.
- **Services :** centralisent la logique métier et les règles de gestion de l'application.
- **Models :** représentent les données et gèrent les interactions avec la base de données.
- **Views :** affichent les interfaces web destinées aux utilisateurs.
- **Tests :** vérifient automatiquement le bon fonctionnement des composants de l'application.

## 8. Organisation du projet

- `docs/cadrage/` : contexte, objectifs et choix techniques du projet.
- `docs/produit/` : vision et orientation du produit.
- `docs/analyse/` : analyse des besoins des utilisateurs.
- `docs/conception/` : parcours utilisateurs, UI Kit et maquettes.
- `scrum/` : Product Backlog et priorisation des fonctionnalités.
- `src/` : code source de l'application Laravel.
- `sprints/` : documents de suivi, de revue et de rétrospective.

## 9. Branche principale de travail

`sprint0`