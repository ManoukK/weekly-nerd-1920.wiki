> tutorial: https://3dtransforms.desandro.com/cube

> Mijn 3D kubus: https://codepen.io/manoukk/pen/qBdzXzO

### 1. de basis setup
Allereerst maak je in html en css de basis. In html heb ik 6 div's aangemaakt met een naam erin zodat je later weet welke kant het is. Je hoeft geen div’s te gebruiken alleen voor dit voorbeeld vond ik het wel handig. 

``` html
<div class="omgeving">
  <div class="kubus">
    
    <div class="kubusKant voorkant">Voorkant</div>
    <div class="kubusKant achterkant">Achterkant</div>
    <div class="kubusKant rechts">Rechts</div>
    <div class="kubusKant links">Links</div>
    <div class="kubusKant boven">Boven</div>
    <div class="kubusKant onder">Onder</div>
 
  </div>
</div>
```

Elke kant geef je in css een kleur en basis styling:
``` css
.voorkant {
  background-color: lightblue;
}

.achterkant {
  background-color: lightgreen;
}

.rechts {
  background-color: orange;
}

.links {
  background-color: yellow;
}

.boven {
  background-color: purple;
}

.onder {
  background-color: pink;
}

.kubusKant {
  width: 10em;
  height: 10em;
  text-align: center;
}
```

Nu ziet het er zo uit: 

![Schermafbeelding 2020-04-05 om 14 48 21](https://user-images.githubusercontent.com/45541885/78983886-5e0ae480-7b25-11ea-86d1-e8c033051a55.png)

Uiteindelijk wil je dat de kanten achter of bij elkaar zitten. Dit doe je door position absolute te geven. Ik heb de opacity ook op 0.5 gezet zodat je kan zien wat er achter gebeurd. Dat leek mij wel heel leuk. 

Als het goed is ziet je kubus er nu zo uit: 

![Schermafbeelding 2020-04-05 om 14 50 01](https://user-images.githubusercontent.com/45541885/78983911-6c590080-7b25-11ea-8e01-ca2f081e9b94.png)

### 2. 3D setup 

Vervolgens wil je de code vertellen dat je iets in 3d gaat maken. Daarvoor het je deze regels code voor nodig:
``` css
.omgeving {
  width: 20em;
  heigth: 20em;
  perspective: 60em;
}

.kubus {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
}
```

Perspective zorgt ervoor dat het element en de elementen daarin de diepte in kan. Dit wordt de z waarde genoemd. Met de transform-style: preserve-3d vertel je hoe dat element in de 3D diepte komt te staan. Je kan hier ook bijvoorbeeld flat kiezen maar omdat wij een 3D kubus willen maken moet het element wel de diepte in. 

### 3. Elementen in de x of y as draaien
Nu ga je elke kant van de kubus een y of x waarde geven. Dit doe je met dit stukje code: 
Let wel op dat je bij de boven en onderkant de x as gebruikt.

```css
.voorkant {
  background-color: lightblue;
  transform: rotateY(0deg);
}

.achterkant {
  background-color: lightgreen;
  transform: rotateY(180deg);
}

.rechts {
  background-color: orange;
  transform: rotateY(90deg);
}

.links {
  background-color: yellow;
  transform: rotateY(-90deg);
}

.boven {
  background-color: purple;
  transform: rotateX(90deg);
}

.onder {
  background-color: pink;
  transform: rotateX(-90deg);
}
```

Nu ziet de kubus er zo uit. In principe moet je de zijkanten niet kunnen zien. Voor de linker en rechterkant los je dat op door de width en height bij de class omgeving op 10em te zetten. Deze waardes moeten namelijk staan aan de width en height bij de class kubusKant.

![Schermafbeelding 2020-04-05 om 15 03 49](https://user-images.githubusercontent.com/45541885/78984010-a0342600-7b25-11ea-8648-d42c531decaf.png)

``` css
.omgeving {
  width: 10em;
  heigth: 10em;
  perspective: 30em;
}
```

Nu ziet de kubus er zo uit en zie je dat je nog wel de boven en onderkant kan zien. 

![Schermafbeelding 2020-04-05 om 15 06 06](https://user-images.githubusercontent.com/45541885/78983977-90b4dd00-7b25-11ea-8c64-95faae0cf4be.png)

Omdat ik in em werkte kon je lastig de boven en onderkant zien. Toen ik alles ging omzetten naar pixels kwamen de bovenkant en onderkant wel goed te staan. 

Nu ziet de code er zo uit en de kubus zo: 
```css
.kubusKant {
  position: absolute;
  width: 200px;
  height: 200px;
  opacity: 0.5;
}

.omgeving {
  width: 200px;
  height: 200px;
  perspective: 600px;
  margin-top: 3em;
  margin-left: auto;
  margin-right: auto;
}

.kubus {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
}
```

![Schermafbeelding 2020-04-05 om 15 28 17](https://user-images.githubusercontent.com/45541885/78984432-7cbdab00-7b26-11ea-8dd3-e3b6efaacfde.png)

### Nu echt in de diepte werken
Om vervolgens de elementen in de diepte te laten richten moet je gebruik maken van translateZ(100px). Zoals ik eerder al vertelde “heet” de diepte Z. Hiermee vertel je hoe diep je de kubus wilt hebben. Deze waarde zet je in elke transform van een kant van je kubus. translateZ komt na rotateY omdat het element eerst goed gezet moet worden voordat het in de diepte kan staan. 
```css
.voorkant {
  background-color: lightblue;
  transform: rotateY(0deg) translateZ(100px);
}

.achterkant {
  background-color: lightgreen;
  transform: rotateY(180deg) translateZ(100px);
}

.rechts {
  background-color: orange;
  transform: rotateY(90deg) translateZ(100px);
}

.links {
  background-color: yellow;
  transform: rotateY(-90deg) translateZ(100px);
}

.boven {
  background-color: purple;
  transform: rotateX(90deg) translateZ(100px);
}

.onder {
  background-color: pink;
  transform: rotateX(-90deg) translateZ(100px);
}
```

Hier zie je de verschillen in waardes bij translateZ: 
Hier heb ik translateZ(100px) gebruikt

![Schermafbeelding 2020-04-05 om 15 33 26](https://user-images.githubusercontent.com/45541885/78984467-94952f00-7b26-11ea-8c2b-a3e8585e261d.png)

Hier heb ik translateZ(10px) gebruikt

![Schermafbeelding 2020-04-05 om 15 34 23](https://user-images.githubusercontent.com/45541885/78984478-9ced6a00-7b26-11ea-98e3-7ec263e58393.png)

Hier heb ik translateZ(200px) gebruikt

![Schermafbeelding 2020-04-05 om 15 35 09](https://user-images.githubusercontent.com/45541885/78984492-a70f6880-7b26-11ea-9c72-3f19aabe4f7e.png)

Je ziet dat de afstanden groter of kleiner worden. Uiteindelijk wil je dat ze mooi op elkaar aansluiten. Je moet dus goed kijken naar de width en de height van de kanten van de kubus (in mijn geval 200px) en daarvan moet je de helft nemen (100px) zo sluiten alle kanten mooi op elkaar aan. 

### Interactief maken
Met een form er een aantal checkboxes kan je de kubus interactief maken. Dit leg ik ook stap voor stap uit. 

Eerst maak je een formulier in html. Dit kan je gewoon onder de code van je kubus plaatsten
```html
<form class="form">
  <label>
    <input type="radio" name="rotate-cube-side" value="voorkant" checked />         Voorkant
  </label>
  
  <label>
    <input type="radio" name="rotate-cube-side" value="achterkant" /> 
    Achterkant
  </label>
  
  <label>
    <input type="radio" name="rotate-cube-side" value="rechts" /> 
    Rechts
  </label>
  
  <label>
    <input type="radio" name="rotate-cube-side" value="links" /> 
    Links
  </label>
  
  <label>
    <input type="radio" name="rotate-cube-side" value="bovenkant" /> 
    Bovenkant
  </label>
  
  <label>
    <input type="radio" name="rotate-cube-side" value="onderkant" /> 
    Onderkant
  </label>
</form>
```

Het is belangrijk dat je een value meegeeft want aan de hand van die value wordt de juiste kant naar voren gezet. 

Vervolgens geef je in css aan wat er gebeurd als je met javascript de classes toggled. Dat doe je met deze code 
```css
.kubus.show-voorkant  { transform: translateZ(-100px) rotateY(   0deg); }
.kubus.show-rechts  { transform: translateZ(-100px) rotateY( -90deg); }
.kubus.show-achterkant   { transform: translateZ(-100px) rotateY(-180deg); }
.kubus.show-links   { transform: translateZ(-100px) rotateY(  90deg); }
.kubus.show-bovenkant    { transform: translateZ(-100px) rotateX( -90deg); }
.kubus.show-onderkant { transform: translateZ(-100px) rotateX(  90deg); }
```

Eerst geef je de translateZ aan en daarna pas de rotate waarde. Dit is anders dan hoe we het eerst hadden gedaan omdat de kubus nu eerst moet weten welke kant naar voren komt en aan de hand daarvan moet het in de diepte staan. 

In javascript maak je een toggle aan die er show voor zet. Op deze manier kan je dus in css de voorkant “berekenen” zoals we hierboven hebben gedaan. Nu als je op een radio button klikt komt de kant naar voren waar jij op hebt geklikt. 

```js
var cube = document.querySelector('.kubus');
var form = document.querySelector('.form');
var currentClass = '';

function changeSide() {
  var checkedRadio = form.querySelector('input:checked');
  var showClass = 'show-' + checkedRadio.value;
  if ( currentClass ) {
    cube.classList.remove( currentClass );
  }
  cube.classList.add( showClass );
  currentClass = showClass;
}

changeSide();

form.addEventListener( 'change', changeSide );

```


![Schermafbeelding 2020-04-05 om 16 19 55](https://user-images.githubusercontent.com/45541885/78984529-babacf00-7b26-11ea-88b7-3a86aaa46e35.png)

![Schermafbeelding 2020-04-05 om 16 20 04](https://user-images.githubusercontent.com/45541885/78984532-bc849280-7b26-11ea-872f-beabf041997f.png)

### Randen en teksten scherper maken
Misschien was het je al opgevallen dat de randen en teksten blurry worden door het 3D effect. Dat komt omdat de code een soort foto maakt als de kubus voor het eerst wordt geladen. Zodra je ermee gaat spelen door de positie aan te passen worden de teksten en randen blurry omdat het in een andere positie komt. Dit kan je oplossen door deze drie regels in de .kubus class te zetten in css

```css
  transform: translateZ(-100px);
  transform: scale(2.5);
  transform: perspective(500px) translateZ(250px);
```

Dit zorgt ervoor dat de positie opnieuw wordt berekend zodra het van positie is veranderd. Zo voorkom je de blurriness in je kubus.

### Doorzichtige achtergronden zonder dat de borders en tekst mee gaan
In mijn screenshots zie je dat de tekst en borders ook doorzichtig worden. Dit komt omdat ik een opacity heb gezet op elke kubus kant. Je kan dit probleem oplossen door hsla kleur waardes mee te geven aan de background. Daarin kan je gelijk zeggen hoe hoog de opacity moet zijn. 

Als je liever met hex codes werkt, wat ik graag doe kan je ook met een code aangeven hoe hoog de opacity moet zijn. In deze link vind je de hele lijst: https://stackoverflow.com/questions/7015302/css-hexadecimal-rgba

Ik heb bijvoorbeeld gekozen voor deze kleur #00ecff. Nu wil ik meteen de opacity meegeven. Dat kan door 7F achter de code te zetten. 7F is 50%. Nu ziet de hex code er zo uit #00ecff7F en zoals je kan zien is de achtergrond kleur doorzichtig zonder dat de borders en teksten mee gaan. 

![Schermafbeelding 2020-04-06 om 09 29 11](https://user-images.githubusercontent.com/45541885/78984553-d8883400-7b26-11ea-9880-6c591daab4d7.png)