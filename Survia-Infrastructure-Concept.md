## Authentication

SSO via OAuth2 using Keycloak Open Source Identity and Access Management
[https://www.keycloak.org/](https://www.keycloak.org/)

## Infrastructure

#### Server side
* SSO keycloak authentication server
* Spring Config server node
* HTTP REST server node
* UI backend server
* Zipkin distributed tracing system
* Logstash distributed logging
* Elasticsearch server required by logstash
* PostgreSQL database server
* TODO: service discovery? At this point service discovery features are not neccessary and would lead to an overengineered system.

#### Client side
* Flutter App for Android and iOS

```mermaid
flowchart TD
A[Keycloak SSO identity broker]------B[survia-node]
A-----D[survia-ui backend]
C[config server node]------B
C[config server node]-----D
B----D
E[database]------B
B---F[REST Client A]
B---G[REST Client B]
```

## Certificates for Public Endpoints
[https://letsencrypt.org/](https://letsencrypt.org/)

 