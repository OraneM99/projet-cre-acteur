```plantuml
@startuml

left to right direction

actor "Bénévole" as B

rectangle "Système de gestion des activités" {

    usecase "Créer une activité" as UC1

    usecase "Modifier une activité" as UC2

    usecase "Saisir / modifier\nle nom" as UC3

    usecase "Saisir / modifier\nla description" as UC4

    usecase "Saisir / modifier\nla date" as UC5

    usecase "Saisir / modifier\nle lieu" as UC6

    B --> UC1

    B --> UC2

    UC1 ..> UC3 : <<include>>

    UC1 ..> UC4 : <<include>>

    UC1 ..> UC5 : <<include>>

    UC1 ..> UC6 : <<include>>

    UC2 ..> UC3 : <<include>>

    UC2 ..> UC4 : <<include>>

    UC2 ..> UC5 : <<include>>

    UC2 ..> UC6 : <<include>>

}

@enduml
```
