Testpage for documentation techniques used within Survia wikis on Github

# Mermaid Diagramms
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
USER }o--|{ GROUP : has
```

## Sequence Diagramm
```mermaid
sequenceDiagram
Client ->> Server : Request
Server -->> Client : Response
```