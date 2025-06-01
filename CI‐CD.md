# 1) Wat is CI/CD?

CI staat voor: "Continuous Integration" en CD staat voor: "Continuous Deployment". 

Een CI/CD pipeline is het volledige proces dat begint bij het schrijven van de code tot aan het uitrollen in productie. Dit proces bestaat meestal uit een reeks geautomatiseerde stappen die elk aspect van softwareontwikkeling ondersteunen: van integratie, testen, en goedkeuring tot aan implementatie.

Het gebruik van een CI/CD pipeline is een belangrijk onderdeel van DevOps automatisering, omdat het de processen stroomlijnt, fouten reduceert en de snelheid van softwareleveringen verhoogt.

---

## 2) Voordelen van CI/CD.

- **Snellere releases:** dankzij de geautomatiseerde processen kunnen ontwikkelaars vaker en sneller software leveren.

- **Betere kwaliteit van code:** doordat elke verandering direct wordt getest, worden bugs en andere problemen eerder opgespoord en opgelost.

- **Risicobeperking:** kleinere en frequente updates maken het makkelijker om fouten op te sporen en te corrigeren, waardoor het risico op grote problemen afneemt.

- **Efficiëntie:** handmatige stappen worden geminimaliseerd, wat tijd en moeite bespaart voor ontwikkelaars.

- **Betere samenwerking:** CI/CD pipelines bevorderen de samenwerking binnen teams doordat iedereen werkt aan een gedeelde codebase en directe feedback krijgt over de impact van hun werk.

---

# 3) Opzetten van een CI/CD pipeline.

### 3.1) Eerst maak je 2 mapjes aan op je bureaublad deze noem je zoals bij mij zoiets als: "Clone" en "IT landscape CI-CD" 
![image](https://github.com/user-attachments/assets/830a9402-7f82-408a-896c-6fb47eeffb1a)

---

### 3.2) Nu gaan we eerst nog een basis image maken voor de applicatie die kun je bijvoorbeeld terugvinden op deze link: "https://docs.docker.com/get-started/02_our_app/" als je dan een klein beetje naar beneden scrolt krijg je dit commando te zien ```git clone https://github.com/docker/getting-started-app.git``` en dat kopieer je.

---

### 3.3) Daarna heb open je het mapje van "Clone", als je daarin zit druk je op je rechtermuisknop, dan zie je een klein venstertje dan druk je daar helemaal vanonder op: "Meer opties weergeven" en dan druk je op: "Open git bash here" (daarvoor moet je natuurlijk wel "git bash" hebben gedownload op je computer), als dit gedaan is kom je op volgend scherm terecht.
![image](https://github.com/user-attachments/assets/13b9f3e5-f09b-4820-ba87-8fab8f2fbfcc)

---

### 3.4) Als je git bash geopend is dan plak je hier het gekopieerde commando van daarjuist hierin en het resultaat zou er dan zo moeten uitzien.
![image](https://github.com/user-attachments/assets/20ffb7db-e6ca-4f52-9959-92876a2eeff4)

En dan staat dit ook in je mapje van waar je jouw git bash hebt geopend.
![image](https://github.com/user-attachments/assets/de3fd871-b965-45ea-b3c4-6ce9a802815e)

---

### 3.5) Als dat allemaal al gebeurd is ga je naar je 'Github repository' en kopieer je jouw github URL deze staat normaal midden in je scherm als je jouw repo opent en er nog niks is geconnecteerd met jouw repository, daarna open je ook in het mapje "IT landscape CI-CD" je 'git bash' en typ je daarin ```git clone <URL>``` en druk je op enter.

---

### 3.6) Dan open je zowel het mapje "Clone" als het mapje "IT landscape CI-CD" en je zet ze naast elkaar open. In het mapje Clone heb nog een mapje zitten, die open je ook. Als volgende selecteer je alles wat er in de map van Clone zit buiten het bovenste bestand ".git" dit NIET, als je het geselecteerd heb sleep je deze bestanden naar het mapje van IT landscape CI-CD.
![image](https://github.com/user-attachments/assets/638eea1f-de11-45eb-ba46-93cdb1f99887)

Als dat gebeurt is kun je het mapje van "Clone" eigenlijk sluiten vanaf nu werken we alleen nog maar in het mapje "IT landscape CI-CD". Dan maak je een nieuw mapje aan genaamd "app" en hier sleep je de bestanden: "package.json", "yarn.lock", "spec", "src" in. 

![image](https://github.com/user-attachments/assets/1e579516-d2ee-40a1-b796-9607bb15e2f9)

Daarna maak je nog een mapje aan genaamd ".github", je opent deze en daar maak nog een mapje in genaamd "workflows" die open je ook en maak je een tekstbestand aan "build.yml"  dan krijg je een melding en druk je op "ja" 

---

### 3.7) Nu open je jouw VS code en dan open je daar niet het mapje "IT landscape CI-CD" maar wel het mapje "IT-landscape" dit is de naam van je repo die je daarjuist hebt gecloned.
![image](https://github.com/user-attachments/assets/168a7668-71cd-467b-bf16-862517585c7a)

---

### 3.8) Als je project juist geopend is in je VS code dan voeg je er een extra "dockerfile" en een "package.json" file aan toe.
![image](https://github.com/user-attachments/assets/294c807d-fe89-4ab3-98ee-182e5dc1ab61)

---

### 3.9) Nu open je jouw dockerfile en zet je er deze code in:

```
FROM node:latest
WORKDIR /usr/src/app
COPY package.json ./
RUN npm install
COPY . .
EXPOSE 4000
CMD [ "node", "index.js" ]
```

---

### 3.10) Daarna zet je in de package.json file deze code:

```
{
  "name": "101-app",
  "version": "1.0.0",
  "main": "index.js",
  "license": "MIT",
  "scripts": {
    "prettify": "prettier -l --write \"**/*.js\"",
    "test": "jest",
    "dev": "nodemon src/index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mysql2": "^2.3.3",
    "sqlite3": "^5.1.2",
    "uuid": "^9.0.0",
    "wait-port": "^1.0.4"
  },
  "resolutions": {
    "ansi-regex": "5.0.1"
  },
  "prettier": {
    "trailingComma": "all",
    "tabWidth": 4,
    "useTabs": false,
    "semi": true,
    "singleQuote": true
  },
  "devDependencies": {
    "jest": "^29.3.1",
    "nodemon": "^2.0.20",
    "prettier": "^2.7.1"
  }
}
```

---

### 3.11) En zet je in je build.yml deze code (deze file vind je in het bestand onder het ".github" mapje):
maar in de code staat ergens ```with: images: jensberckmans/testjodejsapp``` maar waar "jensberckmans staat moet je jouw eigen "Docker" username zetten.

```
name: go publish the docker image to the Docker Hub

on:
  push:
    branches: ['main']

jobs:
  push_to_registry:
    name: push your docker image to the Docker Hub
    runs-on: ubuntu-latest
    steps:
      - name: look in the repo
        uses: actions/checkout@v3
      
      - name: signing in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Collect Docker metadata, including tags and labels.
        id: meta
        uses: docker/metadata-action@98669ae865ea3cffbcbaa878cf57c20bbf1c6c38
        with:
          images: jensberckmans/testjodejsapp
      
      - name: first you build the docker image after that you push the image
        uses: docker/build-push-action@ad44023a93711e3deb337508980b4b5e9bcdc5dc
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

---

### 3.12) Nu ga je terug naar je github repository dan druk je op "Settings" scrol je een beetje naar beneden en druk je op "Secrets and variables" links in het kleine menu'tje en daarna op "actions" 
![image](https://github.com/user-attachments/assets/ed689006-fcef-4b1d-8d3b-2faf0571fd3c)

---

### 3.13) Dan kom je op een scherm terecht en als je daar beetje naar beneden scrolt zie je "New repository secret" staan hier druk je op.
![image](https://github.com/user-attachments/assets/560d56d8-648a-4585-806a-2ae4db4f30b5)

---

### 3.14) Daarna als je daarop hebt gedrukt zet je bij naam letterlijk: 'DOCKER_USERNAME' en beneden bij die "secret" je username van je docker, als je dat hebt geschreven druk je op "add secret".
![image](https://github.com/user-attachments/assets/3ad3b9c1-f5ab-4711-b0c4-fbe9637f4b4e)

---

### 3.15) Nu ga je terug een nieuw secret aanmaken en als naam typ terug letterlijk: "DOCKER_PASSWORD" en beneden bij de secret zet je jouw docker paswoord.
![image](https://github.com/user-attachments/assets/1998e204-9507-4f61-958b-60654fa1516b)

Dan ziet het er zo uit bij jouw "Secrets and variables" als je jouw username en password hebt ingegeven.
![image](https://github.com/user-attachments/assets/5ff8106f-206d-4838-92c9-e6b126855b1b)

---

### 3.16) Als dat gedaan is open je in jouw VS code een 'git bash' terminal en typ je ```npm install``` 
![image](https://github.com/user-attachments/assets/70362c1d-e471-4acc-b1c1-bc8e9114f55e)

---

### 3.17) Nu open je terug vanuit jouw "IT landscape CI-CD" een git bash terminal en typ je ```git add .```

---

### 3.18) Als het klaar met laden typ je ```git commit -m "repo-test"```

---

### 3.19) Als dat klaar is met laden typ je nu ```git push```

---

### 3.20) Als dat ook klaar is met laden ga je terug naar jouw github klik je vanboven op "actions" en wacht je tot je een groen of blauw bolletje ziet en dan ben je klaar. Als je een rood bolletje ziet druk je op de naam van de commit en kijk je wat er fout is en pas je dit aan.
![image](https://github.com/user-attachments/assets/7b11b7b9-2eda-4441-bc83-4b21e60c248a)







