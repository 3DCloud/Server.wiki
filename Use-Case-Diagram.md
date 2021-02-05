![Primary Use Case Diagram](http://www.plantuml.com/plantuml/png/ZPAnRW8n38RtF8L76E01JkW4IxTALKzqToy-Y9euAEShvUrx0Wi5jmFpzt_M7yVRKR38bAABD0X8XX8EHm4V2lKIChlnA_092oR0NdBfv189y4nZJkHSi_CfS0EhLGkBdVTmAe65olAHl5FAttI7izS93eFIZq1dm1XlV5m-qjrdBWB8bnisj2C17GkZe4opxfhzIAKUdiyCGuWqmvhjJp6Zln85Lj96DTH2T_gFgOMiDycHM4AFGjKArkiMDDR0PaC_GkpRLXUeNBCF0RVe18jeYslEllOg1ExZv6asR7KhwMkjPV_dESl-crfsbhMg6veDkr6RjvVrXE8ClYblUaElo7YWH2n_FBDS5Lz29EWabrcpIdrWJyItn7vAyHS0)

## PlantUML
```
@startuml
left to right direction
skinparam actorStyle awesome

:Admin: --> (Add printer)
:Admin: --> (Remove printer)

:Staff: --> (View all prints)
:Staff: --> (Abort any print)
:Staff: --> (Set printer status)

:User: --> (View own files)
:User: --> (Upload file)
:User: --> (View own prints)
:User: --> (Abort own print)
:User: --> (View printers)
:User: --> (Authenticate)

:Staff: ..> :User: : <<extend>>
:Admin: ..> :Staff: : <<extend>>

(Start print) ..> (View own files) : <<include>>
(Abort own print) ..> (View own prints) : <<include>>
(View all prints) ..> (View own prints) : <<include>>
(Abort any print) ..> (View all prints) : <<include>>
(Add printer) ..> (View printers) : <<include>>
(Remove printer) ..> (View printers) : <<include>>

(View printers) ..> (Printer Management) : <<include>>

(View own files) ..> (File Storage) : <<include>>
(Upload file) ..> (File Storage) : <<include>>
@enduml
```