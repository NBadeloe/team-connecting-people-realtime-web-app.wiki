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