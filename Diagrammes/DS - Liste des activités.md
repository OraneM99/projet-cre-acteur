
```plantuml

@startuml

title Consultation de la liste des activités

actor "Bénévole" as B

participant "Interface utilisateur" as I

participant "Système" as S

database "Base de données" as DB

B -> I : Demander la liste des activités

activate I

I -> S : getActivites()

activate S

S -> DB : Récupérer les activités

activate DB

DB --> S : Liste des activités

deactivate DB

loop Pour chaque activité

    S -> S : Récupérer le nom

    S -> S : Récupérer la description

    S -> S : Récupérer la date

    S -> S : Récupérer le lieu

end

S --> I : Liste des activités avec les informations

deactivate S

I --> B : Afficher la liste des activités

deactivate I

@enduml
```

