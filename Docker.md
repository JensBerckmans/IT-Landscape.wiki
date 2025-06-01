# 1) Wat is Docker?

Docker is een platform waarmee je makkelijk apps kunt bouwen, draaien en verplaatsen in zogenaamde 'containers'. Deze containers zorgen ervoor dat een app altijd hetzelfde werkt, ongeacht op welke computer of server je hem gebruikt. Ze bevatten alles wat de app nodig heeft en draaien los van elkaar, alsof het kleine, zelfstandige mini-computers zijn. Daardoor zijn ze makkelijk te starten, stoppen of vervangen zonder dat andere onderdelen last hebben. Elke container doet meestal één taak, zoals een database draaien of een webapp hosten, en je kunt ze met elkaar verbinden en eenvoudig opschalen.


# 1.1) Voordelen van Docker:
- Je project werkt bij iedereen hetzelfde, of je het nu op je eigen laptop of op een server draait of bij iemand anders.

- Containers zijn licht en starten snel op veel minder problemen dan met zware programma’s of andere virtuele machines.

- Je hoeft je computer niet opnieuw in te stellen om iets nieuws uit te proberen.

- Handig als je in een groep/team werkt, want iedereen kan makkelijk met exact dezelfde setup werken.

# 1.2) Docker geschiedenis:

De eerste productieversie (1.0) is beschikbaar gesteld op 16 oktober 2014.

---

# 2) Installatie-instructies:

### 2.1) Installeer Docker op je computer dit kun je doen bij het volgen van deze link: https://www.docker.com/products/docker-desktop/ en vervolgens druk je op de knop: "Download Docker Desktop".
![image](https://github.com/user-attachments/assets/b9538bff-d14b-4648-9f2f-94adca958790)

---

### 2.2) En als je over die knop beweegt met je muis krijg je volgende drop down te zien en hier moet je de versie aanduiden dat het best bij jouw computer past.
![Schermafbeelding 2025-05-20 192033](https://github.com/user-attachments/assets/6a316b9b-21c3-4d28-b3ea-8c27d2b89663)

---

### 2.3) Als je op de juiste versie hebt gedrukt en het is gedownload kom je op een apart installatie venster uit als eerst krijg je de vraag of je een applicatie icoon op je bureaublad wilt zien of niet je kunt hier gewoon op 'OK' drukken.
![image](https://github.com/user-attachments/assets/3c2340cc-b056-42f2-b30d-90184614aeb3)

---

### 2.4) Als je op 'OK' hebt gedrukt wordt Docker geïnstalleerd en zie je dit scherm zoals de foto hieronder en wacht je tot dit gedaan is en het venster veranderd (dit kan eventjes duren).

![image](https://github.com/user-attachments/assets/14380de2-7e15-4b70-b5be-34ec30636c93)

---

### 2.5) Daarna als Docker geïnstalleerd is dan druk je op de knop 'Close'.
![image](https://github.com/user-attachments/assets/a58dc664-b428-4e93-8bfd-83557807298d)

---

### 2.6) Bij de eerste keer opstarten krijg je volgend scherm te zien en druk je op 'Accept'.
![image](https://github.com/user-attachments/assets/d0193ade-a590-4ef0-b49a-bbd411be109f)

---

### 2.7) Daarna krijg je dit scherm te zien en als je nog geen account hebt maak je er 1'tje als je er al 1 hebt dan log je gewoon in.
![image](https://github.com/user-attachments/assets/812bda7e-3d49-40fc-a2b4-b9f27135e4f2)

---

### 2.8) Als je bent ingelogd krijg je de 'homepagina' van Docker te zien.
![image](https://github.com/user-attachments/assets/e3295e5b-db31-4e41-829f-704a1bda60fb)

---

# 3) Enkele basiscommando’s:

### 3.1) Als volgende ga je kijken welke versie je hebt op je laptop, dit doe je door een commando in te geven in de commando prompt. Die open je door op de Windows knop + R in te drukken, eerst krijg je nog een klein venstertje te zien daar typ je 'cmd' en vervolgens druk je op 'ok'.

![image](https://github.com/user-attachments/assets/64f6b0c5-4a71-4a72-a220-9bf809e9097c)

---

### 3.2) Als dit gedaan is komt de command prompt tevoorschijn dit ziet er ongeveer zo uit.
![image](https://github.com/user-attachments/assets/e162c610-6c72-4d0b-918e-23992eccd948)

---

### 3.3) En dan om natuurlijk de versie te zien voor je deze command in: ```docker --version```. Als je dit hebt getypt druk je op enter en zie je dit.
![image](https://github.com/user-attachments/assets/993c476d-37d9-481f-9033-dbab30067f8d)

---

### 3.4) Dan heb ik nog enkele ander basiscommando's zoals: ```docker run hello-world```. Deze start een testcontainer om te checken of Docker goed werkt. Docker downloadt dan ook automatisch de 'hello-world image' als je deze nog niet had.
![image](https://github.com/user-attachments/assets/8254cbb7-443b-4983-abed-1b8a70d777f9)

---

### 3.5) Ook heb je nog dit commando: ```docker run -dp 80:80 docker/getting-started``` als je deze in je terminal van je computer zet dan word er op je 'localhost:80' de "Docker getting started" tutorial opgezet.
![image](https://github.com/user-attachments/assets/b2ef9bdf-ca4d-452d-b23b-d5f79fa31974)

![image](https://github.com/user-attachments/assets/3c55e7b7-b6b7-49b5-bd23-7ea7d723f024)

---

### 3.6) Het volgende commando is: ```docker pull ubuntu```. Deze downloadt de officiële "Ubuntu image" van Docker Hub naar je computer. Je kunt ook een specifieke versie downloaden met dit commando: ```docker pull ubuntu:20.04```.
![image](https://github.com/user-attachments/assets/68ca67a4-7a30-463b-847f-daa2b2b5c776)

---

### 3.7) Het vijfde commando is: ```docker ps -a```. Dit toont alle containers op je systeem, dus ook de gestopte. en als je dit commando gebruikt:     ```docker ps -aq``` dan toont het commando prompt alleen de ID's van de containers.
![image](https://github.com/user-attachments/assets/fd878fd8-6578-4ad2-9ba4-2784f5cc7ea8)

---

### 3.8) Het zesde commando is: ```docker images```. Dit toont een lijst van alle images die je lokaal hebt opgeslagen.
![image](https://github.com/user-attachments/assets/8db55eaf-dd77-49cb-bfd6-03873139da5f)

---

### 3.9) Het zevende commando is: ```docker run -it ubuntu bash```. Dit commando start een Ubuntu-container interactief met een Bash-terminal, dit zie je in het home menu van je Docker desktop. Je kunt ook zien of de container actief is door het groene bolletje links van de naam van de container (de 'I' houdt de standaardinvoer open, de 'T' maakt een terminal aan en de 'bash' opent de bash-shell binnenin de container).
![image](https://github.com/user-attachments/assets/4611f994-5949-49d0-b186-ee17cf98d223)

---

### 3.10) En het achtste commando is: ```docker stop <container_id>```. Dit stopt een draaiende container dan gaat het groene bolletje uit. En als je niet weet wat je container_id is dan voor je dit commando uit: ```docker ps -a```.
![image](https://github.com/user-attachments/assets/07e09aa2-8783-4d87-a2a8-6c62b2729211)

![image](https://github.com/user-attachments/assets/54c0717b-bbaf-4c76-917f-4ad151b63a0b)

---

### 3.11) Het laatste commando is: ```docker rm <container_id>```. En dit verwijdert een gestopte container van je systeem.
![image](https://github.com/user-attachments/assets/c0754c57-be06-44a8-b30d-a753857aa21f)

---

# 4) Wat is een Dockerfile?

Een Dockerfile is een tekstdocument met instructies voor het bouwen van een Docker image. Het beschrijft stap voor stap wat je nodig hebt om een "container" op te zetten. Zo kun je je project altijd op dezelfde manier op starten zonder dat er iets veranderd als je het op een andere computer zou opstarten.


# 4.1) Aanmaken van een Dockerfile.

### 4.1.1) Eerst start je met een nieuw mapje aan te maken tussen je bestanden. En als volgt kun je altijd de naam veranderen naar keuze.
![image](https://github.com/user-attachments/assets/acb4b164-b72b-4e62-aa0f-0149ddbfa961)

![image](https://github.com/user-attachments/assets/556b7b86-ac2f-43ca-9cf7-59c126000549)

---

### 4.1.2) Daarna open je, je Visual Studio Code en open je de folder die je zojuist hebt aangemaakt. Als je dit gedaan hebt maak je een 'index.html' file aan om te starten.
![Schermafbeelding 2025-05-26 111847](https://github.com/user-attachments/assets/cdf49881-95dc-4d3e-aad2-6976771457c1)

---

### 4.1.3) Als volgende open je een terminal in je 'VS code' als je dit gedaan hebt selecteer je bijvoorbeeld 'CMD' oftewel het commando prompt.
![image](https://github.com/user-attachments/assets/2df74a95-9cfe-4f87-b937-e0b01df93e8b)

---

### 4.1.4) Daarna typ je in de terminal ```echo. > Dockerfile``` dit zorgt ervoor dat er een lege 'Dockerfile' wordt aangemaakt.
![image](https://github.com/user-attachments/assets/6a5383e1-ae0e-42be-bf27-ebd0177b3ffb)

---

### 4.1.5) Als dit gedaan is moet je in je Dockerfile het volgende schrijven:

```
- FROM nginx:alpine
- RUN rm -rf /usr/share/nginx/html/
- COPY . /index.html /usr/share/nginx/html/
- EXPOSE 8080
```

Dit zorgt ervoor dat er een container wordt aangemaakt op "port:8080" die verbonden in met jouw index.html.
![image](https://github.com/user-attachments/assets/e0af44b0-f55a-48ae-9578-1387d4c62594)

---

# 5) Wat is een Docker Compose?

Docker Compose is een hulpmiddel waarmee ontwikkelaars eenvoudig Docker-toepassingen met meerdere containers kunnen definiëren en uitvoeren.
In plaats van alle containers één voor één met lange docker run-commando’s op te starten, kun je met Docker Compose alles regelen via één configuratiebestand: docker-compose.yml.
Dit maakt het veel eenvoudiger om projecten te beheren die bijvoorbeeld bestaan uit een webserver, een database en andere diensten.

het word vaak gebruikt met bijvoorbeeld:

- Een simpele website tonen via een Nginx-webserver
- Een Python-script draaien samen met een database
- Een klein project met een frontend en backend die samen moeten werken

---

# 5.1) Voorbeeld van een Docker Compose bestand, met uitleg wat er aangemaakt wordt.

### 5.1.1) eerst ga je terug je terminal openen en gebruik je terug 'CMD' als jouw terminal dan typ je hierin: ```echo. > docker-compose.yml``` om een docker-compose bestand aan te maken.
![image](https://github.com/user-attachments/assets/4398f3ef-5bb1-4c02-ab89-05dc18cf4692)

Vervolgens typ je dit in jouw lege docker-compose bestand:

```
- version: "3"
- services:
  - nginx:
    - image: nginx:alpine
    - ports:
      - "8080:80"
    - volumes:
      - ./index.html:/usr/share/nginx/html/index.html
```

Dit zorgt ervoor dat er een Docker Compose wordt opgestart op basis van een nginx:alpine (webserver), de poort 8080 word aan je computer gekoppeld zodat als je volgende stap uitvoert dit kunt zien op je localhost, en de volumes zorgt ervoor dat je index.html gekoppeld word aan de container.
![image](https://github.com/user-attachments/assets/4a9db286-7a2c-4ce7-a4dc-801bbb80e39f)

---

### 5.1.2) en dan de laatste stap om te zien of je Docker Compose werkt doe je ```docker-compose up```. daarna word er iets uitgevoerd in je terminal als dit goed is gegaan kun je in je browser vanboven "localhost:8080" uitvoeren.
![image](https://github.com/user-attachments/assets/b1088a88-b56e-4ffe-9fbf-8d70b48908bc)

![image](https://github.com/user-attachments/assets/4d7ebbfb-b982-4129-81c2-8e4b197b2c29)




















