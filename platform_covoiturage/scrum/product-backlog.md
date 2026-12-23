# Product Backlog — Plateforme de Covoiturage

## 1. Règles du Backlog

Le Product Backlog regroupe les fonctionnalités nécessaires à la réalisation de la plateforme de covoiturage au Maroc.

### Documents de référence

- [Vision du produit](../docs/produit/vision-produit.md)
- [Personas](../docs/analyse/personas.md)
- [Note de cadrage](../docs/cadrage/note-cadrage.md)

### Format des User Stories

Chaque User Story respecte le format suivant :

> En tant que [Persona], je veux [Action] afin de [Bénéfice].

Les User Stories respectent les critères INVEST :

- **Independent** : indépendante.
- **Negotiable** : négociable.
- **Valuable** : apporte de la valeur.
- **Estimable** : estimable.
- **Small** : suffisamment petite.
- **Testable** : testable.

### Priorisation MoSCoW

| Priorité | Description |
|---|---|
| Must Have | Fonctionnalité indispensable au MVP. |
| Should Have | Fonctionnalité importante, mais non indispensable au MVP. |
| Could Have | Fonctionnalité complémentaire. |
| Won't Have | Fonctionnalité exclue du périmètre actuel. |

### Estimation

Les User Stories sont estimées en Story Points selon la suite de Fibonacci : 1, 2, 3, 5, 8, 13.

Les estimations initiales seront affinées lors du Sprint Planning.

## 2. Grands Blocs (Epics)

| ID | Epic | Description |
|---|---|---|
| EP-01 | Authentification et profils | Gestion des comptes et des modes passager et conducteur. |
| EP-02 | Gestion du véhicule | Enregistrement, consultation et modification du véhicule. |
| EP-03 | Demandes et gestion des trajets | Création, acceptation, suivi et expiration des demandes. |
| EP-04 | Tarification et négociation | Estimation des prix, négociation et tarification dégressive. |
| EP-05 | Recherche et réservation | Recherche des trajets confirmés et réservation des places. |
| EP-06 | Annulation et recalcul du prix | Gestion des annulations et ajustement des tarifs. |
| EP-07 | Administration | Supervision des utilisateurs, véhicules, trajets et réservations. |

## 3. Liste des User Stories (MoSCoW)

### 3.1. Must Have

#### Epic 1 — Authentification et profils

**US-01 — Créer un compte**

- Epic : EP-01
- Points : 3
- User Story : En tant que visiteur, je veux créer un compte afin d'accéder aux services de la plateforme.

Critères d'acceptation :

- L'utilisateur peut renseigner ses informations personnelles.
- L'adresse e-mail doit être unique.
- Le mot de passe est stocké de manière sécurisée.
- Le mode passager est disponible après inscription.

**US-02 — Activer le mode conducteur**

- Epic : EP-01
- Points : 5
- User Story : En tant que passager, je veux demander l'activation du mode conducteur afin de pouvoir accepter des demandes de trajet.

Critères d'acceptation :

- L'utilisateur conserve le même compte.
- Le conducteur doit satisfaire aux conditions légales d'éligibilité.
- Le permis de conduire, la carte grise et l'assurance sont obligatoires.
- L'activation nécessite une validation administrative.
- Le mode conducteur reste inaccessible avant validation.

**US-03 — Se connecter et se déconnecter**

- Epic : EP-01
- Points : 3
- User Story : En tant qu'utilisateur, je veux me connecter et me déconnecter afin d'accéder à mon espace personnel de manière sécurisée.

Critères d'acceptation :

- Les identifiants sont vérifiés.
- Les identifiants incorrects génèrent un message d'erreur.
- La déconnexion met fin à la session.

**US-05 — Gérer les accès et les modes utilisateur**

- Epic : EP-01
- Points : 5
- User Story : En tant qu'utilisateur, je veux accéder aux fonctionnalités correspondant à mon mode afin d'utiliser la plateforme selon mes besoins.

Critères d'acceptation :

- Un compte peut disposer des modes passager et conducteur.
- Le changement de mode ne nécessite pas la création d'un nouveau compte.
- Le mode conducteur doit être validé.
- L'espace administrateur est distinct et protégé.
- Les autorisations sont vérifiées côté serveur.

#### Epic 2 — Gestion du véhicule

**US-07 — Enregistrer un véhicule**

- Epic : EP-02
- Points : 3
- User Story : En tant que conducteur, je veux enregistrer mon véhicule afin de pouvoir effectuer des trajets.

Critères d'acceptation :

- Le conducteur renseigne les caractéristiques du véhicule.
- Le nombre de places passagers est obligatoire.
- Un conducteur ne peut disposer que d'un seul véhicule actif.
- Les informations et documents nécessaires sont vérifiés.

**US-08 — Consulter mon véhicule**

- Epic : EP-02
- Points : 2
- User Story : En tant que conducteur, je veux consulter les informations de mon véhicule afin de vérifier leur exactitude.

Critères d'acceptation :

- Les caractéristiques du véhicule sont affichées.
- Le conducteur peut consulter le statut de vérification.

**US-09 — Modifier mon véhicule**

- Epic : EP-02
- Points : 3
- User Story : En tant que conducteur, je veux modifier les informations de mon véhicule afin de les maintenir à jour.

Critères d'acceptation :

- Seul le propriétaire peut modifier son véhicule.
- Les nouvelles informations sont validées.
- Les modifications ne doivent pas compromettre les engagements des trajets confirmés.

#### Epic 3 — Demandes et gestion des trajets

**US-11 — Créer une demande de trajet**

- Epic : EP-03
- Points : 5
- User Story : En tant que passager, je veux créer une demande de trajet afin de trouver un conducteur correspondant à mes besoins.

Critères d'acceptation :

- Le passager sélectionne une ville de départ et une ville de destination au Maroc.
- Il renseigne la date, l'heure et le lieu de rendez-vous proposé.
- Il propose un prix.
- La date et l'heure doivent être futures.
- La demande possède initialement le statut `pending`.
- Une demande en attente est visible par son créateur et les conducteurs autorisés.

**US-12 — Consulter mes demandes**

- Epic : EP-03
- Points : 3
- User Story : En tant que passager, je veux consulter mes demandes afin de suivre leur évolution.

Critères d'acceptation :

- Le passager consulte uniquement ses propres demandes.
- Le statut de chaque demande est affiché.
- Les anciennes demandes restent accessibles dans son historique.

**US-13 — Modifier une demande en attente**

- Epic : EP-03
- Points : 3
- User Story : En tant que passager, je veux modifier une demande en attente afin d'adapter mon trajet à mes besoins.

Critères d'acceptation :

- Seul le créateur peut modifier sa demande.
- La demande doit être en attente et non expirée.
- Les nouvelles informations doivent être valides.
- Les propositions liées à des conditions modifiées doivent être réexaminées.

**US-14 — Consulter les demandes disponibles**

- Epic : EP-03
- Points : 3
- User Story : En tant que conducteur, je veux consulter les demandes disponibles afin de trouver des trajets qui me conviennent.

Critères d'acceptation :

- Seules les demandes en attente et non expirées sont affichées.
- Les demandes confirmées, annulées ou expirées sont exclues.

**US-15 — Consulter les détails d'une demande**

- Epic : EP-03
- Points : 2
- User Story : En tant que conducteur, je veux consulter les détails d'une demande afin de décider si elle me convient.

Critères d'acceptation :

- Le départ, la destination, la date, l'heure, le lieu de rendez-vous et le prix sont affichés.
- Le conducteur peut accepter, refuser ou proposer un autre prix.

**US-16 — Accepter ou refuser une demande**

- Epic : EP-03
- Points : 5
- User Story : En tant que conducteur, je veux accepter ou refuser une demande afin de sélectionner les trajets qui me conviennent.

Critères d'acceptation :

- Le conducteur doit être autorisé à effectuer des trajets.
- Une demande ne peut être attribuée qu'à un seul conducteur.
- Le premier traitement valide d'une acceptation confirme le trajet.
- Le refus d'un conducteur ne ferme pas la demande aux autres conducteurs.
- En cas d'acceptations simultanées, une seule peut réussir.
- Les autres conducteurs sont informés de l'indisponibilité de la demande.
- Le trajet confirmé devient accessible dans la recherche des passagers.
- Le passager créateur occupe une place.
- L'intégrité des données est garantie côté serveur par un mécanisme de concurrence adapté.

**US-17 — Consulter mes trajets confirmés**

- Epic : EP-03
- Points : 3
- User Story : En tant que conducteur, je veux consulter mes trajets confirmés afin d'organiser mes déplacements.

Critères d'acceptation :

- Le conducteur consulte les trajets qui lui sont attribués.
- Les informations du trajet et les places disponibles sont affichées.

**US-18 — Terminer un trajet**

- Epic : EP-03
- Points : 3
- User Story : En tant que conducteur, je veux marquer un trajet comme terminé afin de clôturer son cycle de vie.

Critères d'acceptation :

- Seul le conducteur associé au trajet peut le terminer.
- Le trajet doit être confirmé et avoir été réalisé.
- Son statut devient `completed`.
- Le trajet reste accessible dans l'historique.

**US-19 — Expirer automatiquement les demandes**

- Epic : EP-03
- Points : 3
- User Story : En tant que passager, je veux que mes demandes non acceptées expirent automatiquement afin de ne conserver que les demandes encore pertinentes.

Critères d'acceptation :

- Une demande non acceptée expire lorsque sa date et son heure de départ sont atteintes.
- Son statut devient `expired`.
- Elle disparaît des demandes disponibles.
- Elle reste accessible dans l'historique du passager.
- Une demande expirée ne peut plus être acceptée.

#### Epic 4 — Tarification et négociation

**US-20 — Calculer un prix indicatif**

- Epic : EP-04
- Points : 8
- User Story : En tant que passager, je veux obtenir une estimation du prix afin de proposer un montant cohérent pour mon trajet.

Critères d'acceptation :

- L'estimation tient compte de la distance, du coût du carburant et d'une consommation de référence.
- Les frais supplémentaires applicables peuvent être pris en compte.
- Le prix affiché reste indicatif.
- Les paramètres de calcul sont configurables.
- Les sources de données et la formule exacte doivent être définies avant l'implémentation.

**US-21 — Proposer un prix**

- Epic : EP-04
- Points : 3
- User Story : En tant que passager, je veux proposer mon propre prix afin d'adapter le trajet à mon budget.

Critères d'acceptation :

- Le passager peut modifier le prix indicatif avant publication.
- Le montant doit être valide et positif.
- Le prix proposé est visible par les conducteurs.

**US-22 — Envoyer une contre-proposition**

- Epic : EP-04
- Points : 5
- User Story : En tant que conducteur, je veux proposer un autre prix afin de négocier les conditions financières du trajet.

Critères d'acceptation :

- La demande doit être en attente et non expirée.
- Un conducteur peut envoyer une contre-proposition par demande.
- Plusieurs conducteurs peuvent envoyer des propositions simultanément.
- Une contre-proposition ne confirme pas automatiquement le trajet.

**US-23 — Consulter les contre-propositions**

- Epic : EP-04
- Points : 3
- User Story : En tant que passager, je veux consulter les propositions reçues afin de comparer les offres des conducteurs.

Critères d'acceptation :

- Les propositions reçues sont affichées.
- Le prix et les informations utiles du conducteur sont visibles.
- Le statut de chaque proposition est indiqué.

**US-24 — Accepter ou refuser une contre-proposition**

- Epic : EP-04
- Points : 5
- User Story : En tant que passager, je veux accepter ou refuser une contre-proposition afin de choisir les conditions qui me conviennent.

Critères d'acceptation :

- Le passager peut accepter ou refuser chaque proposition disponible.
- L'acceptation confirme le trajet avec le conducteur sélectionné.
- Le prix accepté devient le prix de référence du trajet.
- Les autres propositions sont automatiquement fermées.
- Le refus d'une proposition laisse la demande disponible.
- Une acceptation directe du prix initial par un conducteur ferme également les autres propositions.
- Une seule confirmation peut réussir en cas d'opérations concurrentes.

**US-25 — Calculer le tarif dégressif**

- Epic : EP-04
- Points : 5
- User Story : En tant que passager, je veux bénéficier d'une réduction lorsque le trajet est partagé afin de diminuer mes frais de déplacement.

Critères d'acceptation :

- Le calcul repose sur le prix de référence convenu.
- Seuls les passagers confirmés sont pris en compte.
- Le tarif individuel diminue selon le nombre de passagers.
- Les coefficients sont configurables.
- Le montant actualisé est communiqué aux passagers concernés.

Barème initial proposé pour les réservations individuelles :

| Passagers | Coefficient | Réduction | Prix individuel pour 90 DH | Total |
|---|---:|---:|---:|---:|
| 1 | 1,00 | 0 % | 90 DH | 90 DH |
| 2 | 0,70 | 30 % | 63 DH | 126 DH |
| 3 | 0,60 | 40 % | 54 DH | 162 DH |
| 4 | 0,50 | 50 % | 45 DH | 180 DH |

Ce barème doit respecter les frais réels du trajet et la réglementation applicable. Son articulation avec les réservations de groupe reste à préciser.

#### Epic 5 — Recherche et réservation

**US-26 — Rechercher des trajets confirmés**

- Epic : EP-05
- Points : 5
- User Story : En tant que passager, je veux rechercher des trajets confirmés afin de trouver un déplacement correspondant à mes besoins.

Critères d'acceptation :

- Seuls les trajets confirmés, futurs et disposant de places libres sont proposés à la réservation.
- Les demandes en attente ne sont pas affichées.

**US-27 — Filtrer les trajets**

- Epic : EP-05
- Points : 3
- User Story : En tant que passager, je veux filtrer les trajets afin de trouver rapidement un déplacement adapté.

Critères d'acceptation :

- La recherche peut être filtrée par ville de départ, destination et date.
- Les résultats correspondent aux critères sélectionnés.
- Un message est affiché lorsqu'aucun trajet ne correspond.

**US-28 — Consulter les détails d'un trajet**

- Epic : EP-05
- Points : 3
- User Story : En tant que passager, je veux consulter les détails d'un trajet afin de décider si je souhaite réserver.

Critères d'acceptation :

- Les informations du trajet sont affichées.
- Le prix et les places disponibles sont indiqués.
- Les informations utiles du conducteur et du véhicule sont accessibles sans divulguer de documents confidentiels.

**US-29 — Réserver des places**

- Epic : EP-05
- Points : 5
- User Story : En tant que passager, je veux réserver une ou plusieurs places afin de voyager seul ou en groupe.

Critères d'acceptation :

- Une réservation peut concerner plusieurs personnes.
- Une seule réservation est créée pour le groupe.
- Le nombre de places demandé ne dépasse pas la capacité disponible au moment de la demande.
- La réservation possède initialement le statut `pending`.
- Les places ne sont pas bloquées avant acceptation du conducteur.
- Le prix applicable est affiché avant validation.

Règle initiale de tarification d'une réservation de groupe, pour un prix de référence de 90 DH :

| Nombre de personnes | Prix total de la réservation |
|---|---:|
| 1 | 90 DH |
| 2 | 90 DH |
| 3 | 90 DH |
| 4 | 100 DH |

Le supplément de 10 DH s'applique à une réservation de quatre personnes, sous réserve de capacité suffisante.

**US-30 — Accepter ou refuser une réservation**

- Epic : EP-05
- Points : 5
- User Story : En tant que conducteur, je veux accepter ou refuser les réservations afin de gérer les passagers de mon trajet.

Critères d'acceptation :

- Seul le conducteur associé au trajet peut traiter ses réservations.
- Le nombre de places disponibles est vérifié au moment de l'acceptation.
- Une réservation de groupe est acceptée ou refusée dans son intégralité.
- Une réservation acceptée diminue le nombre de places disponibles.
- Une réservation refusée ne modifie pas la capacité.
- Une réservation ne peut être acceptée si les places sont insuffisantes.
- Les acceptations concurrentes ne peuvent pas provoquer de surbooking.

**US-31 — Consulter mes réservations**

- Epic : EP-05
- Points : 3
- User Story : En tant que passager, je veux consulter mes réservations afin de suivre leur état.

Critères d'acceptation :

- Le passager consulte uniquement ses propres réservations.
- Le statut, le nombre de places et le prix sont affichés.
- Les anciennes réservations restent accessibles dans l'historique.

**US-32 — Vérifier les places disponibles**

- Epic : EP-05
- Points : 5
- User Story : En tant qu'utilisateur, je veux connaître les places réellement disponibles afin d'éviter les réservations impossibles.

Critères d'acceptation :

- La capacité maximale dépend du véhicule.
- Le passager créateur occupe une place.
- Seules les réservations acceptées occupent des places supplémentaires.
- Le nombre de places disponibles ne peut jamais être négatif.
- La capacité est vérifiée côté serveur.
- Des tests de concurrence vérifient l'impossibilité d'un surbooking.

#### Epic 6 — Annulation et recalcul du prix

**US-33 — Annuler une demande de trajet**

- Epic : EP-06
- Points : 3
- User Story : En tant que passager, je veux annuler une demande en attente afin de supprimer un déplacement devenu inutile.

Critères d'acceptation :

- Seul le créateur peut annuler sa demande.
- Le statut devient `cancelled`.
- La demande n'est plus disponible pour les conducteurs.
- Les contre-propositions associées sont fermées.
- La demande reste dans l'historique.

**US-34 — Annuler une réservation**

- Epic : EP-06
- Points : 3
- User Story : En tant que passager, je veux annuler une réservation afin de libérer les places que je n'utiliserai plus.

Critères d'acceptation :

- Seul le propriétaire peut annuler sa réservation.
- Les places précédemment confirmées sont libérées.
- Une réservation en attente annulée ne modifie pas la capacité.
- Le statut devient `cancelled`.
- Le conducteur est informé.

**US-35 — Annuler un trajet confirmé**

- Epic : EP-06
- Points : 5
- User Story : En tant que conducteur, je veux annuler un trajet confirmé afin de signaler mon indisponibilité.

Critères d'acceptation :

- Seul le conducteur associé peut annuler le trajet.
- Les réservations associées sont annulées.
- Les passagers concernés sont informés.
- Si la date de départ n'est pas atteinte, la demande originale revient au statut `pending`.
- La demande redevient disponible pour les autres conducteurs.
- Si la date est dépassée, la demande devient `expired`.
- L'historique de l'annulation est conservé.

**US-36 — Recalculer le tarif après annulation**

- Epic : EP-06
- Points : 5
- User Story : En tant que passager, je veux connaître le nouveau tarif après une annulation afin d'être informé de toute modification du prix.

Critères d'acceptation :

- Le nombre de passagers confirmés est actualisé.
- Le tarif applicable est recalculé selon les règles de tarification.
- L'ancien et le nouveau tarif sont conservés.
- Les passagers concernés sont informés.
- Une augmentation ne doit pas être imposée sans accord.

**US-37 — Accepter ou refuser le nouveau tarif**

- Epic : EP-06
- Points : 5
- User Story : En tant que passager, je veux accepter ou refuser un nouveau tarif afin de conserver le contrôle de mon budget.

Critères d'acceptation :

- Le nouveau tarif est présenté clairement.
- Le passager peut accepter le nouveau montant.
- Le passager peut refuser et annuler sans frais.
- Une nouvelle annulation déclenche, si nécessaire, un nouveau calcul.

**US-38 — Informer les utilisateurs concernés**

- Epic : EP-06
- Points : 3
- User Story : En tant qu'utilisateur, je veux être informé des changements concernant mes trajets afin de suivre leur évolution.

Critères d'acceptation :

- Les acceptations, refus, annulations et changements de tarif génèrent une notification interne.
- Les notifications concernent uniquement les utilisateurs impliqués.
- Les informations sensibles ne sont pas exposées.

#### Epic 7 — Administration

**US-39 — Accéder au dashboard administrateur**

- Epic : EP-07
- Points : 5
- User Story : En tant qu'administrateur, je veux accéder à un tableau de bord afin de superviser la plateforme.

Critères d'acceptation :

- L'accès est réservé aux administrateurs authentifiés.
- Les principaux indicateurs sont affichés.
- Les différents modules de gestion sont accessibles.

**US-40 — Consulter les utilisateurs**

- Epic : EP-07
- Points : 3
- User Story : En tant qu'administrateur, je veux consulter les utilisateurs afin de superviser les comptes de la plateforme.

Critères d'acceptation :

- Les utilisateurs et leurs statuts sont affichés.
- Les modes passager et conducteur sont identifiables.
- Les informations confidentielles sont protégées.

**US-41 — Vérifier les profils conducteurs**

- Epic : EP-07
- Points : 5
- User Story : En tant qu'administrateur, je veux vérifier les documents des conducteurs afin de renforcer la sécurité et la confiance sur la plateforme.

Critères d'acceptation :

- L'administrateur consulte les demandes d'activation.
- Le permis, la carte grise et l'assurance sont vérifiés.
- Les conditions légales d'éligibilité sont contrôlées.
- L'administrateur peut accepter ou refuser une demande.
- Un refus peut être accompagné d'un motif.
- Le conducteur est informé de la décision.
- Les documents sont accessibles uniquement aux personnes autorisées.

**US-42 — Suspendre ou réactiver un compte**

- Epic : EP-07
- Points : 3
- User Story : En tant qu'administrateur, je veux suspendre ou réactiver un compte afin de protéger le bon fonctionnement de la plateforme.

Critères d'acceptation :

- L'administrateur peut modifier le statut d'un compte.
- Un compte suspendu ne peut plus effectuer de nouvelles opérations.
- Les engagements existants sont traités sans compromettre les utilisateurs concernés.
- L'action administrative est enregistrée.

**US-43 — Consulter les véhicules**

- Epic : EP-07
- Points : 3
- User Story : En tant qu'administrateur, je veux consulter les véhicules enregistrés afin de superviser leur conformité.

Critères d'acceptation :

- Les véhicules et leurs propriétaires sont identifiables.
- Les caractéristiques et statuts de vérification sont affichés.
- Les documents confidentiels restent protégés.

**US-44 — Consulter les trajets**

- Epic : EP-07
- Points : 3
- User Story : En tant qu'administrateur, je veux consulter les trajets afin de superviser l'activité de la plateforme.

Critères d'acceptation :

- Les trajets et leurs statuts sont affichés.
- Les informations utiles à la supervision sont accessibles.
- L'administrateur ne crée pas et n'accepte pas de trajet à la place des utilisateurs.

**US-45 — Consulter les réservations**

- Epic : EP-07
- Points : 3
- User Story : En tant qu'administrateur, je veux consulter les réservations afin de suivre l'activité des passagers et des conducteurs.

Critères d'acceptation :

- Les réservations et leurs statuts sont affichés.
- Le nombre de places réservées est visible.
- L'administrateur ne réserve pas de places à la place des passagers.

**US-46 — Consulter les statistiques**

- Epic : EP-07
- Points : 5
- User Story : En tant qu'administrateur, je veux consulter les statistiques afin d'évaluer l'activité de la plateforme.

Critères d'acceptation :

- Le nombre de passagers et de conducteurs est affiché.
- Le nombre de trajets et de réservations est affiché.
- Les statistiques sont calculées à partir des données réelles.
- Les trajets confirmés, terminés, annulés et expirés peuvent être distingués.

### 3.2. Should Have

**US-04 — Modifier mon profil**

- Epic : EP-01
- Points : 3
- User Story : En tant qu'utilisateur, je veux modifier mes informations personnelles afin de maintenir mon profil à jour.

Critères d'acceptation :

- L'utilisateur peut modifier ses propres informations autorisées.
- Les nouvelles informations sont validées.
- Les informations nécessitant une vérification administrative ne peuvent pas contourner cette vérification.

**US-06 — Réinitialiser mon mot de passe**

- Epic : EP-01
- Points : 3
- User Story : En tant qu'utilisateur, je veux réinitialiser mon mot de passe afin de récupérer l'accès à mon compte.

Critères d'acceptation :

- La réinitialisation utilise un mécanisme sécurisé.
- Le lien ou jeton possède une durée de validité limitée.
- Le nouveau mot de passe respecte les règles de sécurité.

**US-10 — Remplacer mon véhicule**

- Epic : EP-02
- Points : 3
- User Story : En tant que conducteur, je veux remplacer mon véhicule afin de continuer à utiliser la plateforme lorsque je change de voiture.

Critères d'acceptation :

- Un seul véhicule reste actif à la fois.
- Le nouveau véhicule doit être vérifié.
- Les engagements associés aux trajets existants doivent être préservés.

**US-47 — Gérer les villes**

- Epic : EP-07
- Points : 3
- User Story : En tant qu'administrateur, je veux gérer les villes disponibles afin de maintenir les données géographiques de la plateforme.

Critères d'acceptation :

- Les villes marocaines peuvent être ajoutées ou modifiées.
- Les doublons sont évités.
- Une ville associée à des trajets existants ne doit pas être supprimée de manière destructive.

### 3.3. Could Have

Fonctionnalités complémentaires proposées pour une évolution ultérieure :

- Exporter les statistiques administratives.
- Ajouter des filtres avancés dans les interfaces de gestion.
- Personnaliser les préférences de notification.

Ces fonctionnalités ne sont pas intégrées aux 47 User Stories initiales.

### 3.4. Won't Have

Les fonctionnalités suivantes sont exclues du périmètre actuel :

- Application mobile native.
- Paiement en ligne.
- Messagerie instantanée.
- Géolocalisation GPS en temps réel.
- Système de notation et d'avis.
- Trajets internationaux.
- Création de trajets à l'initiative des conducteurs.
- Calcul automatique d'itinéraires détaillés.

L'estimation de distance nécessaire au prix indicatif reste dans le périmètre.

### 3.5. Synthèse du Product Backlog

| Priorité | Nombre de User Stories | Story Points |
|---|---:|---:|
| Must Have | 43 | 164 |
| Should Have | 4 | 12 |
| **Total** | **47** | **176** |

### 3.6. Règles métier transversales

#### Cycle de vie d'une demande de trajet

| Statut | Description |
|---|---|
| `pending` | Demande en attente d'un conducteur. |
| `confirmed` | Demande acceptée et trajet confirmé. |
| `cancelled` | Demande annulée. |
| `expired` | Date de départ atteinte sans confirmation. |
| `completed` | Trajet réalisé et terminé. |

#### Cycle de vie d'une réservation

| Statut | Description |
|---|---|
| `pending` | Réservation en attente d'acceptation. |
| `accepted` | Réservation acceptée. |
| `rejected` | Réservation refusée. |
| `cancelled` | Réservation annulée. |

#### Intégrité des données

- Une demande ne peut être confirmée que par un seul conducteur.
- Les acceptations concurrentes doivent être traitées de manière atomique.
- Le nombre de places occupées ne doit jamais dépasser la capacité du véhicule.
- Les règles métier sont vérifiées côté serveur.
- Les transactions SQL et les mécanismes de verrouillage peuvent être utilisés pour garantir la cohérence des données.

#### Sécurité et confidentialité

- Les accès sont contrôlés selon les rôles et les autorisations.
- Les documents des conducteurs sont stockés de manière sécurisée.
- Les informations personnelles sont limitées aux besoins du service.
- Les lieux de rendez-vous doivent privilégier des espaces publics appropriés.
- Les conditions légales d'exploitation et de partage des frais au Maroc doivent être vérifiées avant le lancement.

#### Points à finaliser

- Formule exacte et sources de données du prix indicatif.
- Articulation entre la tarification individuelle dégressive et la tarification de groupe.
- Gestion des délais de réponse lors d'une modification du tarif.
- Gestion des engagements existants lors du remplacement d'un véhicule ou de la suspension d'un compte.
- Annulation du trajet confirmé à l'initiative du passager créateur.
- Validation finale des Story Points et des priorités pendant le Sprint Planning.

Le Product Backlog est évolutif et sera actualisé au fur et à mesure des Sprints.