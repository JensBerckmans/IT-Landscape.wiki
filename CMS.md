# 1) Wat is WordPress?

WordPress is veruit het populairste ‘Content Management Systeem’ (CMS). Zo'n CMS zorgt ervoor dat je makkelijk je eigen website bouwt. Het is een hulpmiddel dat je helpt om inhoud op je website te beheren en te maken.

WordPress werkt met een handig controlepaneel, van waaruit je alles controleert. Je kan dus alles in je browser regelen, en hoeft geen extra software te downloaden.

### 1.1) Waarom heb ik WordPress als mijn CMS gekozen?

Ik heb dit gekozen omdat dit de populairste is dat je vind op het internet en dus waarschijnlijk ook 1 van de beste en doordat dit 1 van de bekendste is kan je hier ook veel van op het internet vinden moest er iets niet goed lukken of als je iets niet vind.

# 2) Editors, achterliggende programmeertalen en populaire websites die gebruik maken van WordPress.

### 2.1) Editors

Gutenberg Editor (Blok Editor): De [Block Editor](https://wordpress.org/gutenberg/) is een modern paradigma voor het bouwen en publiceren van WordPress-sites. Het maakt gebruik van een modulair systeem van blokken om content samen te stellen en op te maken en is ontworpen om rijke en flexibele lay-outs te creëren voor websites en digitale producten.

### 2.2) Achterliggende programmeertalen.

- PHP: Het contentmanagementsysteem WordPress maakt gebruik van deze programmeertaal als Back-end.
- My-SQL database: Alle content wordt opgeslagen in deze programmeertaal als database.
- HTML, CSS, JS: Voor de structuur van de frontend wordt HTML gebruikt, CSS voor de stijl en JavaScript voor de interactieve functies.

### 2.3) populaire websites die gebruik maken van WordPress

- NASA
- Spotify
- META Newsroom

# 3) Opstart-instructies van jouw CMS (WordPress)

## 3.1) Stapsgewijze instructies om jouw CMS op te starten

3.1.1) Als eerst moet je Docker Desktop hebben gedownload normaal is dit al gebeurd als je het hele stappenplan hebt gevolgd elders kun je dit makkelijk doen in het hoofdstuk: "Docker" daar word dit als eerste uitgelegd hoe dit moet. 

Stel je hebt Docker Desktop toch nog niet gedownload je kunt het doen als je deze link verder volgt: https://www.docker.com/products/docker-desktop/

3.1.2) Als volgende gaan we een "docker-compose.yml" file aanmaken in 'VS code', het is belangrijk dat die ook exact zo noemt. We zullen daar gebruik maken van WordPress en een MySQL-database. Als de file is aangemaakt dan ga je volgende code erin zetten:

```
version: "3"

services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_NAME: testdb
      WORDPRESS_DB_USER: testuser
      WORDPRESS_DB_PASSWORD: testpassword
    networks:
      - wordpressnet
    volumes:
      - wordpress_data:/var/www/html

  #Database
  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: testdb
      MYSQL_USER: testuser
      MYSQL_PASSWORD: testpassword
    networks:
      - wordpressnet
    volumes:
      - db_data:/var/lib/mysql

networks:
  wordpressnet:
    driver: bridge

volumes:
  wordpress_data:
  db_data:
```
![image](https://github.com/user-attachments/assets/bc6d1c1c-3604-46fe-b92b-f31c6e07aaaf)







