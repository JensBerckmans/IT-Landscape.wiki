# 1) Inleiding van MongoDB

## 1.1) Wat is MongoDB?

MongoDB is een documentgeoriënteerd databaseprogramma dat op meerdere platforms werkt, waarvan de sourcecode beschikbaar is en dat onder de NoSQL-databases valt. Het maakt gebruik van JSON-achtige documenten met optionele schema's en het wordt ontwikkeld door MongoDB Inc.

In plaats van tabellen en rijen te gebruiken zoals traditionele relationele databases, maakt MongoDB gebruik van verzamelingen en documenten. Documenten bestaan uit zogeheten sleutel-waardeparen (“key-value pairs”), de basiseenheden voor gegevens in MongoDB, en verzamelingen bevatten sets documenten.

## 1.2) Voordelen van MongoDB

- **Schaalbaarheid:** MongoDB is vanaf de basis ontworpen als gedistribueerde database. Het kan binnen en tussen meerdere gedistribueerde datacenters worden opgeschaald. Dit biedt nieuwe niveaus van beschikbaarheid en schaalbaarheid, die voorheen onbereikbaar waren met relationele databases zoals MySQL.

- **Prestaties:** Als database leunt MongoDB voor opslag zwaar op RAM. Dit maakt snellere prestaties mogelijk tijdens het uitvoeren van query's. Waar mogelijk haalt MongoDB de gegevens direct uit het RAM-geheugen in plaats vanaf de harde schijf. Databaseverzoeken produceren hierdoor sneller een antwoord.

- **Ontwikkelaarsvriendelijk:** MongoDB-documenten zijn van nature geschikt voor moderne, objectgeoriënteerde programmeertalen. Het gebruik van MongoDB elimineert de complexe ORM-laag (object-relational mapping) waarmee objecten tot code voor relationele tabellen worden omgezet.

- **Hoge beschikbaarheid:** Kenmerken zoals replicatie en gridFS verhogen de beschikbaarheid van gegevens. Door middel van indexering is het opvragen van documenten ook gemakkelijk.

## 1.3) Praktische toepassingen van MongoDB

- **Moderne webapplicaties**: MongoDB is ideaal voor het bouwen van schaalbare, datagedreven webapplicaties.
- **Big data-applicaties:** Door de ondersteuning van veel verschillende gegevenstypen, realtime analyse en horizontale schaalbaarheid, is MongoDB zeer geschikt voor big data-oplossingen
- **Realtime data-analyse:** Bedrijven gebruiken MongoDB om gegevens in realtime te analyseren, trends op te sporen en snellere beslissingen te nemen.
-** AI, edge computing & IoT:** Het flexibele datamodel en de schaalbaarheid maken MongoDB ideaal voor AI-, edge- en IoT-toepassingen, waarbij grote volumes uiteenlopende data snel verwerkt moeten worden.
- **Single view-applicaties:** Met MongoDB kun je eenvoudig gegevens uit meerdere bronnen combineren in één overzicht.

---

# 2) Installatie van MongoDB

## 2.1) Gedetailleerde instructies voor het starten van een MongoDB container met docker + Bijkomendse installatie van een beheerssoftware met behulp van docker

### 2.1.1) Als eerst zorg je ervoor dat "Docker Desktop" is geïnstalleerd op je computer, normaal zou dit al gebeurd moeten zijn als je de vorige stappen ook hebt ondergaan.

---

### 2.1.2) Daarna maak je terug een nieuw mapje aan tussen je bestanden deze noem je bijvoorbeeld 'MongoDB'.
![image](https://github.com/user-attachments/assets/a76f7e14-5f64-4782-81ae-03a75fbaa453)

---

### 2.1.3) Als er een mapje is aangemaakt open je deze in je "VS code" je maakt er een 'index.html' file en een 'docker-compose.yml' file in en zet dan volgende code daarin.

```
version: "28.1.1"

services:
  mongo:
    image: mongo
    container_name: mongodb
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: example
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

  mongo-express:
    image: mongo-express
    container_name: mongo-express
    restart: always
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root
      ME_CONFIG_MONGODB_ADMINPASSWORD: example
      ME_CONFIG_MONGODB_SERVER: mongo
      ME_CONFIG_BASICAUTH_USERNAME: root
      ME_CONFIG_BASICAUTH_PASSWORD: example
    depends_on:
      - mongo

volumes:
  mongo_data:

```
---

### 2.1.4) Vervolgens als de 2 file's aangemaakt zijn en de code hierboven in de 'docker-compose.yml' staat, open je terug je terminal in "VS code" en typ je ```docker-compose up -d``` dan word er een 'Mongo' container aangemaakt en met ```docker ps``` kun je in je terminal ook zien of deze actief is. Je kunt ook zien of deze actief is als je in je browser "localhost:8081" opzoekt.
![image](https://github.com/user-attachments/assets/2a4ef212-c80e-4288-9bde-7a289213af9f)

---

### 2.1.5) Als je container actief zou moeten zijn en je deze opzoekt in je browser kom je eerst op dit scherm uit.
![image](https://github.com/user-attachments/assets/e72e8b78-e515-48dd-bf75-e240008c3285)

---

### 2.1.6) Hier vul je de gebruikersnaam en het wachtwoord in dat je in je code hebt gezet onder deze namen.:
```
      ME_CONFIG_BASICAUTH_USERNAME: root
      ME_CONFIG_BASICAUTH_PASSWORD: example
```
![image](https://github.com/user-attachments/assets/3e186f37-f520-4168-8711-c7ccbcf62a03)

---

### 2.1.7) Als je dan op "Inloggen" drukt dan kom je op je 'MongoDB' database hier kun je makkelijk verschillende databases opzetten, en de informatie terug vinden van eerder gemaakte databases indien je er eerder hebt gemaakt.
![image](https://github.com/user-attachments/assets/5713823f-ed83-421f-b3c8-9e99cf8f586d)

---

## 2.2) Voorbeelden van Docker commando's voor het beheren van een "MongoDB" container.

### 2.2.1) Het eerste commando is ```docker-compose up -d```. Als je dit commando uitvoert in de terminal onder je "docker-compose.yml" file dan creëert dit een 'Mongo' container in je Docker Desktop.
![image](https://github.com/user-attachments/assets/a0a225ec-0cd3-42da-a81b-99e87d4054ed)

---

### 2.2.2) Het tweede commando is ```docker ps```. Dit commando kun je in je terminal van je computer uitvoeren dit toont alle actieve containers, en met ```docker ps -a``` toont het elke container zowel de actieve als de gestopte.
![image](https://github.com/user-attachments/assets/00b5190d-5029-4bc0-8901-3b55c975df00)

---

### 2.2.3) Het derde commando is ```docker logs <NAME_Container>```. Dit commando toont alle logs van de container waarvan je de logs wilt zien.
![image](https://github.com/user-attachments/assets/f1181017-978b-45f1-9a2e-ef11ae288c1a)

---

### 2.2.4) Het vierde commando is ```docker start <NAME_Container>```. Dit commando start een eerder gestopte container, en een variant hiervan is      ```docker stop <NAME_Container>```.

---

# 3) Beheer van een MongoDB

## 3.1) Uitleg van basisbeheersacties zoals het maken van back-ups en schaalbaarheid.

### 3.1.1) Het maken van een back-up kan heel handig en reddend zijn, omdat je dan zeker weet dat je je bestanden niet kwijtgeraakt. Je moet er dan ook wel voor zorgen dat je deze steeds up-to-date houdt anders heb je hier natuurlijk weinig aan.

---

### 3.1.2) Het eerste commando die je kunt gebruiken om een back-up te maken is: ```docker exec mongodb mongodump --username root --password example --authenticationDatabase admin --out /data/backup``` dit zal na het uitgevoerd te hebben alle data die je tot nu toe hebt opslagen in je back-up verzamelen.
![image](https://github.com/user-attachments/assets/01052bac-5d96-41a1-84c5-b2dacc95676f)

---

### 3.1.3) Het tweede commando zorgt ervoor dat de back-up binnen de container wordt gekopieerd en tussen je bestanden van je computer wordt geplaatst
```docker cp mongodb:/data/backup ./mongodb-backup```.
![image](https://github.com/user-attachments/assets/82dea191-0d58-4023-8398-813d1212b834)

---

## 3.2) Korte uitleg over wat is de schaalbaarheid van MongoDB.

Databaseschaalbaarheid is het vermogen om de capaciteit van systeembronnen uit te breiden of te verkleinen om het veranderende gebruik van uw applicatie te ondersteunen. Dit kan zowel betrekking hebben op toenemend als afnemend gebruik van de applicatie.

## 3.3) Hoe gebruik je "Docker volumes"?

### 3.3.1) Met het gebruik van 'Docker volumes' wordt je data altijd opgeslagen zelfs als je de container verwijdert of herstart.

