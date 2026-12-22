# Note de cadrage — Plateforme de Covoiturage au Maroc

## 1. Contexte et objectif

### 1.1. Contexte

Au Maroc, les déplacements entre les différentes villes représentent un besoin régulier pour les étudiants, les salariés et les voyageurs.

Pour effectuer ces déplacements, les utilisateurs peuvent recourir à différents moyens de transport, notamment les autocars, les trains et les taxis. Cependant, ces solutions peuvent présenter certaines contraintes liées au coût du transport, aux horaires fixes, aux temps d'attente et à la disponibilité des moyens de déplacement.

Certains voyageurs doivent également se déplacer vers une gare routière ou un point de départ pour réserver leur trajet ou accéder à leur moyen de transport.

Parallèlement, certains conducteurs effectuent des déplacements avec des places libres dans leurs véhicules. Le covoiturage représente ainsi une alternative permettant de mutualiser les déplacements, de partager les frais de transport et d'offrir davantage de flexibilité aux voyageurs.

Dans ce contexte, une plateforme web accessible depuis un téléphone permettrait de simplifier l'organisation des déplacements et la mise en relation des passagers et des conducteurs.

### 1.2. Problématique

Au Maroc, les passagers peuvent rencontrer plusieurs difficultés lors de leurs déplacements :

- Le coût élevé de certains moyens de transport.
- La dépendance aux horaires fixes des transports traditionnels.
- Les déplacements nécessaires vers les gares routières ou les points de départ.
- Les temps d'attente avant le départ.
- Le manque de flexibilité dans le choix des horaires et des lieux de départ.
- La difficulté à trouver un conducteur effectuant un trajet correspondant à leurs besoins.
- La dispersion des offres et des demandes de covoiturage sur différents canaux de communication.
- L'absence de suivi structuré des demandes de trajet, des réservations et des places disponibles lorsque les échanges se font de manière informelle.

De leur côté, certains conducteurs effectuent des déplacements avec des places libres sans disposer d'un moyen adapté pour identifier les passagers ayant des besoins de déplacement similaires.

Ces difficultés peuvent entraîner une perte de temps, des dépenses supplémentaires, un manque de flexibilité et une mauvaise exploitation des places disponibles dans les véhicules.

**Question centrale :**

Comment mettre en place une plateforme de covoiturage centralisée au Maroc permettant aux passagers d'organiser leurs déplacements directement depuis leur téléphone, aux conducteurs de répondre à leurs demandes et aux utilisateurs de partager leurs trajets de manière flexible, économique, organisée et sécurisée ?

### 1.3. Objectif principal

Concevoir et développer une plateforme web de covoiturage permettant de faciliter les déplacements entre les villes marocaines en proposant une solution de transport flexible, économique et accessible depuis un téléphone.

La plateforme permet aux passagers de créer des demandes de trajet selon leurs besoins et aux conducteurs de les consulter, de les accepter ou de les refuser.

Une fois un trajet confirmé, les autres passagers peuvent rechercher ce trajet et réserver les places disponibles.

### 1.4. Objectifs spécifiques

- Faciliter la création des demandes de trajet par les passagers.
- Simplifier la mise en relation des passagers et des conducteurs.
- Permettre aux conducteurs de traiter les demandes de trajet.
- Faciliter la recherche des trajets confirmés.
- Assurer la gestion des réservations et des places disponibles.
- Favoriser le partage des frais de déplacement.
- Réduire les contraintes liées aux horaires fixes et aux temps d'attente.
- Offrir davantage de flexibilité dans le choix des horaires et des lieux de départ.
- Permettre aux utilisateurs d'organiser leurs déplacements directement depuis leur téléphone.
- Centraliser la supervision de la plateforme dans un espace d'administration.
- Proposer une application web responsive, intuitive et sécurisée.

## 2. Objectifs SMART

- **Spécifique :** Développer une application web de covoiturage au Maroc permettant aux passagers d'organiser leurs déplacements depuis leur téléphone, de créer des demandes de trajet, aux conducteurs de traiter ces demandes et aux autres passagers de réserver les places disponibles sur les trajets confirmés.

- **Mesurable :** Valider les trois rôles principaux (Passager, Conducteur et Administrateur), couvrir au moins cinq villes marocaines avec des données de démonstration et vérifier l'ensemble des fonctionnalités prioritaires à travers des tests automatisés et des critères d'acceptation.

- **Atteignable :** Développer la plateforme progressivement en divisant le projet en plusieurs Sprints, en priorisant les fonctionnalités essentielles et en validant chaque incrément avant de poursuivre le développement.

- **Réaliste :** Utiliser des technologies adaptées aux compétences acquises et aux ressources disponibles : PHP, Laravel, MySQL, Blade, Tailwind CSS, JavaScript, PHPUnit et Git, en adoptant une architecture MVC + Service.

- **Temporel :** Finaliser le cadrage, l'analyse, la conception et la préparation du socle technique pendant le Sprint 0, puis développer et valider progressivement les fonctionnalités métier durant les Sprints suivants, selon le calendrier pédagogique.

## 3. Périmètre du projet (In-Scope / Out-of-Scope)

### 3.1. In-Scope (Inclus dans le projet)

#### Passager

- Inscription et authentification.
- Gestion du profil personnel.
- Création, modification et annulation de ses demandes de trajet.
- Consultation du statut de ses demandes.
- Recherche des trajets confirmés selon la ville de départ, la destination et la date.
- Consultation des détails d'un trajet.
- Réservation des places disponibles.
- Consultation du statut et annulation de ses réservations.

#### Conducteur

- Inscription et authentification.
- Gestion du profil personnel.
- Enregistrement et gestion de son véhicule.
- Consultation des demandes de trajet créées par les passagers.
- Consultation des détails des demandes.
- Acceptation ou refus des demandes de trajet.
- Consultation des réservations reçues.
- Acceptation ou refus des réservations.

#### Administrateur

- Authentification à l'espace d'administration.
- Consultation du tableau de bord.
- Gestion des comptes des passagers et des conducteurs.
- Activation et désactivation des comptes utilisateurs.
- Supervision des véhicules enregistrés.
- Supervision des demandes de trajet et des trajets confirmés.
- Supervision des réservations.
- Consultation des statistiques globales de la plateforme.

#### Gestion métier

- Gestion des villes marocaines.
- Gestion des statuts des demandes de trajet.
- Gestion des statuts des réservations.
- Gestion du nombre de places disponibles.
- Prévention des réservations dépassant la capacité du véhicule.
- Gestion des droits d'accès selon le rôle de l'utilisateur.

#### Qualité et aspects techniques

- Architecture MVC + Service.
- Base de données relationnelle MySQL.
- Interface web responsive.
- Validation des données.
- Sécurisation des accès.
- Tests unitaires et tests fonctionnels automatisés.

### 3.2. Out-of-Scope (Exclu dans cette version)

- Application mobile native Android et iOS.
- Paiement en ligne.
- Messagerie instantanée entre les passagers et les conducteurs.
- Géolocalisation et suivi GPS en temps réel.
- Système de notation et d'avis des utilisateurs.
- Réservation de trajets internationaux.
- Calcul automatique des itinéraires.
- Création de trajets à l'initiative des conducteurs.