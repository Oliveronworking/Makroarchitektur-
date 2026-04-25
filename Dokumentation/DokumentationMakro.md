# Aufgabe - Makroarchitektur Teil 1 (Modulith + Theorie) 4.3.2026

![image.png](image.png)

## A) Theorie: Recherchiere zu folgenden Fragestellungen und fasse deine Erkenntnisse übersichtlich und illustrativ zusammen!

Was ist Softwarearchitektur?

- grundlegende Struktur eines Softwaresystems – sie beschreibt, aus welchen Komponenten ein System besteht, wie diese miteinander kommunizieren und welche Prinzipien und Entscheidungen verfolgen.
    - Qualitätsziele: z.B. Wartbarkeit, Skalierbarkeit, Sicherheit
    - Technologieentscheidungen: Frameworks, Datenbanken, Protokolle
- Was noch wichtig zu beachten ist:
    - Architekturentscheidungen sind oft schwer rückgängig zu machen – das ist ein Kernaspekt warum Architektur so wichtig ist.

Wie kann man Softwarearchitektur dokumentieren?

- arc42
    - vorgefertigte Vorlage mit vordefinierten 12 Kapiteln, anstatt bei 0 anzufangen
- UML-Diagramme
    - Klassendiagramme
- ADRs (Architecture Decision Records)
    - Warum eine Entscheidung getroffen wurde, nicht nur Was.
- C4-Modell (Simon Brown)
    
    
    | Level | Beschreibt |
    | --- | --- |
    | **Context** | System im Umfeld (Nutzer, externe Systeme) |
    | **Container** | Deploybare Einheiten (Apps, DBs, Services) |
    | **Component** | Interne Struktur eines Containers |
    | **Code** | Klassen/Interfaces (UML) |

Welches sind die wichtigsten Eigenschaften von Langlebigen Softwarearchitekturen (Lilienthal)

- das Software über Jahre wartbar bleibt, ist der Hauptfokus drauf
    - Modularität:	Aufteilung des Systems in klar abgegrenzte Bausteine.
    - Kapselung: Verbergen von Implementierungsdetails hinter Schnittstellen.
    - Kohäsion: Zusammengehörige Funktionen liegen in einem Modul.
    - Lose Kopplung: Minimale direkte Verbindungen zwischen Modulen.

Was ist ein Modulith?

- bei dem eine Anwendung als eine einzelne Einheit ausgeliefert und betrieben wird, aber intern strikt in unabhängige, isolierte Module unterteilt ist.

Wie funktioniert die Ports and Adapters Architektur?

- Port = Interface (*was* gemacht werden soll, nicht *wie*), Adapter = konkrete Implementierung (Umsetzung vom Interface)
    - trennt die Geschäftslogik (den Kern) strikt von äußeren Einflüssen wie Datenbanken, Benutzeroberflächen oder externen APIs. Das Ziel ist die vollständige Austauschbarkeit der Infrastruktur, ohne den Kern der Anwendung verändern zu müssen.

DDD: Was sind die wesentlichen Bausteine des modellgetriebenen Entwurfs (Taktische Pattern) aus DDD?

- Zentrale Bausteine des Entwurfs von Taktische Pattern im Domain-Driven Design

| **Baustein** | **Beschreibung** |
| --- | --- |
| **Entity** | Ein Objekt mit einer eindeutigen, lebenslangen Identität (ID). |
| **Value Object** | Beschreibt eine Eigenschaft, hat keine eigene Identität. |
| **Aggregate** | Eine Gruppe von Entities und Value Objects, die als Einheit gilt. |
| **Domain Service** | Beherbergt Geschäftslogik, die nicht in ein einzelnes Objekt passt. |
| **Domain Event** | Ein fachlich relevantes Ereignis, das in der Vergangenheit liegt. |
| **Factory** | Kapselt die komplexe Erzeugung von Aggregates oder Entities. |
| **Repository** | Simuliert eine Sammlung im Speicher für den Zugriff auf Aggregates. |

![image.png](image%201.png)

## A1 (Ordermanagement)

# **Architekturanalyse Ordermanagement**

## **Ports-and-Adapters**

Das Ordermanagement benutzt die Ports-and-Adapters-Architektur. Das heißt, die Fachlogik ist von der Technik getrennt. Es gibt Inbound Ports (was die App anbietet), Outbound Ports (was die App braucht), und Adapter die das umsetzen.

### Bestellung aufgeben

1. Client schickt HTTP POST an /api/v1/orders/
2. OrderRestController (Inbound Adapter) nimmt den Request an
3. Er ruft OrderCommandService.handle() auf (Inbound Port)
4. OrderCommandServiceImpl erstellt das Order-Aggregat mit Status PLACED
5. Das wird über den OrderRepository-Port gespeichert
6. Ein OrderPlacedEvent wird über den MessageRelay-Port verschickt

### Bestellung auf bezahlt setzen

1. Ein Event kommt rein (z.B. Zahlung bestätigt)
2. OrderCommandServiceImpl lädt die Bestellung aus der DB
3. Es wird orderStateTransitionTo(PAYMENT_VERIFIED) aufgerufen
4. Die Domain-Klasse prüft, ob der Übergang erlaubt ist
5. Die Bestellung wird mit dem neuen Status gespeichert

## DDD-Bestandteile:

Order = Aggregat 

- Erklärung kurz dazu:
    - Eine Bestellung besteht aus vielen Teilen (Artikel, Kundendaten, Preise) - aber man greift immer nur über die Order drauf zu. Sie ist sozusagen der Chef.

LineItem, CustomerData, OrderID, MonetaryAmount = Value Objects

- reiner Datenbehälter

OrderCommandServiceImpl = Application Service

- agiert als Koordinator
    - Hol die Bestellung, ruf die Methode auf, speicher das Ergebnis.

OrderRepository, OrderOutgoingMessageRelay = Ports

- Interface

# A2 (Stockmanagement)

# Architekturanalyse Stockmanagement

## Architektur: Kein Ports-and-Adapters

Das Stockmanagement verwendet keine saubere Ports-and-Adapters-Architektur. Es gibt keine definierten Ports, keinen Application Service und keine klare Trennung zwischen Fachlogik und Technik. Stattdessen greift der Controller direkt auf die Repositories zu, und Geschäftslogik (z.B. das Prüfen ob alle Items verpackt sind) liegt direkt im Controller.

## Packingliste anlegen

1. Ein OrderPaymentValidatedSpringEvent kommt rein (ausgelöst vom Ordermanagement)
2. StockIncomingMessageHandler.onApplicationEvent() empfängt das Event
3. Aus dem enthaltenen OrderResponse werden Lieferdaten (DeliveryData) und eine Liste von PackingItems erstellt
4. Ein Packing-Objekt wird mit Builder zusammengebaut
5. Das Packing (inkl. aller PackingItems via CascadeType.ALL) wird über PackingRepository.save() direkt in der DB gespeichert

## Packingitems als verpackt markieren

1. Client schickt HTTP POST an /stock/setPackedForPacking/{packingItemId}
2. PackingRestController.setPackingItemPackedForPacking() nimmt den Request an
3. Das PackingItem wird per packingItemRepository.findById() aus der DB geladen
4. packingItem.setPacked(true) wird gesetzt und per packingItemRepository.save() gespeichert
5. Alle Items der zugehörigen Packing werden durchlaufen und geprüft, ob alle packed == true
6. Falls ja: StockMessagePublisher.publishOrderPackedSpringEventForOrderId() veröffentlicht ein OrderPackedSpringEvent

![image.png](image%202.png)

# Was ist ein Spring Modulith?

ES ist eine Bibliothek für Spring-Boot-Anwendungen die die Anwendung in klar abgegrenzte Module aufteilt – ähnlich wie Microservices, aber innerhalb einer einzigen Applikation

### Man könnte sich jetzt denken, warum nicht direkt Microservices…

| Bereich | Microservices | Spring Modulith |
| --- | --- | --- |
| Komplexität | Sehr hoch | Niedrig |
| Deployment | Viele separate Programme, die einzeln gestartet werden | Ein einziges Programm, das gestartet wird |
| Kommunikation | Programme schicken sich gegenseitig Nachrichten übers Internet | Teile des Programms rufen sich direkt auf |
| Geschwindigkeit | Langsamer, weil Nachrichten durchs Netzwerk müssen | Schneller, alles läuft im selben Programm |
| Verbesserung der Software | Einzelne Teile können unabhängig verstärkt werden | Immer das ganze Programm wird verstärkt |

![image.png](image%203.png)

Klonen von GitLab-Repo

![image.png](image%204.png)

![image.png](image%205.png)

nachschauen, was für Passwörter in der .env-Datei stehen

![image.png](image%206.png)

Was macht der Befehl und für was brauche ich ihn?

docker-compose ist ein Tool, das mehrere Docker-Container gleichzeitig verwaltet.

- Ohne docker-compose müsste man jeden Container einzeln starten

--build → Baut zuerst alle Docker-Images neu

up → Startet dann alle Container gleichzeitig

```sql
docker-compose up --build
```

![image.png](image%207.png)

dockercompose.yml → hier sieht man, wieviel Container man installieren muss. insgesamt 8 Stück

```sql
services:
  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672"

  db:
    image: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    ports:
      - "3306:3306"
    volumes:
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD", "mariadb", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}", "-e", "SELECT 1"]
      interval: 5s
      timeout: 10s
      retries: 30
      start_period: 60s

  phpmyadmin:
    image: phpmyadmin
    restart: unless-stopped
    ports:
      - 8090:80
    environment:
      - PMA_ARBITRARY=1

  orders:
    build:
      context: ./orders
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "8080:8080"                 # ← Port freigeben!
    environment:
      SPRING_PROFILES_ACTIVE: docker
      ORDERS_DB_PASSWORD: ${ORDERS_DB_PASSWORD}
      RABBIT_USERNAME: ${RABBIT_USERNAME}
      RABBIT_PASSWORD: ${RABBIT_PASSWORD}
    depends_on:
      db:
        condition: service_healthy  # ← WARTE auf DB!
      rabbitmq:
        condition: service_started

  stock:
    build:
      context: ./stock
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "8081:8081"                 # ← Port freigeben!
    environment:
      SPRING_PROFILES_ACTIVE: docker
      STOCK_DB_PASSWORD: ${STOCK_DB_PASSWORD}
      RABBIT_USERNAME: ${RABBIT_USERNAME}
      RABBIT_PASSWORD: ${RABBIT_PASSWORD}
    depends_on:
      - db
      - rabbitmq

  delivery:
    build:
      context: ./delivery
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "8082:8082"                 # ← Port freigeben!
    environment:
      SPRING_PROFILES_ACTIVE: docker
      DELIVERY_DB_PASSWORD: ${DELIVERY_DB_PASSWORD}
      RABBIT_USERNAME: ${RABBIT_USERNAME}
      RABBIT_PASSWORD: ${RABBIT_PASSWORD}
    depends_on:
      - db
      - rabbitmq

  apigateway:
    build:
      context: ./apigateway
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "9999:9999"
    environment:
      SPRING_PROFILES_ACTIVE: docker
    depends_on:
      - orders
      - stock
      - delivery

  frontend:
    image: nginx:alpine
    restart: always
    ports:
      - "5500:80"
    volumes:
      - ./frontend:/usr/share/nginx/html:ro
    depends_on:
      - apigateway

```

Website aufrufen und schauen ob das Frontend geht 

```sql
http://localhost:5500
```

![image.png](image%208.png)

![image.png](image%209.png)

B1)

Container-Diagramm mit alle Services

- Das Container-Diagramm zeigt welche Programme es gibt und wie sie zusammenhängen

![image.png](image%2010.png)

Component-Diagramm

- das Component-Diagramm zeigt wie ein einzelnes Programm von innen funktioniert

![image.png](image%2011.png)

B2)

## Use Case 1: Bestellung anlegen

Wenn jemand eine Bestellung aufgibt, wird ein HTTP POST-Request an /api/v1/orders geschickt. Das bedeutet, der Browser oder ein Programm schickt die Bestelldaten (z.B. Kundenname, Produkte) an den Server.
Der OrderRestController ist quasi der „Empfänger" – er nimmt die Daten an und gibt sie weiter an den OrderCommandServiceImpl, der die eigentliche Arbeit macht.

```sql
@PostMapping("/orders")
public ResponseEntity placeNewOrder(...) {
    OrderResponse orderResponse = orderCommandService.handle(placeOrderCommand);
    return ResponseEntity.created(new URI(resourceLocation)).body(orderResponse);
}
```

Der OrderCommandServiceImpl erstellt dann eine neue Bestellung mit dem Status PLACED und speichert sie in der Datenbank. Danach schickt er eine Nachricht über RabbitMQ weiter, damit andere Teile des Systems wissen, dass eine neue Bestellung da ist.

```sql
Order orderToInsert = new Order(
    new OrderID("ONR" + UUID.randomUUID()...),
    new CustomerData(...),
    LocalDateTime.now(),
    lineItemList,
    OrderState.PLACED
);
this.orderRepository.insert(orderToInsert);
orderOutgoingMessageRelay.publish(new OrderPlacedEvent(...));
```

## Use Case 2: Payment verifizieren

Hier wird überprüft, ob eine Bestellung bezahlt wurde. Es wird ein POST-Request an /api/v1/orders/checkpayment/{orderid} geschickt, wobei {orderid} die ID der Bestellung ist.

```sql
@PostMapping("/orders/checkpayment/{orderid}")
public ResponseEntity validatePaymentForOrderWithId(@PathVariable String orderid) {
    this.orderCommandService.handle(new OrderPaymentCheckCommand(orderid));
    return ResponseEntity.accepted().body("Order payment check executed. Order payment ok!");
}
```

Der Service lädt dann die Bestellung aus der Datenbank und ändert den Status auf PAYMENT_VERIFIED. Dabei prüft das Order-Objekt selbst, ob dieser Statuswechsel überhaupt erlaubt ist – zum Beispiel kann man nur von PLACED auf PAYMENT_VERIFIED wechseln, nicht von irgendwo anders.

```sql
order.orderStateTransitionTo(OrderState.PAYMENT_VERIFIED);
this.orderRepository.updateOrderWithNewState(order);
this.orderOutgoingMessageRelay.publish(new OrderPaymentValidatedEvent(...));
```

```sql
// Das Order-Objekt prüft selbst ob der Statuswechsel erlaubt ist
case PAYMENT_VERIFIED -> {
    if (this.state != OrderState.PLACED)
        throw new OrderStateChangeNotPossibleException(...);
    this.state = newState;
}
```

Danach wird wieder eine Nachricht via RabbitMQ verschickt, damit das Stock-Microservice eine Packliste erstellen kann.

## Use Case 3: Packlistenitems als verpackt markieren

Wenn ein Mitarbeiter ein Produkt eingepackt hat, schickt er einen POST-Request an /stock/setPackedForPacking/{packingItemId}.
Der PackingRestController sucht dann das entsprechende Item in der Datenbank und setzt es auf „verpackt":

```sql
PackingItem packingItem = optionalPackingItem.get();
packingItem.setPacked(true);
packingItemRepository.save(packingItem);
```

Danach wird geprüft, ob alle Items der zugehörigen Packing verpackt sind. Falls ja, veröffentlicht der StockMessagePublisher ein OrderPackedEvent via RabbitMQ:

```sql
boolean allpacked = true;
for (PackingItem item : packing.get().getPackingItemList()) {
    if (!item.isPacked()) allpacked = false;
}
```

Wenn alle verpackt sind, wird eine Nachricht über RabbitMQ verschickt, dass die Bestellung fertig verpackt ist:

```sql
this.stockMessagePublisher.publishOrderPackedEventForOrderId(packing.get().getOrderId());
```

Diese Nachricht kommt dann beim Orders-Microservice an, das den Status der Bestellung automatisch weiterändert:

```sql
@RabbitListener(queues = "q.orderpacked2")
public void receive(OrderPackedEvent orderPackedEvent) {
    this.orderIncomingMessagesPort.handle(orderPackedEvent);
}
```