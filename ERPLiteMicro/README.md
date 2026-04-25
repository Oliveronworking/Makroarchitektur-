# ERPLITE Prototyp

## Einführung

ERPLITE ist eine Applikation zur Verwaltung von Bestellungen, umgesetzt als minimale, event-getriebene **Microservice-Architektur**.

**Aktueller Stand (2026-Update):**
- Java / Build-JDK: **JDK 21**
- Runtime/Bytecode-Ziel: **Java 21**
- Infrastruktur: **Docker** (Compose für DB + RabbitMQ)
- Spring Boot: **3.4.x**
- Spring Cloud Gateway: aktuell, **ohne Eureka**
- Service-zu-Service Kommunikation: **RabbitMQ**
- Frontends: bleiben **REST** über das **API Gateway**

> Hinweis: Die Services können weiterhin aus IntelliJ gestartet werden, während Infrastruktur (DB + RabbitMQ) per Docker läuft.

> Hinweis: Jeder Service kann als eigener Docker-Container gebaut und gestartet werden.

---

## Systemarchitektur

```mermaid
graph TB
    Frontend["Frontend<br/>(Port 5500 oder 63342)<br/>webshop.html | orders.html | stock.html"]
    
    Gateway["API Gateway<br/>(Spring Cloud Gateway)<br/>Port: 9999"]
    
    Orders["Orders MS<br/>Port: 8080<br/>at.kolleg.erplite"]
    Stock["Stock MS<br/>Port: 8081<br/>at.kolleg.erplitestock"]
    Delivery["Delivery MS<br/>Port: 8082<br/>at.itkolleg.delivery"]
    
    RabbitMQ["RabbitMQ<br/>(Message Broker)<br/>Port: 5672 | 15672"]
    
    DB["PostgreSQL<br/>(docker-compose)<br/>Port: 5432<br/>ordermgmt | stockmgmt | deliverymgmt"]
    
    Frontend -->|HTTP REST| Gateway
    Gateway -->|Routes| Orders
    Gateway -->|Routes| Stock
    Gateway -->|Routes| Delivery
    
    Orders <-->|Events| RabbitMQ
    Stock <-->|Events| RabbitMQ
    Delivery <-->|Events| RabbitMQ
    
    Orders -->|SQL| DB
    Stock -->|SQL| DB
    Delivery -->|SQL| DB
```

--- 

## Komponenten

Die Applikation besteht aus folgenden Komponenten:
- **Orders Microservice** (Ports & Adapters, DDD-Taktiken, Domain Events via RabbitMQ)
- **Stock Microservice** (Schichtung, verarbeitet Events und bietet REST APIs)
- **Delivery Microservice** (Schichtung, verarbeitet Events und bietet REST APIs)
- **API Gateway** (Spring Cloud Gateway, Routing auf feste URLs/Ports)

**Nicht mehr Bestandteil der Laufzeit-Architektur:**
- **Service Discovery (Netflix Eureka)** wurde entfernt/abgelöst.  
  Service-Auflösung erfolgt lokal über feste Ports (`localhost:8080/8081/8082`), später in Docker/Kubernetes über DNS.

---

## DDD-Konzepte im Orders MS

Das Orders MS implementiert folgende DDD-Konzepte:
* ValueObjects
* Aggregates
* Repositories (auf Aggregat-Ebene)
* Event-getriebene Kommunikation zwischen Aggregaten

Das **Stock MS** und das Delivery MS folgen im Kontrast zum Orders MS nur einer leichtgewichtigen Schichtung ohne explizite Architektur.

## REST APIs & OpenAPI

Die Microservices bieten REST-APIs an. Der Zugriff von außen erfolgt **nicht direkt**, sondern über das **API Gateway**.

- API Gateway: `http://localhost:9999`
- Orders MS: `http://localhost:8080`
- Stock MS: `http://localhost:8081`
- Delivery MS: `http://localhost:8082`

OpenAPI/Swagger UI (pro Service) ist über die jeweilige Service-URL erreichbar (Pfad kann je nach Springdoc-Konfiguration abweichen).

---

## Inbetriebnahme

- Die Daten werden in einer Maria-DB gespeichert, wobei jedes MS seine eigene DB hat (aus Vereinfachungsgründen aktuell auf einem Server)
  - Das Orders MS benötigt eine Datenbank namens **ordermgmt**.
  - Das Stock MS benötigt eine Datenbank namens **stockmgmt**.
  - Das Delivery MS benötigt eine Datenbank namens **deliverymgmt**.
  - weitere DB-Config siehe _application.properties_
- Für die Verwaltung der DB steht PhpMyAdmin bereit.
- Die Kommunikation zwischen den Spring-Boot-Services erfolgt über den RabbitMQ Message Broker.
- Es sind Properties für **IntelliJ/local** und **Docker** vorhanden (z. B. `application-local.properties` und `application-docker.properties`).

## Rest-APIs
Die Microservices bieten REST-Apis für verschiedene Aufgaben an. Diese APIs können über Swagger erkundet werden.

Die Swagger und OpenAPI-Docu ist erreichbar unter: http://localhost:8080/swagger/swagger-ui.html
bzw. http://localhost:8081/swagger/swagger-ui.html, http://localhost:8082/swagger/swagger-ui.html

Die Microservice-Architektur sieht vor, dass die REST-APIs "von außen" (d.h. z.B. von einem Frontend aus) nicht direkt genutzt werden,
sondern dass das API-Gateway genutzt wird, das die Anfragen dann an die jeweiligen MS weiterleitet. 

## Inbetriebnahme
### 1) Infrastruktur starten (Docker Compose)

Im Repo gibt es ein Compose-File, welches die gesamte Infrastruktur startet, die für die Ausführung der Applikation notwendig ist.

Im root-Ordner ist ein Startup-SQL-Script vorhanden, das die User und Datenbanken anlegt:

```sql
CREATE DATABASE IF NOT EXISTS `ordermgmt`;
CREATE DATABASE IF NOT EXISTS `stockmgmt`;
CREATE DATABASE IF NOT EXISTS `deliverymgmt`;
CREATE USER IF NOT EXISTS 'orderuser'@'%' IDENTIFIED BY 'newpassorder';
CREATE USER IF NOT EXISTS 'stockuser'@'%' IDENTIFIED BY 'newpassstock';
CREATE USER IF NOT EXISTS 'deliveryuser'@'%' IDENTIFIED BY 'newpassdelivery';
GRANT ALL PRIVILEGES ON *.* TO `root`@`%`;
GRANT ALL PRIVILEGES ON `ordermgmt`.* TO `orderuser`@`%`;
GRANT ALL PRIVILEGES ON `stockmgmt`.* TO `stockuser`@`%`;
GRANT ALL PRIVILEGES ON `deliverymgmt`.* TO `deliveryuser`@`%`;
```
Über _docker-compose up_ können die Infrastrukturservices gestartet werden.

PHPMyAdmin kann für die Verwaltung der Maria-DB verwendet werden:

- Browser-URL: http://localhost:8090
- Username: _root_
- Passwort: _notSecureChangeMe_
- Host: _db_

Messaging wird mit RabbitMQ umgesetzt.

* Browser-Admin-Konsole: http://localhost:15672
* User: guest
* Pwd: guest

### Microservices (Spring Boot Apps)

Die vier Microservices (Orders, Stock, Delivery, ApiGateway) sind gewöhnliche Spring-Boot-Applikationen und können als solche in der IDE nach Wahl geöffnet und gestartet werden.

In der Startreihenfolge ist es ratsam, erst die Infrastruktur (Docker Compose) zu starten. Danach folgen dann Orders, Stock, Delivery und das API Gateway.

Ports:
- API Gateway (Spring Cloud Gateway): 9999
- Order MS: 8080
- Stock MS: 8081
- Delivery MS: 8082

#### Spring Profiles und Konfiguration

Die Services unterstützen verschiedene Spring-Profile:
- `local`: Für die Ausführung direkt in der IDE oder per CLI auf dem Host (nutzt `localhost` für DB und RabbitMQ).
- `docker`: Für die Ausführung innerhalb von Docker-Containern (nutzt Hostnamen wie `mariadb` und `rabbitmq`).

### 2) Microservices starten

Die Microservices können entweder in der IDE (IntelliJ) oder als Docker-Container gestartet werden.

#### Option A: In der IDE starten (lokal)
1. Öffne jedes Service-Verzeichnis als Projekt in IntelliJ
2. Starte mit dem aktiven Spring Boot Run Configuration
3. Startreihenfolge empfohlen: Orders → Stock → Delivery → API Gateway

Profil für lokale Entwicklung: Die Services verwenden das Profil local (z.B. application-local.properties):
# In IntelliJ: VM options
-Dspring.profiles.active=local

#### Option B: Als Docker-Container
Baue die einzelne Services via Dockerfile (im jeweiligen Service-Ordner) und starte sie als Container über das docker-compose.

Wichtig: Stelle sicher, dass alle Dockerfiles konsistent Java 21 verwenden (Build & Runtime).

### 3) Frontend

Das Frontend ist als Vanilla JS Prototyp (nur eine Datei) implementiert. Aufgrund der CORS-Configuration ist die Bereitstellung der Applikation über einen Webserver und den Port 5500 oder 63342 vorgesehen.

Das Live-Server-Plugin in Visual Studio Code verwendet eben diesen Port 5500 und stellt das Frontend dann über http://locahost:5500 bereit. 
Zugriffe über diesen Host werden in der aktuellen Config bezüglich CORS zugelassen.
Dasselbe gilt für den Liveserver von IntelliJ, der über Port 63342 läuft.

## Beispielablauf

### Sequenzdiagramm

Das folgende Sequenzdiagramm zeigt einen Beispielablauf für einige zentrale in der APP ausimplementierten Use-Cases.

```mermaid
sequenceDiagram
actor LagerApiUser
actor Ordermanager
actor ShopApiUser
actor DeliveryApiUser
ShopApiUser->>Ordermanagement: Bestellung aufgeben mit: POST auf http://localhost:8080/api/v1/orders/
Ordermanagement-->>ShopApiUser: Neue Bestellung mit ID
Ordermanager->>+Ordermanagement: Zahlung eingegangen mit: POST auf http://localhost:8080/api/v1/orders/checkpayment/{orderid}
Ordermanagement->>Ordermanagement: Zustandswechel nach PAYMENT_VERIFIED
Ordermanagement--)Stockmanagement: OrderPaymentValidatedEvent
Stockmanagement->>Stockmanagement: Packliste anlegen
LagerApiUser->>Stockmanagement: Listen-Item als verpackt markieren: POST auf http://localhost:8081/stock/setPackedForPacking/{id}
 alt Alle Items einer Bestellung verpackt
       Stockmanagement--)Ordermanagement: OrderPackedEvent
 end
Ordermanagement ->>+Ordermanagement: Zustandswechsel nach PREPARING_FOR_DELIVERY
Ordermanager->>+Ordermanagement: Auslieferung einleiten http://localhost:8080/api/v1/orders/preparedelivery/{orderID}
Ordermanagement--)Deliverymanagement: OrderInitiateDeliveryEvent
Deliverymanagement--)Ordermanagement: OrderInDeliveryEvent
Ordermanagement->>Ordermanagement: Zustandswechel nach IN_DELIVERY
DeliveryApiUser->>Deliverymanagement: Zustellung als abgeschlossen markieren: http://localhost:8082/delivery/orderdelivered/{orderid}
Deliverymanagement--)Ordermanagement: OrderDeliveredEvent
Ordermanagement->>Ordermanagement: Zustandswechel nach DELIVERED
```

Es folgt die Beschreibung des Ablaufs mit den konkreten API-Calls (die API-Calls erfolgen über das API-Gateway auf Port 9999 und NICHT direkt über die REST-APIs der Services).

### Bestellung platzieren

Zunächst wird eine Bestellung platziert:

``` JSON
POST http://localhost:9999/api/v1/orders
Content-Type: application/json

{
  "customerID": "CUS1d34e56",
  "customerFirstname": "Caesar",
  "customerLastname": "Franklin",
  "customerEmail": "a.b@c.de",
  "customerStreet": "Hollywood Boulevard 2",
  "customerZipcode" : "3452",
  "customerCity" : "LA",
  "customerCountry" : "USA",
  "cartItems": [
    {
      "productNumber": "P123RE123D",
      "productName" : "MacBook Pro 2022",
      "priceNet" : 1000,
      "tax" : 20,
      "amount": 1
    },
    {
      "productNumber": "O12345RE12",
      "productName" : "Ipad Pro 2021",
      "priceNet" : 99.99,
      "tax" : 10,
      "amount": 10
    }
  ]
}

```

Es wird eine Bestellung angelegt, die eine neue ID bekommen hat:

``` JSON
HTTP/1.1 201
Location: http: //localhost:9999/orders/ONR8e04b1f
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 04 May 2022 12: 43: 53 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{
    "orderID": "ONR8e04b1f",
    "customerID": "CUS1d34e56",
    "customerFirstname": "Caesar",
    "customerLastname": "Franklin",
    "customerEmail": "a.b@c.de",
    "customerStreet": "Hollywood Boulevard 2",
    "customerZipcode": "3452",
    "customerCity": "LA",
    "customerCountry": "USA",
    "orderLineItems": [
        {
        "productNumber": "P123RE123D",
        "productName": "MacBook Pro 2022",
        "priceNet": 1000.0,
        "tax": 20,
        "amount": 1
        },
        {
        "productNumber": "O12345RE12",
        "productName": "Ipad Pro 2021",
        "priceNet": 99.99,
        "tax": 10,
        "amount": 10
        }
    ],
    "state": "PLACED",
    "taxTotal": 299.99,
    "netTotal": 1999.9,
    "grossTotal": 2299.89,
    "date": "2022-05-04T14:43:53.756530"
}
```

### Bestätigung der Zahlung (händisch)

Wenn die Bestellung per (neuer) ID durchgeführt wurde, kann händisch der Zahlungseingang bestätigt werden:

``` JSON
POST http://localhost:9999/api/v1/orders/checkpayment/ONR8e04b1f
```

Daraufhin wechselt die Bestellung in den Zustand PAYMENT_VERIFIED. Die Bestelldaten können wie folgt abgerufen werden:

``` JSON
GET http://localhost:9999/api/v1/orders/ONR8e04b1f
```

### Packlisten

Das Ordermanagement sendet nach Bestätigung der Zahlung ein entsprechendes Event aus, das vom Stockmanagement empfangen
wird. Im Stockmanagement wird ein neuer Eintrag für eine Packliste erstellt.

Die Packlisten können so abgefragt werden (Achtung: der Port für das Stockmanagement ist auf **8081** gestellt):

``` JSON
GET http://localhost:9999/stock/packings
```

Das Ergebnis sind die Packlisten aus dem Stockmanagement zusammen mit ihren Listeneinträgen (zu verpackende Items):

``` JSON
HTTP/1.1 200
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 04 May 2022 12: 51: 48 GMT
Keep-Alive: timeout=60
Connection: keep-alive

[
    {
        "id": 4,
        "orderId": "ONR8998527",
        "deliveryData": {
        "name": "Caesar Franklin",
        "street": "Hollywood Boulevard 2",
        "zipcode": "3452",
        "city": "LA",
        "country": "USA"
        },
        "packingItemList": [
            {
            "id": 5,
            "productNumber": "P123RE123D",
            "productName": "MacBook Pro 2022",
            "amount": 1,
            "packed": false
            },
            {
            "id": 6,
            "productNumber": "O12345RE12",
            "productName": "Ipad Pro 2021",
            "amount": 10,
            "packed": false
            }
        ]
    }
]
```

Die Packings für eine bestimmte Bestellung werden so abgefragt:

``` JSON
GET http://localhost:9999/stock/packings/whithorderid/ONR8998527
```

Die Packings können auch nach Packing-ID abgefragt werden:

``` JSON
GET http://localhost:9999/stock/packings/1
```

### Packlisten-Items als verpackt markieren

Die einzelnen Items der Packlisten können per ID als verpackt markiert werden:

``` JSON
POST http://localhost:9999/stock/setPackedForPacking/2
POST http://localhost:9999/stock/setPackedForPacking/3
```

### Bestellung für Versand vorbereiten

Wenn im Stockmanagement alle Items einer Packliste verpackt sind, wird ein Event ausgelöst, das das Ordermanagement
empfängt und daraufhin den Zustand der Bestellung in PREPARING_FOR_DELIVERY ändert.

Die Bestellung kann wieder abgefragt werden:

``` JSON
GET http://localhost:9999/api/v1/orders/ONR8998527
```

Das Ergebnis ist die Bestellung, die nun den neuen Zustand aufweist.

``` JSON
HTTP/1.1 200
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 04 May 2022 13:27:58 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{
  "orderID": "ONR8998527",
  "customerID": "CUS1d34e56",
  "customerFirstname": "Caesar",
  "customerLastname": "Franklin",
  "customerEmail": "a.b@c.de",
  "customerStreet": "Hollywood Boulevard 2",
  "customerZipcode": "3452",
  "customerCity": "LA",
  "customerCountry": "USA",
  "orderLineItems": [
    {
    "productNumber": "P123RE123D",
    "productName": "MacBook Pro 2022",
    "priceNet": 1000.0,
    "tax": 20,
    "amount": 1
    },
    {
    "productNumber": "O12345RE12",
    "productName": "Ipad Pro 2021",
    "priceNet": 99.99,
    "tax": 10,
    "amount": 10
    }
  ],
  "state": "PREPARING_FOR_DELIVERY",
  "taxTotal": 299.99,
  "netTotal": 1999.9,
  "grossTotal": 2299.89,
  "date": "2022-05-04T14:51:31.068842"
}
```
### Auslieferung initiieren
Per API-Call kann für eine Bestellung im Status _PREPARING_FOR_DELIVERY_ eine Auslieferung im Delivery-Service initiiert werden.

``` JSON
POST http://localhost:8080/api/v1/orders/preparedelivery/{orderID}
```

Das Order MS sendet daraufhin ein Event _OrderInitiateDeliveryEvent_ aus.

Dieses Event wird vom Delivery MS empfangen. Das Delivery MS legt einen Eintrag für die Auslieferung in der eigenen DB an und sendet dann ein _OrderInDeliveryEvent_ aus.

Das Order MS empfängt dieses Event und setzt den Status der Bestellung auf _IN DELIVERY_.

### Auslieferung abgeschlossen

Über einen REST-API-Call auf 

``` JSON
POST http://localhost:9999/delivery/orderdelivered/{orderid}
```

kann die Bestellung im Delivery MS als zugestellt bekannt gegeben werden.

Daraufhin sendet das Delivery MS ein letztes Event _OrderDeliveredEvent_ das vom Order MS konsumiert wird, woraufhin die Bestellung auf _DELIVERED_ gesetzt wird.


## Troubleshooting
#### Docker Build-Fehler bei Services

**Problem:** Unterschiedliche JDK-Versionen im Dockerfile

**Lösung:** Stelle sicher, dass Build-Stage und Runtime-Stage die gleiche Java-Version verwenden:

```
...
FROM maven:3.9.9-eclipse-temurin-21 AS build
...
FROM eclipse-temurin:21-jre
...
```

#### Services starten nicht
1. Überprüfe, ob die Infrastruktur läuft:
```
docker-compose ps
```

2. Prüfe die Logs:
```
docker-compose logs postgres
docker-compose logs rabbitmq
```
3. Überprüfe die Ports:
```
# Windows PowerShell
netstat -ano | findstr LISTENING

# Linux/Mac
lsof -i -P -n | grep LISTEN
```

#### PostgreSQL Connection-Fehler
**Problem:** java.sql.SQLException: Connection refused

**Lösung:**
Stelle sicher, dass PostgreSQL läuft: 
```
docker-compose ps postgres
```
Überprüfe die Verbindungsdaten in application-local.properties
Stelle sicher, dass Port 5432 nicht von anderen Prozessen belegt ist

#### RabbitMQ Connection-Fehler
**Problem:** Services können sich nicht mit RabbitMQ verbinden

**Lösung:**
RabbitMQ starten: 
```
docker-compose up -d rabbitmq
```
RabbitMQ Management Console öffnen: http://localhost:15672

Standard-Credentials: guest / guest

Überprüfe die Queue-Bindings im RabbitMQ UI

#### Frontend zeigt Fehler
**Problem:** CORS-Fehler beim Zugriff auf API

**Lösung:**
Frontend muss auf http://localhost:5500 laufen (Live Server)

API Gateway muss auf http://localhost:9999 erreichbar sein

CORS-Configuration im API Gateway überprüfen

### Projektstruktur
```
erplite/
├── apigateway/                 # Spring Cloud Gateway
├── orders/                      # Orders Microservice
├── stock/                       # Stock Microservice
├── delivery/                    # Delivery Microservice
├── frontend/                    # Vanilla JS Frontend
├── docker-compose.yml          # Infrastruktur (PostgreSQL + RabbitMQ)
└── README.md                   # Diese Datei
```

### Weitere Ressourcen
* Spring Boot Dokumentation: https://spring.io/projects/spring-boot
* Spring Cloud Gateway: https://spring.io/projects/spring-cloud-gateway
* RabbitMQ: https://www.rabbitmq.com/
* PostgreSQL: https://www.postgresql.org/
* Docker: https://www.docker.com/
* Domain-Driven Design (DDD): https://martinfowler.com/bliki/DomainDrivenDesign.html