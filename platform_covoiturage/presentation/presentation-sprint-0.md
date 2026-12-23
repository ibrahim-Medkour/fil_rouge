---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  section {
    font-family: "Aptos", "Segoe UI", sans-serif;
    background: #f8fafc;
    color: #0f172a;
    padding: 48px 64px;
  }
  h1, h2 { color: #047857; }
  h1 { font-size: 2.2em; }
  h2 { font-size: 1.8em; margin-bottom: 0.7em; }
  ul { font-size: 1.15em; line-height: 1.6; }
  strong { color: #047857; }
  section.title-slide { text-align: center; justify-content: center; }
  section.title-slide img { margin: 12px 20px; object-fit: contain; }
  section.image-only { text-align: center; padding: 24px; }
  section.image-only img { max-width: 96%; max-height: 75%; object-fit: contain; }
  section::after { color: #64748b; }
---

<!-- _class: title-slide -->
<!-- _paginate: false -->

![h:85](ofppt.png) ![h:85](solicode.png)

# Plateforme de covoiturage au Maroc


**Présentation du Sprint 0**

Medkour Ibrahim  
Encadrant : ES-Fouad ESSARAJ

---

## Remerciements

Je remercie mon encadrant et l'équipe pédagogique de Solicode pour leur accompagnement et leurs conseils.

---

## Introduction

- Faciliter les déplacements entre les villes marocaines.
- Mettre en relation passagers et conducteurs.
- Proposer une solution flexible, économique et simple.

---

## Contexte du projet

- Horaires fixes des transports traditionnels.
- Temps d'attente et frais de déplacement.
- Covoiturage souvent organisé par téléphone.
- Besoin de confiance et de transparence.

---

## Méthode de travail

- **Scrum :** organisation du projet en sprints.
- **2TUP :** séparation des besoins fonctionnels et techniques.
- **Design Thinking :** conception centrée sur l'utilisateur.

---

## Scrum

- Product Backlog et User Stories.
- Priorisation MoSCoW.
- Sprint Planning et suivi Kanban.
- Sprint Review et Retrospective.

---

## Processus 2TUP

- **Branche fonctionnelle :** besoins et règles métier.
- **Branche technique :** technologies et architecture.
- **Convergence :** conception et réalisation de la solution.

---

## Design Thinking

**Empathie → Définition → Idéation → Prototype → Test**

Comprendre les utilisateurs avant de développer la solution.

---

## Branche fonctionnelle

- **Passager :** demander un trajet et réserver des places.
- **Conducteur :** accepter les demandes et gérer les réservations.
- **Administrateur :** vérifier les conducteurs et superviser la plateforme.

---

## Carte d'empathie

- **Passager :** recherche flexibilité, économie et confiance.
- **Conducteur :** souhaite partager ses frais et organiser ses trajets.
- **Administrateur :** souhaite centraliser la supervision.

---

## Définition du problème

Comment permettre aux voyageurs de se déplacer entre les villes marocaines selon leurs horaires et leur budget, tout en renforçant la confiance entre passagers et conducteurs ?

---

## Idéation

- Demande de trajet créée par le passager.
- Prix indicatif et négociation.
- Réservation individuelle ou en groupe.
- Tarif dégressif selon le partage du trajet.
- Vérification des conducteurs.

---

## Cas d'utilisation

- **Passager :** créer une demande, rechercher, réserver, annuler.
- **Conducteur :** gérer son véhicule, accepter ou négocier, gérer les réservations.
- **Administrateur :** vérifier les documents, gérer les comptes, consulter les statistiques.

---

## Stack technologique

- **Backend :** PHP 8.5 · Laravel 13
- **Frontend :** Blade · Tailwind CSS · Preline UI · Vite
- **Base de données :** MySQL · Eloquent ORM
- **Tests :** PHPUnit
- **Versionnement :** Git · GitHub
- **Diagrammes :** Mermaid

---

## Architecture

**Route → Controller → Service → Model → MySQL**

- Controller : traitement des requêtes.
- Service : règles métier.
- Model : accès aux données avec Eloquent.
- View (Blade) : affichage de l'interface.

---

## Maquettes & UI Kit

- Identité : vert émeraude et bleu nuit.
- Interface responsive et Mobile First.
- Recherche de trajets et cartes de réservation.
- Prototype HTML / Tailwind CSS / Preline UI.

---

## Réalisation — Sprint 0

- Cadrage, vision et stack technique rédigés.
- Product Backlog : 7 Epics et 47 User Stories.
- Empathie, personas, User Flow et UI Kit rédigés.
- Maquette : prototype préparé, validation à effectuer.
- Laravel, MySQL et tests : à réaliser.

---

## Revue & Rétrospective

- Vérifier les livrables et la Definition of Done.
- Finaliser les règles métier de tarification.
- Préparer les tests et l'architecture du Sprint 1.
- Validation finale du Sprint 0 en attente.

---

## Conclusion

- Une vision produit et un périmètre définis.
- Une conception centrée sur les utilisateurs.
- Prochaine étape : finaliser le socle technique avant le développement métier.

**Merci pour votre attention.**
