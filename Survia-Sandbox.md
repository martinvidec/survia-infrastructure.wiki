Testpage for documentation techniques used within Survia wikis on Github

# UML Diagramms
UML diagramms are created using Mermaid see: [https://mermaid.js.org/syntax/examples.html](https://mermaid.js.org/syntax/examples.html) 

## Basic Flowchart
```mermaid
graph LR
A --> B
B --> C
C --> D
```

## ER Diagramm
```mermaid
erDiagram
USERS }o--|{ GROUPS : has
USERS }o--|{ ROLES : has
```

## Sequence Diagramm
```mermaid
sequenceDiagram
Client ->> Server : Request
Server -->> Client : Response
```