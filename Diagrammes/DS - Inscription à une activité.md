
```plantuml
@startuml

title Inscription à une activité

actor Participant

participant "Application" as App

database "Base de données" as BDD

== Sélection d'une activité et saisie des informations nécessaires ==

Participant -> App : Sélectionner une activité

App --> Participant : Afficher le formulaire d'inscription

Participant -> App : Saisir les informations nécessaires

Participant -> App : Soumettre la demande d'inscription

== Enregistrement de la demande et confirmation de prise en compte ==

App -> BDD : Enregistrer la demande d'inscription

BDD --> App : Confirmer l'enregistrement

App --> Participant : Confirmer la prise en compte de la demande

@enduml
```