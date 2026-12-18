
**Projet :** application web de gestion associative  
**Association :** Le Cré'Acteur, Saint-Gelais (près de Niort)  
**Périmètre du dossier :** Sprint 1, analyse, organisation et conception  
**Statut :** document de synthèse de travail ; périmètre et compte rendu corrigé en attente de validation formelle du client.

> **Lecture du dossier :** les constats issus de l'entretien sont distingués des propositions de l'équipe. Aucun chiffrage, rôle nominatif, calendrier confirmé ou accord client n'est supposé acquis.

## 1. Contexte, besoins et diagnostic initial

L'association propose des activités, met des salles à disposition et prête du matériel. Elle gère principalement ses activités, inscriptions, réservations et prêts dans des fichiers Excel. Tous les bénévoles peuvent actuellement modifier ou supprimer des informations sans restriction, ce qui entraîne des risques d'erreur et de perte de données.

### Difficultés constatées

- **Droits d'accès :** modifications et suppressions possibles sans habilitation différenciée.
- **Réservations :** plusieurs activités peuvent utiliser la même salle au même créneau ; une personne peut être planifiée à deux endroits à la fois.
- **Inscriptions :** risque de dépassement de la capacité propre à chaque activité.
- **Matériel :** emprunts et retours consignés manuellement, avec risque d'oubli.
- **Bénévoles :** disponibilités difficiles à coordonner.
- **Communication :** demandes reçues par téléphone ou courriel parfois non suivies.

### Objectifs recherchés

1. Centraliser les activités, demandes, inscriptions et réservations.
2. Sécuriser les opérations selon les responsabilités des utilisateurs.
3. Empêcher les conflits de réservation et les dépassements de capacité.
4. Permettre une utilisation simple sur smartphone, y compris avec assistance d'un bénévole.
5. Prévoir une solution évolutive et peu coûteuse à maintenir.

### Utilisateurs identifiés

| Profil | Besoins et responsabilités connus |
|---|---|
| **Participants / extérieurs** | Consulter les activités, s'inscrire, soumettre une demande de réservation d'espace et éventuellement une demande de prêt de matériel. |
| **Bénévoles** | Gérer les activités dont ils sont responsables, inscrire des participants, vérifier leurs informations (notamment le département), gérer certains prêts et validations selon habilitation. |
| **Anciens** | Bénévoles disposant de droits supplémentaires pour examiner, accepter ou refuser certaines activités et demandes extérieures. |

**À préciser :** la matrice exacte des permissions ; tous les bénévoles n'auront pas les mêmes droits.

### Contraintes et besoins non fonctionnels

| Contrainte | Conséquence attendue |
|---|---|
| Budget limité | Maîtriser développement, hébergement et maintenance. |
| Pas de personne dédiée à la maintenance informatique | Favoriser simplicité, fiabilité et interventions limitées. |
| Accessibilité d'usage | Interface compréhensible par les personnes peu à l'aise avec le numérique. |
| Mobilité | Interface utilisable sur smartphone. |
| Sécurité | Contrôle des accès et des modifications par rôle. |
| Fiabilité | Contrôles de saisie et détection des conflits de réservation. |
| Évolutivité | Ajouter des fonctionnalités dans des versions ultérieures. |

### Diagnostic : charges, coûts, moyens et risques

**État actuel : diagnostic fonctionnel établi, diagnostic quantitatif à compléter.** Aucun montant de budget, taux journalier, durée de développement ni effectif projet confirmé n'est fourni. Il serait trompeur de les présenter comme estimés.

| Dimension | État / travail restant |
|---|---|
| Charge | Découper les User Stories en tâches, estimer leur complexité au Planning Poker, puis estimer la charge en jours selon la capacité réelle de l'équipe. Les Story Points ne sont pas directement des jours. |
| Coûts | Chiffrer conception, développement, hébergement, sauvegardes et maintenance ; faire confirmer le budget disponible. |
| Ressources humaines | Identifier les membres de l'équipe, leurs disponibilités et leurs responsabilités Scrum. Le client intervient pour clarifications et validations. |
| Ressources matérielles | Fichiers Excel existants, postes de travail, smartphones de test, dépôt GitHub et GitHub Projects ; hébergement et environnement cible à définir. |
| Risque : accès trop larges | Définir une matrice de droits, puis tester les autorisations. |
| Risque : conflits de salles | Définir les règles de disponibilité et de priorité des activités internes. |
| Risque : besoins incomplets | Faire valider le compte rendu et les critères d'acceptation. |
| Risque : périmètre trop vaste | Prioriser une première version et reporter les fonctionnalités secondaires. |
| Risque : maintenance difficile | Privilégier une architecture simple, documentée et exploitable par l'association. |

## 2. Compte rendu de l'entretien client et validation

**Objet :** recueil et analyse des besoins pour le Sprint 1.  
**État :** le client a considéré le premier compte rendu globalement conforme, sous réserve de six corrections, désormais intégrées. **La version corrigée attend encore une validation formelle.** Aucune preuve d'envoi de cette version corrigée n'est fournie.

### Six corrections demandées par le client

1. Employer le terme **« Anciens »** et préciser leurs responsabilités.
2. Permettre l'inscription depuis un **smartphone** et l'inscription assistée par un bénévole.
3. Laisser le **bénévole responsable** fixer la capacité maximale de son activité.
4. Inclure la **validation des demandes de réservation** dans la première version.
5. Distinguer **réservations internes** et **demandes extérieures**.
6. Préciser qu'une **demande extérieure n'est pas une réservation confirmée** avant acceptation.

### Règles métier recueillies

- Chaque activité possède sa capacité maximale définie par son bénévole responsable ; aucune capacité commune n'est imposée.
- Les activités internes de l'association sont prioritaires pour les espaces.
- Les personnes et associations extérieures déposent une **demande**, examinée par l'association, notamment les Anciens habilités.
- Les prêts de matériel sont surtout liés aux activités internes. Les bénévoles notent aujourd'hui le **nom, l'adresse électronique et le numéro de téléphone** des emprunteurs dans un formulaire.
- Un planning de disponibilités des bénévoles, éventuellement à cases à cocher, a été évoqué mais n'est pas prioritaire.

### Questions ouvertes à faire confirmer

1. Toutes les inscriptions nécessitent-elles validation, ou seulement certaines ?
2. Une activité peut-elle être sans limite de participants ?
3. En cas d'activité complète, faut-il bloquer l'inscription ou proposer une liste d'attente ?
4. Comment arbitrer un conflit entre deux activités internes ?
5. Quels droits distinguent précisément bénévoles et Anciens ?
6. Qui peut valider et suivre les prêts de matériel ?
7. Un compte utilisateur est-il obligatoire pour s'inscrire ?
8. Comment notifier l'acceptation ou le refus d'une demande ?
9. Quel budget et quelles modalités de maintenance sont acceptables ?
10. Quelles fonctionnalités exactes sont validées pour la première version ?

**Action à tracer :** transmettre la version corrigée au client, conserver la preuve d'envoi et enregistrer sa validation ou ses nouvelles remarques.

## 3. Choix de méthode : approche agile et Scrum

Les règles de gestion sont encore partiellement ouvertes, le budget est contraint et le client doit valider progressivement les choix. Une approche **agile** permet de clarifier et reprioriser les besoins au fil des retours.

| Méthode | Intérêt | Limite dans ce contexte |
|---|---|---|
| **Cycle en V** | Phases et livrables structurés. | Changements de besoins plus coûteux après validation initiale. |
| **Kanban seul** | Visualisation et flux de tâches simples. | Ne définit pas à lui seul les rôles, événements et engagements de sprint. |
| **Scrum (retenu)** | Sprints, Product Backlog, objectifs, Review et Retrospective facilitant les retours réguliers. | Nécessite des disponibilités et une discipline d'équipe. |

**Justification :** Scrum structure l'analyse et la conception du Sprint 1, puis les développements incrémentaux. **GitHub Projects en Kanban** reste un outil de visualisation compatible avec Scrum ; ce n'est pas une méthode concurrente imposée.

### Rôles Scrum à attribuer nominativement

| Rôle | Responsabilité | Affectation |
|---|---|---|
| **Product Owner** | Ordonner le Product Backlog, clarifier la valeur et les priorités, dialoguer avec le client. | **À renseigner** |
| **Scrum Master** | Faciliter les événements, aider à lever les obstacles et veiller au cadre Scrum. | **À renseigner** |
| **Developers / équipe de réalisation** | Estimer, concevoir, produire et vérifier les livrables du sprint ; organiser le travail. | **Membres à renseigner** |
| **Client / représentants de l'association** | Exprimer les besoins et donner un retour sur les propositions ; leur rôle ne remplace pas automatiquement celui du Product Owner. | **Interlocuteurs à confirmer** |

## 4. Product Backlog proposé

**Statut : proposition de priorisation, non encore approuvée.** Les critères ci-dessous sont des critères d'acceptation initiaux à affiner avec le client. Les estimations en Story Points restent à réaliser.

| ID | Priorité | User Story | Critères d'acceptation proposés | Points |
|---|---|---|---|---|
| US01 | Haute | En tant que participant, je veux consulter les activités pour choisir celle qui m'intéresse. | Liste des activités accessible ; informations essentielles visibles. | À estimer |
| US02 | Haute | En tant que participant, je veux m'inscrire depuis mon smartphone pour participer à une activité. | Formulaire utilisable sur mobile ; inscription enregistrée ; règle de validation à confirmer. | À estimer |
| US03 | Haute | En tant que bénévole habilité, je veux inscrire un participant pour l'aider dans sa démarche. | Inscription possible par un bénévole ; informations du participant vérifiables, notamment son département. | À estimer |
| US04 | Haute | En tant que bénévole responsable, je veux créer et gérer mon activité et sa capacité maximale. | Activité enregistrée ; capacité définie par son responsable ; dépassement empêché selon règle à valider. | À estimer |
| US05 | Haute | En tant que bénévole habilité, je veux réserver une salle pour une activité interne sans conflit. | Disponibilité vérifiée ; doublon de salle et créneau empêché ; priorité interne respectée. | À estimer |
| US06 | Haute | En tant qu'utilisateur extérieur, je veux soumettre une demande de salle pour qu'elle soit examinée. | Demande enregistrée avec statut « en attente » ; aucune réservation confirmée automatiquement. | À estimer |
| US07 | Haute | En tant qu'Ancien habilité, je veux accepter ou refuser une demande extérieure. | Décision enregistrée ; statut actualisé ; contrôle de disponibilité avant confirmation. | À estimer |
| US08 | Haute | En tant que responsable habilité, je veux gérer les permissions pour limiter les modifications. | Accès différenciés ; action non autorisée bloquée ; matrice des droits à valider. | À estimer |
| US09 | Haute, à préciser | En tant que bénévole habilité, je veux valider ou refuser une inscription lorsque nécessaire. | Décision enregistrée ; cas nécessitant validation à définir. | À estimer |
| US10 | Moyenne, optionnelle V1 | En tant qu'utilisateur extérieur, je veux demander un prêt de matériel. | Demande enregistrée ; règles d'éligibilité et de validation à préciser. | À estimer |
| US11 | Moyenne, optionnelle V1 | En tant que bénévole habilité, je veux suivre les prêts et retours de matériel. | Emprunteur identifiable ; matériel et état du prêt suivis ; permissions à définir. | À estimer |
| US12 | Basse, ultérieure | En tant que bénévole, je veux renseigner mes disponibilités. | Disponibilités saisissables et consultables ; modalités à définir. | À estimer |

## 5. Sprint 1 : objectif et Sprint Backlog de conception

**Objectif proposé du Sprint 1 :** produire une compréhension partagée et validable des besoins, un backlog priorisé et les principaux éléments de conception, **sans développer toute l'application**.

| Travail prévu | Livrable attendu | État documentaire |
|---|---|---|
| Analyser les fichiers Excel et mener l'entretien | Besoins et contraintes | Compte rendu disponible ; analyse détaillée des Excel non jointe |
| Consolider les retours du client | Compte rendu corrigé | Rédigé ; validation formelle en attente |
| Organiser Scrum et attribuer les rôles | Répartition des responsabilités | Cadre proposé ; noms manquants |
| Construire et prioriser les User Stories | Product Backlog avec critères | Proposition dans ce dossier ; à estimer et valider |
| Préparer le Sprint Planning | Conducteur d'animation | Disponible ci-dessous |
| Concevoir les interactions | Diagramme général de cas d'utilisation | Schéma original inséré ci-dessous |
| Concevoir les données et la solution | Modèle de données, architecture, autres UML et maquettes | Non fournis |
| Présenter les choix au client | Sprint Review et décisions | À planifier et tracer |

**Attention :** ce tableau est un **Sprint Backlog proposé**, pas la preuve d'un engagement d'équipe ni d'une exécution terminée.

## 6. Événements Scrum et conducteurs d'animation

| Événement | Objectif | Participants principaux | Planification |
|---|---|---|---|
| Sprint Planning | Fixer l'objectif et sélectionner le travail du sprint. | Équipe Scrum | Conducteur d'1 h ci-dessous ; date à fixer |
| Daily Scrum | Inspecter l'avancement vers l'objectif et adapter le plan. | Developers | Créneau quotidien à fixer ; 15 min maximum |
| Sprint Review | Présenter les travaux de conception, recueillir les retours et adapter le backlog. | Équipe Scrum et client invité | Date et disponibilité client à confirmer |
| Sprint Retrospective | Identifier les améliorations de collaboration et de méthode. | Équipe Scrum | Fin de sprint ; date à fixer |

### Conducteur détaillé : Sprint Planning avec Planning Poker (1 heure)

| Étape | Animation | Participants | Durée |
|---|---|---|---|
| 1. Introduction | Présenter objectifs du sprint et déroulement. | Toute l'équipe | **5 min** |
| 2. Présentation du backlog | Lire et expliquer les User Stories. | Product Owner et équipe | **10 min** |
| 3. Planning Poker | Chacun estime la complexité avec des cartes ; discuter les écarts. | Toute l'équipe | **25 min** |
| 4. Sélection des tâches | Choisir les User Stories selon priorité et capacité réelle. | Toute l'équipe | **15 min** |
| 5. Conclusion | Valider le Sprint Backlog et rappeler l'objectif. | Toute l'équipe | **5 min** |

**Préparation :** backlog accessible, critères d'acceptation lisibles, cartes de Planning Poker et disponibilités de l'équipe connues. **Sorties :** estimations, objectif de sprint, Sprint Backlog et décisions tracées.

### Conducteurs complémentaires proposés (à préparer / adapter)

- **Daily Scrum :** inspecter la progression vers l'objectif, identifier les obstacles et adapter le plan de travail (15 min maximum).
- **Sprint Review :** rappeler l'objectif, montrer le compte rendu corrigé, le backlog, le diagramme et les choix de conception ; demander au client ses corrections et décisions ; consigner les changements.
- **Sprint Retrospective :** relever ce qui a fonctionné, ce qui a bloqué et décider de 1 à 3 améliorations avec responsables et échéances.

**Calendrier :** aucun calendrier partagé ni confirmation des disponibilités du client n'est joint. À créer et à conserver comme preuve, en particulier pour la Review et les points de validation.

## 7. Suivi et indicateurs de pilotage

**Outil retenu : GitHub Projects**, avec un tableau **Kanban** pour visualiser les tâches à réaliser, en cours et terminées. Les User Stories sont estimées au **Planning Poker**.

**Indicateurs retenus :**

1. Nombre de tâches terminées.
2. Nombre de tâches restantes.
3. Nombre de Story Points réalisés.
4. Pourcentage d'avancement du sprint.

**Calcul proposé :** avancement des tâches = (tâches terminées / tâches prévues) × 100, avec périmètre de référence explicité. Le suivi des Story Points peut être présenté séparément pour éviter de confondre tâches et complexité.

**Traçabilité :** conserver les décisions dans les **issues GitHub**, les estimations et l'historique des modifications du tableau. Pour chaque changement de backlog, noter date, motif, décision et auteur. Aucun relevé chiffré d'avancement n'est fourni à ce stade.

## 8. Diagramme général de cas d'utilisation

Le schéma fourni présente les acteurs **Extérieur**, **Bénévole** et **Ancien**, avec une spécialisation d'Ancien à partir de Bénévole. Il représente notamment :

- **Extérieur :** réserver une place pour une activité ; soumettre une demande d'activité ; soumettre une demande de réservation de matériel.
- **Bénévole :** soumettre des réservations ; gérer les réservations ; créer une activité, liée à la réservation d'une salle.
- **Ancien :** gérer les activités ; gérer le matériel ; valider la création d'activité ; valider l'emprunt de matériel.

### Diagramme original fourni

![Diagramme général de cas d’utilisation du Cré’Acteur, image originale non modifiée](image.png)

> **Image conservée à l’identique.** Pour l’afficher dans un lecteur Markdown, placer `image.png` dans le même dossier que ce fichier `.md`.

## 9. Sprint Review et Sprint Retrospective

### Sprint Review : présentation à préparer

**Démonstration attendue au client :** synthèse des besoins et corrections, Product Backlog priorisé, cas d'utilisation, choix d'architecture, modèle de données et maquettes lorsqu'ils seront disponibles. **Décisions à recueillir :** règles métier ouvertes, droits, périmètre de V1 et corrections de conception.

**Statut :** aucune Review tenue ni validation de conception n'est attestée dans les documents.

### Sprint Retrospective : bilan à préparer

Questions de bilan : qualité des échanges avec le client, clarté des User Stories, efficacité du Planning Poker, visibilité des tâches dans GitHub Projects, gestion des blocages. Consigner des actions d'amélioration avec responsable et échéance.

**Statut :** aucun compte rendu de Retrospective n'est fourni.

## 10. Correspondance avec les 10 critères d'évaluation

| # | Critère | Couverture du dossier | Reste à produire / prouver |
|---|---|---|---|
| 1 | Besoins, utilisateurs et contraintes identifiés | **Bien couvert** | Compléter avec l'analyse des fichiers Excel si demandée. |
| 2 | Compte rendu synthétique transmis et validé | **Partiel** | Preuve d'envoi et validation formelle de la version corrigée. |
| 3 | Diagnostic : objectifs, charge, coûts, ressources, risques | **Partiel** | Chiffrer charge/coûts, confirmer moyens et responsables. |
| 4 | Agile et Scrum justifiés et comparés | **Couvert dans ce dossier** | Faire entériner le choix par l'équipe. |
| 5 | Rôles et responsabilités définis | **Partiel** | Affectation nominative et accord de chaque membre. |
| 6 | Product Backlog et Sprint Backlog cohérents | **Proposition structurée** | Estimation, arbitrage et validation des stories et du sprint. |
| 7 | Événements, calendrier, disponibilités, conducteurs | **Partiel** | Calendrier partagé, disponibilités client et conducteurs complets. |
| 8 | Outils, indicateurs et historique | **Bien documenté** | Captures / exports du tableau et historique réel des décisions. |
| 9 | Review et Retrospective | **À réaliser** | Tenir les événements et conserver les comptes rendus. |
| 10 | Diagramme général des cas d'utilisation | **Fourni, à améliorer** | Mettre à jour le diagramme selon l'entretien et valider l'UML. |

## 11. Prochaines actions prioritaires

1. Obtenir la **validation formelle** du compte rendu corrigé et conserver la preuve de transmission.
2. Confirmer les **règles métier ouvertes** et la liste des fonctionnalités de V1.
3. Affecter les **rôles Scrum** aux personnes réelles et partager le calendrier.
4. Estimer les User Stories, vérifier la capacité de l'équipe et figer l'objectif du Sprint 1.
5. Compléter le **diagnostic chiffré** (charge, coûts, moyens) et la conception (architecture, modèle de données, maquettes).
6. Corriger le **diagramme de cas d'utilisation**, puis organiser la Review et la Retrospective avec comptes rendus.
