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

# Plateforme de covoiturage au Maroc

![h:80](ofppt.png) ![h:80](solicode.png)

**Présentation du Sprint 0**

Medkour Ibrahim  
Encadrant : ES-Fouad ESSARAJ

---

## Remerciements

Je remercie mon encadrant et l’équipe pédagogique de Solicode pour leur accompagnement.

---

## Plan de présentation

1. Introduction, contexte et cadrage
2. Méthodologie de travail
3. Analyse des besoins et conception
4. Stack technique et architecture
5. UI Kit, maquette et réalisation
6. Review, rétrospective et conclusion

---

## Introduction

- Faciliter les déplacements entre les villes marocaines.
- Mettre en relation passagers et conducteurs.
- Proposer des trajets flexibles et économiques.

---

## Contexte du projet

- Horaires fixes et attente dans les transports traditionnels.
- Organisation informelle du covoiturage par téléphone.
- Besoin de flexibilité, de transparence et de confiance.

---

## Cadrage & vision produit

- **Objectif :** organiser et partager des trajets interurbains.
- **Périmètre :** plateforme web responsive au Maroc.
- **Piliers :** flexibilité, économie, simplicité, transparence et confiance.
- Paiement en ligne hors périmètre initial.

---

## Objectifs SMART

Objectifs proposés à six mois :

- 500 passagers et 100 conducteurs.
- 300 trajets.
- 90 % de satisfaction.
- Temps de chargement cible inférieur à 2 secondes.

---

## Méthode de travail

- **Scrum :** organisation en sprints.
- **2TUP :** branches fonctionnelle et technique.
- **Design Thinking :** conception centrée sur les utilisateurs.

---

## Scrum

![h:430](scrum.png)

---

## Processus 2TUP

![h:430](images.jpg)

---

## Design Thinking

![h:430](design_thinking.jpg)

---

## Branche fonctionnelle

- **Passager :** créer une demande, rechercher et réserver.
- **Conducteur :** accepter les demandes et gérer les réservations.
- **Administrateur :** vérifier les conducteurs et superviser la plateforme.

---

## Carte d’empathie

- **Passager :** veut économiser et choisir son horaire.
- **Conducteur :** veut partager ses frais et éviter les annulations.
- **Administrateur :** veut centraliser la supervision.

Analyse : Dit · Fait · Pense · Ressent.

---

## Personas

- **Youssef :** étudiant, recherche des trajets abordables.
- **Amine :** salarié motorisé, souhaite partager ses frais.
- **Karim :** administrateur, vérifie et supervise.

Profils fictifs à valider auprès des utilisateurs.

---

## Définition du problème

Comment faciliter les déplacements entre les villes marocaines selon les horaires et le budget des voyageurs, tout en renforçant la confiance ?

---

## Idéation

- Demandes de trajet créées par les passagers.
- Prix indicatif et négociation.
- Réservation individuelle ou en groupe.
- Tarif dégressif et conducteurs vérifiés.

---

## Product Backlog

**7 Epics · 47 User Stories · Priorisation MoSCoW**

- Authentification, profils et véhicules.
- Demandes de trajet, tarification et négociation.
- Recherche, réservation et annulation.
- Administration.

---

## Diagramme de cas d’utilisation

![h:420](mermaid-diagram.png)

---

## User Flow — Création d’un trajet

**Passager → Demande → Conducteur → Confirmation**

- Le passager propose un trajet et un prix.
- Le conducteur accepte ou propose un autre prix.
- Une seule acceptation valide confirme le trajet.
- Le trajet devient accessible aux autres passagers.

---

## User Flow — Réservation

**Recherche → Détails → Réservation → Décision**

- Le passager choisit le nombre de places.
- Le conducteur accepte ou refuse.
- Les places sont décomptées après acceptation.
- Le tarif est actualisé selon les règles applicables.

---

## Stack technologique

- **Backend :** PHP 8.5 · Laravel 13
- **Frontend :** Blade · Tailwind CSS · Preline UI · Vite
- **Base de données :** MySQL · Eloquent
- **Tests :** PHPUnit
- **Outils :** Git · GitHub · Mermaid

---

## Architecture MVC + Service

**Route → Controller → Service → Model → MySQL**

- Controller : traitement de la requête.
- Service : règles métier.
- Model : accès aux données.
- Blade : présentation de la réponse.

---

## Diagramme de classes

- Utilisateur, ProfilConducteur, Véhicule.
- DemandeTrajet, ContreProposition, Trajet.
- Réservation.

**Modèle conceptuel à valider :** attributs, relations et cardinalités.

---

## UI Kit & Design System

**Émeraude #047857 · Bleu nuit #0F172A · Blanc cassé #F8FAFC**

- Typographie Inter et approche Mobile First.
- Boutons, formulaires, cartes de trajet.
- Badges de statut et notifications.
- Contraste, focus et navigation accessibles.

---

## Maquette responsive

- Page d’accueil et formulaire de recherche.
- Cartes de trajets et détails.
- Navigation mobile et présentation du service.

**Prototype HTML / Tailwind / Preline** — validation à effectuer.

[Ouvrir la maquette](../docs/conception/maquettes/index.html)

---

## Réalisation — Sprint 0

- README, cadrage, stack et vision : rédigés.
- Backlog, empathie, personas : rédigés.
- User Flow, UI Kit et prototype : préparés.
- Laravel, MySQL, Hello World et PHPUnit : à réaliser.

---

## Sprint Review

- Vérifier les livrables et la maquette.
- Contrôler la Definition of Done.
- Valider le socle Laravel et les tests.

**Décision finale : en attente.**

---

## Sprint Retrospective

- **Points forts :** cadrage et parcours utilisateurs définis.
- **Difficultés :** tarification, capacité et concurrence.
- **Améliorations :** clarifier les règles, découper les tâches et tester dès le début.

Bilan préparatoire à confirmer lors de la cérémonie.

---

## Conclusion

- Vision et périmètre du produit définis.
- Conception centrée sur les utilisateurs.
- Prochaine étape : finaliser le socle technique.

**Merci pour votre attention.**
