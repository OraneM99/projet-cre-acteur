```plantuml
@startuml

actor "Bénévole" as B

participant "Système" as S

database "Base de données" as DB

alt Créer une activité

    B -> S : Saisir nom, description, date et lieu

    B -> S : Valider la création

    S -> DB : Enregistrer l'activité

    DB --> S : Confirmation

    S --> B : Activité créée

else Modifier une activité

    B -> S : Sélectionner une activité

    S -> DB : Récupérer l'activité

    DB --> S : Informations de l'activité

    B -> S : Modifier les informations

    S -> DB : Enregistrer les modifications

    DB --> S : Confirmation

    S --> B : Activité modifiée

end

@enduml
```
