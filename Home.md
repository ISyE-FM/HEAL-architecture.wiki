HEAL-architecture for information management, system design, scheduling, simulation and emulation

Actors:
* KG = Knowledge Graph = (Virtual) Knowledge Graph storing information, default interface = SPARQL
* IP = Information provider = Knowledge graph interface for other software actors over AAS/MQTT/REST/OPC UA?
* IC = Information configurator = GUI for the information in the domains mentioned above.
* WM = World model controller = Software agent controlling physical and virtual world model instances.
* SC = System configurator = System configuration GUI (via Visual Components and/or Unity).
* ERP = Enterprise Resource Planning, delivering the orders (product types, amount and due dates).
* SCH = Scheduler, capable of planning assemblies (orders) and reconfigurations (in between orders).
* ES = Execution system, capable of performing assembly and reconfiguration actions (similarly modelled).
* DES = Discrete event simulator, to validate schedules.
* HDM = Hybrid Digital Model, capable of shadowing (physical execution) an twinning (run virtual simulations)
* DS = HDM running in Digital Shadow mode
* DT = HDM running in Digital Twin mode


```mermaid
%% Example of sequence diagram
  sequenceDiagram
    Alice->>KG: Hello KG, how are you?
    KG->>Alice: Not so good :(
    Note right of KG: Bob thinks
    KG->>Alice: Feeling fresh like a daisy
    KG->>Alice: Thanks for asking
```


