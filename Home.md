In deze blog ga ik kijken naar de verschillende [`Js fundamentals`](https://javascript.info/). Ik ga hier naar de belangrijke punten kijken die via deze bron word gegeven.

### Les 1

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

### Les 2

Source: [learnjavascript.online](https://learnjavascript.online/app.html?id=1436)

# Wat gebeurd hier?
```js
function sum(x, y) {
    return x + y;
}
```
```js
function sum(x, y) {
```
Wat hier gebeurd is dat deze moeten worden opgeteld `sum` verteld eigenlijk dat het samen kan worden opgeteld. 
```js
    return x + y;
}
````
Hier word er verteld dat de code moet worden teruggebracht en bij elkaar opgeteld moet worden. `return` geeft eigenlijk aan dat de `function` moet eindigen d.m.v. het antwoord te geven. `return` eindigt en verlaat de `function`

# Oefeningen
Uiteindelijk heb ik de oefeningen gedaan en gebeurde het volgende.

```js
function multiply(a, b) {
    return a*b;

}
```
Mij werd ook geleerd hoe ik moest vermenigvuldigen

### Les 3

# Wat is een `string`?
Het is eigenlijk simpelweg een stukje tekst. 
```js
"This is a string";
'This is another string!'
```
## Hoe spreek je een `string` aan?
Simpel. Je plaatst het stuk tekst in de `js`, waarna je aangeeft dat het dus ook wellicht over een stuk tekst gaat. 
```js
'Dit is een string!'.length;
```
Het `.length` element zorgt er ook voor dat `js` dit gaat zien als een `string`. Hier nog een voorbeeld.

```js
let text = "Hello World";
text.length;
```

## Basic string methods
* `.toLowerCase()`: Zorgt ervoor dat de string alleen met lower case elementen naar voren komt. 
> Waarom krijgt dit element een `()`? Dit heeft er mee te maken je een actie aan het uitvoeren bent. Bij `.length` hoeft dit niet, omdat de waarde al is uitgevoerd.

* `.toUpperCase`: Zorgt ervoor dat alle elementen met een upper case word weergeven. 

## Samengevat
* Je kan een `string` maken door gebruik te maken van `'`of `"`.
* `.length` is een element wat een string maakt van een tekst. 
* `.toUpperCase` maakt je tekst alles in upper case
* `.toLowerCase` maakt je tekst alles in lower case

### Les 4

Je kan specifieke characters aanspreken in een `string`, door gebruik te maken van de `square brackets syntax []`. Je moet de `index` van het element kunnen aangeven welk character hij moet aanspreken.

```js
const language = "JavaScript";

language[0]; //first character
language[1]; //second character
language[2]; //third character
```
Dit kan je overgens ook makkelijk controleren met een `console.log`.
```js
console.log(language[1]);
```
# Combineren met `.length`
Je kan er ook een formule van maken. Hieronder een voorbeeld:
```js
const language = "JavaScript";

language[ language.length - 2 ]; // "p" because it's the second to last character from "JavaScript"
```

## Het `.at(index)` element
Recent is er een neiuwe manier om een character te kunnen lezen. Hieronder een voorbeeld:
```js
const language = "JavaScript";
language.at(0); // "J"
language.at(1); // "a"
language.at(-1); // "t"
language.at(-2); // "p"
```

# Samengevat
* Met `Square brackets [index]` Kan je specifieke elementen aanspreken in een `string`. 
* De `index` begint bij `0`, dus als je het eerste element wilt aanspreken begint het bij 0. 
* Je kan de length combineren met de string om zo een andere character te krijgen
* de `.at()` methode zorgt ervoor dat je characters makkelijk kan aanspreken (kan zowel negatief als positief gebruikt worden).

# Oefening
Na het oefenen kwam dit naar voren
```js 
function getFirstCharacter(Amsterdam) {
    return Amsterdam[0]

}
// Brengt de 'A' terug
```

```js 
function getLastCharacter(Sam) {
    return Sam.at(-1)

}
// Brengt de 'm' terug

```

### Les 5

# Wat is een `substring`?
Is een deel van een `string`. Na het kijken naar het voorbeeld werd het mij duidelijk. Wat er eigenlijk gebeurd is dat dit element naar de elementen van een `string` gaat kijken. 

## Voorbeeld in code
### Eerste oefening

```js
/**
 * @param {string} text
 */
function skipFirstCharacter(text) {
    return text.substring(1)
}

// Sample usage - do not modify
console.log(skipFirstCharacter("Xcode")); // "code"
console.log(skipFirstCharacter("Hello")); // "ello"

```

#### Wat gebeurd hier?
Wat hier eigenlijk gebeurd is dat de eerste lekker van de `string` word overgeslagen en de rest word gelezen. De `substring` kijkt dus binnenin de `string` en de `string` is het gehele object.

### Tweede oefening
```js
export function getDescription(text) {
    return text.substring(0, 10);
    console.log(text); // write something in the BROWSER and see it in the console
}

```
Bij dit voorbeeld moest ik de text naar voren laten komen en er mochten maar 10 characters uit komen. 
```js
 return text.substring(0, 10);
```
Deze text zegt eigenlijk dat de text terug moet komen, maar dat de `substring` maar 10 characters kan bevatten. Dit is bijvoorbeeld handig als mensen een bericht willen achterlaten of je iets wilt opsturen wat niet te lang mag zijn

### Les 6 

# Wat is een `plus operator`?
Dit element zorgt ervoor dat bepaalde formules samenkomen, zoals `1 + 3` word 4. Dit kan ook met strings gedaan worden. zoals:

```js
"Hello" + "World" //"HelloWorld"
```
Dit kan handig zijn bij het maken van bijvoorbeeld een voornaam en een achternaam samenvoegen
```js
let prefix = "Mrs.";
let name = "Sam";
let string = prefix + " " + name; // "Mrs. Sam"
```
Je zou er ook variabele voor kunnen gebruiken om zo de naam naar voren te kunnen krijgen.
```js
let name = "Sam";
name += " Blue";
console.log(name); // "Sam Blue"
```

## Oefening

### Eerste oefening
Deze had ik opzich al snel opgelost
```js
function concatInitials(firstNameInitial, lastNameInitial) {
 return String(firstNameInitial + lastNameInitial)
}
```
Hierbij moet je namen samenvoegen door een `return` command te maken en de string een formule mee te geven van wat moet worden samengesteld.

### Tweede oefening
![image](https://github.com/SamaraFellaDina/js-fundamentals/assets/144009778/e661d87b-8d7e-42c2-b786-64c6cb962800)

Ik vond deze wat lastiger maar ik ga het even uitleggen. Wat hier gebeurd is dat er van de text, maar 10 characters terug mogen komen maximaal en dat er `...` puntjes aanwezig zijn

```js
/**
 * @param {string} text
 */
export function getDescription(text) {
    return text.substring(0,10)+"..."
    
    console.log(text); // write something in the BROWSER and see it in the console

}

````


