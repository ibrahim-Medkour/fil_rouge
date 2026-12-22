# PV de Sprint Review 0 — covoiturage

Statut : préparation de revue. Date, participants et validation à renseigner lors de la réunion ; aucune décision collective n'est présumée.

Objectif : présenter le cadrage, la conception et le socle technique du projet fil rouge, puis recueillir les retours pour préparer le sprint suivant.

Éléments à présenter : cadrage et stack dans docs/cadrage/, vision dans docs/produit/, backlog dans scrum/, empathie et personas dans docs/analyse/, parcours, UI kit et maquette responsive dans docs/conception/. La maquette est une démonstration statique, non une application fonctionnelle.

Socle Laravel dans src/ : route /hello, contrôleur, vue et test associé. Deux schémas MySQL distincts ont été créés : covoiturage_sprint0 et covoiturage_sprint0_test.

Vérifications et limites : après génération de la clé d'application, php artisan test a donné 3 tests réussis et 4 assertions. Les identifiants MySQL doivent être complétés localement ; la connexion Laravel aux deux bases et les migrations restent à vérifier. Les personas et le parcours sont des hypothèses à confronter aux utilisateurs.

Retours et décisions : à recueillir en revue, avec les éléments acceptés ou à modifier, priorités, responsables et échéances. Aucun retour ni acceptation n'est encore enregistré.

Suite proposée : valider les besoins avec conducteurs et passagers, préciser les critères d'acceptation, tester la maquette au clavier et sur mobile, puis vérifier les accès aux bases et les migrations.