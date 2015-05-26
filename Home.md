Welcome to the rmmfi wiki!

{{{{{{ blue-modern
  alice->bob: Test
  bob->alice: Test response
}}}}}}

@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response

Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml