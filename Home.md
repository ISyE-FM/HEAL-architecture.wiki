Welcome to the HEAL-architecture wiki!

Actors:
* Knowledge Graph = (Virtual) Knowledge Graph storing information, default interface = SPARQL
* Information provider = Knowledge graph interface for other software actors over AAS/MQTT/REST/OPC UA?
* World model controller = Software agent controlling physical and virtual world model instances.
* System configurator = System configuration GUI (Visual Components and/or Unity)
* ERP = Enterprise Resource Planning, delivering the orders (product types, amount and due dates)
* Scheduler = Scheduler capable of planning assemblies (orders) and reconfigurations (in between orders)



```mermaid
%% Example of sequence diagram
  sequenceDiagram
    Alice->>KG: Hello KG, how are you?
    KG->>Alice: Not so good :(
    Note right of KG: Bob thinks
    KG->>Alice: Feeling fresh like a daisy
    KG->>Alice: Thanks for asking
```


