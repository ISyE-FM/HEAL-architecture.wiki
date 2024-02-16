Welcome to the HEAL-architecture wiki!

Actors:
* KG = Knowledge Graph = (Virtual) Knowledge Graph storing information, default interface = SPARQL
* IP = Information provider = Knowledge graph interface for other software actors over AAS/MQTT/REST/OPC UA?
* WM = World model controller = Software agent controlling physical and virtual world model instances.
* SC = System configurator = System configuration GUI (Visual Components and/or Unity)
* ERP = Enterprise Resource Planning, delivering the orders (product types, amount and due dates)
* SCH = Scheduler, capable of planning assemblies (orders) and reconfigurations (in between orders)
* ES = Execution system, capable of performing assembly and reconfiguration actions (similarly modelled) 


```mermaid
%% Example of sequence diagram
  sequenceDiagram
    Alice->>KG: Hello KG, how are you?
    KG->>Alice: Not so good :(
    Note right of KG: Bob thinks
    KG->>Alice: Feeling fresh like a daisy
    KG->>Alice: Thanks for asking
```


