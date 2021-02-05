![Primary Use Case Diagram](http://www.plantuml.com/plantuml/png/ZPBFJiCm3CRlUGeVsM5xW1wczS8D2L6DksdSBI9_giIbciJ3KqWGIQWejys_x_linZu5Hi-JqKBJmC0ElBfS6QJorBDoLeHNPKVqQ01xThxZcoR0cO8p94JJIgDi0_lz4UvQAM7qoZBvNKcUoBWt-e6YwHY78T5dHJEWrf67NKdR5-SPqDuYhcX7_1qBWP6dy9b-3kJpS3TR69Ic1URiF6g7yekKOEdWEVLRJOkiYekJHhhkJ9FMleclP5dro9I_pViHeYmzPYmbB4Gn9HmElpyM6b2srvCaKGzN6MAnTDHhsNRKgugEEYTtv2UJgLEfrEP7j2rVotwC_-01BLx8aENj1XkUgly_BABUKZJTBx-XO-SNIoxFZtHBcX_4tz8JMJaP_G40)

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
:User: --> (Start print)
:User: --> (View own prints)
:User: --> (Abort own print)
:User: --> (View printers)
:User: --> (Authenticate)

:Staff: -|> :User:
:Admin: -|> :Staff:

(Start print) ..> (View own files) : include
(Abort own print) ..> (View own prints) : include
(View all prints) ..> (View own prints) : include
(Abort any print) ..> (View all prints) : include
(Add printer) ..> (View printers) : include
(Remove printer) ..> (View printers) : include

(Add printer) ..> (Printer Management) : include
(Remove printer) ..> (Printer Management) : include
(View printers) ..> (Printer Management) : include

(View own files) ..> (File Storage) : include
(Upload file) ..> (File Storage) : include
(Start print) ..> (File Storage) : include
@enduml
```