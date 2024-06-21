In deze blog ga ik kijken naar de verschillende [`Js fundamentals`](https://javascript.info/). Ik ga hier naar de belangrijke punten kijken die via deze bron word gegeven.

# [`hello, world!`](https://javascript.info/hello-world)
* Je kan een `<script>` invoegen in een `html` bestand, alleen is het beter om dit in een apart bestand te doen wanneer je een website aan het bouwen bent. Zo hou je goede orde in je code 
* Dit stukje code (hieronder) zorgt dat deze melding meteen naar boven komt wanneer je de browser opstart.
```html
 <script>
    alert( 'Hello, world!' );
  </script>
```
* Tegenwoordig kan je het `<script>` atribuut ook een type meegeven.
```html
<script type="text/javascript">
</script>
```
* Zo kan je er ook voor zorgen dat de `js` van een andere URL kan worden gehaald 
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/lodash.js/4.17.11/lodash.js">
</script>
```
* Je kan een `type` en `language` atribuut gebruiken, maar dat is niet per se noodzakelijk. 