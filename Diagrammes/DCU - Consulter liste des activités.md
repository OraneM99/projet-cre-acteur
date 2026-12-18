```plantuml
@startuml

left to right direction

actor "Bénévole" as Benevole

rectangle "Liste des activités" {

    usecase "Afficher la\nliste des\nactivités" as UC1

    usecase "Afficher noms" as UC2

    usecase "Afficher\ndescription" as UC3

    usecase "Afficher date" as UC4

    usecase "Afficher Lieu" as UC5

}

Benevole --> UC1

UC1 ..> UC2 : <<include>>

UC1 ..> UC3 : <<include>>

UC1 ..> UC4 : <<include>>

UC1 ..> UC5 : <<include>>

@enduml
```

