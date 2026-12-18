# Compte-rendu - Le Cré'Acteur Application

**Projet :** Développement d'une application web pour Le Cré'Acteur  
**Association :** Le Cré'Acteur  
**Localisation :** Saint-Gelais, près de Niort  
**Objet :** Recueil et analyse des besoins  
**Cadre :** Sprint 1, analyse des besoins  
**Statut :** Version corrigée après les remarques du client, en attente de validation formelle

## 1. Contexte du projet

Le Cré'Acteur propose des activités, met des espaces à disposition et organise des prêts de matériel. L'association utilise principalement des fichiers Excel pour gérer les activités, les inscriptions, les réservations et les prêts.

Cette organisation présente des limites concernant les droits d'accès, la fiabilité des données et le suivi des demandes. L'association souhaite une application web centralisée, simple à utiliser et adaptée aux smartphones.

## 2. Problèmes rencontrés

Le principal problème concerne la gestion des fichiers Excel : tous les bénévoles peuvent actuellement modifier ou supprimer des informations sans restriction. Cela expose l'association aux erreurs de saisie et aux suppressions accidentelles.

La gestion des réservations pose également problème : plusieurs activités peuvent prévoir la même salle sur un créneau identique, et une personne peut être planifiée à deux endroits simultanément. Le suivi manuel des prêts de matériel et des demandes reçues par téléphone ou courriel peut aussi entraîner des oublis.

**Besoins identifiés :** sécuriser les modifications, centraliser les demandes et prévenir les conflits de planning.

## 3. Utilisateurs et gestion des droits

Trois profils principaux ont été identifiés :

- **Participants et utilisateurs extérieurs :** consulter les activités, s'inscrire, soumettre une demande de réservation d'espace et, éventuellement, demander un prêt de matériel.
- **Bénévoles :** gérer les activités relevant de leur responsabilité, inscrire des participants, vérifier les informations des inscrits (notamment leur département) et, selon leurs habilitations, gérer les prêts de matériel et certaines validations.
- **Anciens :** bénévoles disposant de responsabilités supplémentaires, notamment pour examiner, accepter ou refuser certaines activités et les demandes de réservation extérieures.

Tous les bénévoles n'auront pas nécessairement les mêmes droits. Le détail des permissions reste à préciser avec le client.

## 4. Fonctionnalités attendues

Le client a cité :

1. **Consultation des activités et inscriptions :** permettre aux utilisateurs de consulter les activités et de s'y inscrire.
2. **Réservation des espaces :** permettre aux personnes et associations extérieures de soumettre des demandes, soumises à validation par l'association.
3. **Demande de prêt de matériel :** permettre aux particuliers de faire une demande. Cette fonctionnalité est souhaitée, mais reste optionnelle pour la première version.

### 4.1. Inscriptions aux activités

Les participants doivent pouvoir s'inscrire eux-mêmes depuis leur smartphone. Les bénévoles doivent également pouvoir inscrire les personnes moins à l'aise avec les outils numériques.

**Besoin identifié :** proposer une inscription autonome ou assistée par un bénévole.

### 4.2. Capacité des activités

Il n'existe pas de capacité maximale commune à toutes les activités. Chaque bénévole responsable définit la capacité maximale de son activité. L'application devra prendre en compte cette limite afin d'éviter les dépassements.

**Point à préciser :** le comportement exact lorsque la capacité est atteinte (blocage des inscriptions, liste d'attente ou autre solution).

### 4.3. Réservation des espaces

Les activités organisées par Le Cré'Acteur sont prioritaires dans l'utilisation des espaces. L'application devra vérifier les disponibilités pour éviter les doubles réservations internes.

Les particuliers et associations extérieures pourront uniquement **soumettre une demande** de réservation, et non réserver directement. Cette demande devra être examinée et validée par l'association, notamment par les Anciens habilités.

**Besoins identifiés :** distinguer réservations internes et demandes extérieures, contrôler les disponibilités et gérer les validations.

### 4.4. Prêts de matériel

Les prêts sont aujourd'hui principalement liés aux activités de l'association. Les bénévoles consignent manuellement les coordonnées des emprunteurs dans un formulaire : nom, adresse électronique et numéro de téléphone.

L'association ne dispose pas encore de solution adaptée aux demandes extérieures. Une fonctionnalité pourrait centraliser les demandes et suivre les emprunts et retours, mais les règles de gestion restent à définir avec le client.

### 4.5. Disponibilités des bénévoles

Un planning simple, par exemple avec des cases à cocher, a été évoqué pour recueillir les disponibilités des bénévoles. Cette fonctionnalité n'est toutefois **pas prioritaire** pour la première version et pourra être étudiée ultérieurement.

## 5. Contraintes du projet

L'association dispose d'un budget limité et d'aucune personne dédiée à la maintenance informatique. La solution devra donc être simple, fiable, facile à maintenir et peu coûteuse à exploiter.

| Contrainte | Besoin non fonctionnel |
|---|---|
| Accessibilité | Interface compréhensible, y compris pour les personnes peu à l'aise avec le numérique. |
| Compatibilité mobile | Utilisation possible depuis un smartphone. |
| Sécurité | Droits d'accès adaptés aux responsabilités. |
| Fiabilité | Limitation des erreurs de saisie et prévention des conflits de réservation. |
| Maintenabilité | Maintenance simple, sans interventions techniques fréquentes. |
| Budget | Coûts de développement, d'hébergement et de maintenance maîtrisés. |
| Évolutivité | Possibilité d'ajouter des fonctionnalités dans les versions suivantes. |

## 6. Périmètre de la première version

Le client souhaite une première version fonctionnelle centrée sur les besoins essentiels.

**Fonctionnalités prioritaires proposées :**

- Consulter les activités et s'y inscrire.
- Permettre à un bénévole d'inscrire un participant.
- Gérer les activités et définir leur capacité maximale.
- Valider ou refuser les inscriptions, selon les règles à préciser.
- Gérer les réservations liées aux activités de l'association.
- Soumettre, examiner, accepter ou refuser les demandes de réservation extérieures.
- Prévenir les conflits de réservation.
- Gérer les rôles et les permissions.

**Fonctionnalités optionnelles pour cette version :**

- Demandes de prêt de matériel.
- Validation ou refus des demandes de prêt.
- Suivi des emprunts et des retours.

**Fonctionnalités envisagées ultérieurement :**

- Saisie des disponibilités des bénévoles.
- Planning des bénévoles.

Ce périmètre constitue une **proposition à confirmer avec le client**.

## 7. Synthèse des besoins fonctionnels et priorités

| Domaine | Besoins identifiés | Priorité proposée |
|---|---|---|
| Activités et inscriptions | Consulter les activités, inscrire les participants et définir les capacités maximales. | Haute |
| Réservations | Consulter les disponibilités, éviter les conflits et valider les demandes extérieures. | Haute |
| Utilisateurs | Définir les profils et gérer les permissions. | Haute |
| Matériel | Enregistrer les demandes et suivre les prêts et retours. | Moyenne |
| Bénévoles | Renseigner et consulter les disponibilités. | Basse |

Ces priorités devront être confirmées lors de la validation du Product Backlog.

## 8. Points restant à clarifier

| Sujet | Question à clarifier |
|---|---|
| Inscriptions | Toutes les inscriptions nécessitent-elles une validation ou seulement certaines ? |
| Capacité | Une activité peut-elle ne pas avoir de limite de participants ? |
| Activités complètes | Faut-il bloquer les inscriptions ou prévoir une liste d'attente ? |
| Réservations | Comment arbitrer un conflit entre deux activités internes ? |
| Permissions | Quels droits précis distinguent les bénévoles des Anciens ? |
| Matériel | Quels bénévoles peuvent valider et suivre les prêts ? |
| Comptes | Un participant doit-il posséder un compte pour s'inscrire ? |
| Notifications | Comment informer les utilisateurs de l'acceptation ou du refus d'une demande ? |

Ces réponses permettront de préciser les règles métier et les User Stories.

## 9. Organisation du Sprint 1

Le projet est organisé selon la méthode agile Scrum. Le premier sprint est consacré à l'analyse des besoins, à l'organisation du projet et à la conception de l'application.

**Analyse des besoins :** étudier les fichiers Excel, réaliser l'entretien, identifier les difficultés et formaliser les besoins fonctionnels et non fonctionnels.

**Organisation du projet :** définir les rôles Scrum, créer le Product Backlog, prioriser les User Stories et organiser le suivi des tâches.

**Conception :** préparer les diagrammes UML, identifier les acteurs et leurs interactions, concevoir le modèle de données, définir l'architecture et réaliser les premières maquettes.

**Validation client :** présenter les propositions, recueillir les remarques, ajuster la conception et faire confirmer le périmètre des étapes suivantes.

## 10. Retour et validation du client

Le client a indiqué que le premier compte rendu correspondait globalement aux échanges, tout en demandant six précisions :

| Sujet | Correction intégrée |
|---|---|
| Profils | Utiliser « Anciens » et préciser leurs responsabilités. |
| Inscriptions | Prévoir l'inscription sur smartphone et l'accompagnement par les bénévoles. |
| Capacité | Confier la définition de la capacité maximale au bénévole responsable de l'activité. |
| Première version | Inclure la validation des demandes de réservation. |
| Réservations | Distinguer réservations internes et demandes extérieures. |
| Validation | Préciser qu'une demande extérieure ne constitue pas une réservation confirmée. |

Le premier compte rendu a été validé **sous réserve de ces corrections**, désormais intégrées. La validation formelle de la présente version corrigée et des choix de conception reste à effectuer.

## 11. Conclusion

L'entretien a permis d'identifier les difficultés liées aux fichiers Excel, aux inscriptions, aux réservations et au suivi du matériel. L'application envisagée doit centraliser les informations, sécuriser les accès et simplifier les démarches des participants, bénévoles et Anciens.

Compte tenu des contraintes budgétaires et de maintenance, le développement devra être progressif. Ce compte rendu corrigé constitue une base pour la préparation du Product Backlog, la rédaction des User Stories et la conception de l'application au cours du Sprint 1.
