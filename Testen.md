# Testen
In de testfase controleer je of jouw aanpassingen werken zoals bedoeld. Zoals je weet gaat de testfase over jouw eindgebruikers. In mijn geval hadden we issues met de z-index van  de planten pot. om dat dit hoog stond was de modal niet zichtbaar. ik heb dit kunnen oplossen de de onderstaande code:
```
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

## Doe een user-test met medestudenten of familieleden. Bereid de test voor met een testplan en noteer je plan én je bevindingen in de wiki.
## Doe een accessibility test met lighthouse - vergeet niet de handmatige tests uit te voeren - en noteer je bevindingen in de wiki.
## Doe een performance test met lighthouse en noteer je bevindingen in de wiki.
## Doe tenslotte een acceptatietest door jouw relatiegeschenk te presenteren aan de opdrachtgever en noteer je bevindingen in de wiki.
