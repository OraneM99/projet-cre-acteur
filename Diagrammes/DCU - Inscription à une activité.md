
```plantuml
@startuml

left to right direction

skinparam packageStyle rectangle

actor "Participant" as P
actor "Bénévole" as B

rectangle "Le Cré'Acteur - Inscription à une activité" {

    usecase "S'inscrire à une activité" as UC01

    usecase "Sélectionner une activité" as UC02

    usecase "Saisir les informations\nnécessaires" as UC03
    
    usecase "Valider la demande d'inscription" as UC04

}

' Participant

P --> UC01
P --> UC02
P --> UC03

B --> UC04

@enduml
```

