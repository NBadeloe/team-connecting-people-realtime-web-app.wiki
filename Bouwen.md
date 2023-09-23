# Bouwfase - Realtime Interactie met Socket.IO. 

## Pop up
HTML:
``` html 
   <section>
            <section class="info-pop" id="info-pop">
                
                <h1>Werk samen om een virtueel plantje te laten groeien</h1>
               
                <p> 
                    Groei jou plantje door het water en zon te te geven.<br>
                    Gebruik de groene knop hier onder om je plantje te laten groeien
                </p>
           
                    <h3 class="close" onclick="closeModal()">Got it!</h3>
                
            </section>
``` 

```js 
//INFO POP

//spreek de section aan en sla het op als een variable
var modal = document.querySelector('.info-pop');
//spreek de button aan en sla het op als een variable
var btn = document.getElementsByClassName("close")
// haal pot top en pot op en sla dit op in een object.
var potTop = document.querySelector('.pot-top')
var pot = document.querySelector('.pot')

//TODO kijk of display meer via css kan(maak issue)
// als er op kruisje wordt gedrukt dan sluit de modal en is het potje weer in beeld
function closeModal(){
  modal.style.display = "none"
  pot.style.display ="block"
  potTop.style.display ="block"
}
//als de modal open hide de planten pot
if(document.querySelector(".info-pop").style.display != "none") {
 
  pot.style.display = "none"
  potTop.style.display = "none"
}

```

📅 25-05-2023

Deze wiki-pagina documenteert de bouwfase waarin we Socket.IO gebruiken om gebruikers samen te laten werken aan het bevorderen van de groei van een virtuele plant. Het doel van deze fase is om een interactieve omgeving te creëren waarin gebruikers gezamenlijk zorgen voor de groei en ontwikkeling van de virtuele plant.



 

## Architectuur
De architectuur van het realtime interactie gedeelte omvat de volgende componenten:
- Server: Een Node.js-server die Socket.IO, EJS en Express gebruikt om realtime communicatie en dynamische HTML-rendering mogelijk te maken.
- Client: Een applicatie die Socket.IO gebruikt om te communiceren met de server.

```
                +--------------+
                |    Client    |
                +------+-------+
                       |
                       | Socket.IO
                       |
                +------+-------+
                |    Server    |
                +------+-------+
                       |
                       | EJS & Express
                       |
                +------+-------+
                |   Database   | API
                +--------------+

```

##  Belangrijke beslissingen 
Tijdens deze bouwfase zijn de volgende belangrijke beslissingen genomen:

- In plaats van de plant animatie met LottieFiles te bouwen, hebben we gekozen voor een interactieve animatie van CodePen. ([voorbeeld Codepen](https://codepen.io/mcp96/pen/BaqMoao)). Dit besloten we omdat we anders te veel tijd zouden besteden aan JavaScript en het begrijpen van de implementatie van LottieFiles. We zijn al bekend met keyframes en JavaScript-interacties, zoals event listeners, class lists, query selectors, enzovoort. Daarom is het voor ons makkelijker om ermee te werken en te begrijpen.   

- Tijdens het herbouwen van de CodePen-animatie realiseerden we ons dat het beter was om onze aandacht te richten op het implementeren van de socket.emit-events. Dit is namelijk de focus van deze sprint.

## Mijlpalen

Tijdens de bouwfase zijn de volgende mijlpalen bereikt:

- Opzetten van Socket.io-server in de oude code en het configureren van benodigen modules, zoals: Express, Node.js ejs. Tijdens en opzetten zijn we een aantal bevinden tegengekomen: 
- Implementeren van de socket.oi client-side gedeelte, zodat de socket.emit(gebruiker 1) wordt teruggeven aan de server en de client-side.js functies er vervolgens weer voor zorgen dat UI(visuele) wordt getoond aan de andere gebruikers.

<img width="500" alt="Screenshot 2023-05-25 at 15 24 22" src="https://github.com/TessaViergever/team-connecting-people-realtime-web-app/assets/106346778/04359ddf-8697-4792-b08d-866e311b5472">



## Codevoorbeelden

Hier volgen enkele codevoorbeelden die tijdens de bouwfase zijn gemaakt:

- 1. Installatie & configuratie Socket.IO-server:

1.1 Bevindingen:

```
// Express-applicatie en HTTP-server initialiseren
import { Server } from "socket.io";
import { createServer } from "http";
import express from "express";

const app = express();
const http = createServer(app);
const ioServer = new Server(http);
const port = process.env.PORT || 4242;

```

- 2. Verbinding maken met Socket.IO-client 

2.1 Bevindingen: 

```
let ioServer = io();

```

- 3. Het definiëren en afhandelen van Socket.IO-events op de server:

3.1 Bevindingen: 

```
// Start de socket.io server op
ioServer.on("connection", (socket) => {
  console.log("a user connected");

  socket.on("disconnect", () => {
    console.log("user disconnected");
  });

```

- 4. Het definiëren en afhandelen van Socket.IO-events op de server:

4.1 Bevindingen: 

```
// Start de socket.io server op
ioServer.on("connection", (socket) => {
  console.log("a user connected");

  socket.on("disconnect", () => {
    console.log("user disconnected");
  });

```

-  5. Het emitten (verzenden van de stap naar de socket.io, na de click functie.

5.1 Wanneer de gebruiker op een knop klikt in de UI, wordt het overeenkomstige "step" event verzonden naar de ioServer, 

```
document.addEventListener("DOMContentLoaded", function () {
  dropSeedButton.addEventListener("click", function () {
    ioServer.emit("step", 1);
  });
  addSunButton.addEventListener("click", function () {
    ioServer.emit("step", 2);
  });

  addWaterButton.addEventListener("click", function () {
    ioServer.emit("step", 3);
  });

  let counter = 1;

6.0 wanneer de gebruiker voor het eerst de pagina bezoekt krijgen zij een info pop up


  addMoreWaterButton.addEventListener("click", function () {
    ioServer.emit("step", 4);
  });
});

```
6.0 wanneer de gebruiker voor het eerst de pagina bezoekt krijgen zij een info pop up(Nandita)
```
<section>
            <section class="info-pop" id="info-pop">   
                <h1>Werk samen om een virtueel plantje te laten groeien</h1>
                <p> 
                    Groei jou plantje door het water en zon te te geven.<br>
                    Gebruik de groene knop hier onder om je plantje te laten groeien
                </p>
                    <h3 class="close" onclick="closeModal()">Got it!</h3>
            </section>
```
als de know aangeklikt wordt dan word de functie closeModal uitgevoerd.

```

//spreek de section aan en sla het op als een variable
var modal = document.querySelector('.info-pop');
//spreek de button aan en sla het op als een variable
var btn = document.getElementsByClassName("close")
// haal pot top en pot op en sla dit op in een object.
var potTop = document.querySelector('.pot-top')
var pot = document.querySelector('.pot')

//TODO kijk of display meer via css kan(maak issue)
// als er op kruisje wordt gedrukt dan sluit de modal en is het potje weer in beeld
function closeModal(){
  modal.style.display = "none"
  pot.style.display ="block"
  potTop.style.display ="block"
}
//als de modal open hide de planten pot
if(document.querySelector(".info-pop").style.display != "none") {
 
  pot.style.display = "none"
  potTop.style.display = "none"
}

```

### Materiaal bouwfase
* [socket.io](https://socket.io/)
* [socket.io documentatie](https://socket.io/docs/v4/)
* [Barebonechat voorbeeld van ju5tu5@github](https://github.com/ju5tu5/barebonechat)