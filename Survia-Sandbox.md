Testpage for documentation techniques used within Survia wikis on Github

# UML Diagramms
UML diagramms are created using Mermaid see: [https://mermaid.js.org/syntax/examples.html](https://mermaid.js.org/syntax/examples.html). 
Mermaid provides a visual editor at [https://mermaid.live/](https://mermaid.live/).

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
USERS }|--|{ GROUPS : has
USERS }|--|{ ROLES : has
USERS ||--o{ BOOKS : borrows
BOOKS ||--|{ AUTHORS : "written by"
```

## Sequence Diagramm
```mermaid
sequenceDiagram
Client ->> Server : Request
Server -->> Client : Response
```