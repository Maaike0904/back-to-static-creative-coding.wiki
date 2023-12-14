# Analyseren
## Concept
<img width="1375" alt="Scherm­afbeelding 2023-12-06 om 14 56 14" src="https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/31d96513-09ef-48ab-a00c-07f5708c50fc">

## Inspiratiebord
<img width="574" alt="Scherm­afbeelding 2023-12-07 om 21 14 29" src="https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/5811152d-a4b4-4205-aeab-5af02e225ac9">

# Ontwerpen
## Schetsen
![WhatsApp Image 2023-12-08 at 12 58 04](https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/78f01371-ae17-444b-a57c-db77b9385f9a)
![WhatsApp Image 2023-12-08 at 12 58 04](https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/8ea19c24-ee41-4439-b4b2-2843449af59c)
![WhatsApp Image 2023-12-08 at 13 05 58](https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/0c91eb5d-892a-4a6e-8dec-9cd86d6e5222)


# Bouwen
In mijn code heb ik veel javascript gebruikt voor het laten stuiteren van de ballen. Ik heb ook een font animation gemaakt. Over deze 2 stukken code leg ik hier onder meer uit.

### Variable font animation
```CSS
  h2 {
    color: white;
    font-size: 1.3rem;
    padding-bottom: 1rem;
    font-family: "Montserrat", sans-serif;

    animation-duration: 1000ms;
    animation-timing-function: linear;
    animation-iteration-count: infinite;
    animation-name: font-animation;
  }

  @keyframes font-animation {
    0% {
      font-variation-settings:
        "wght" 100;
    }
    100% {
      font-variation-settings:
        "wght" 1000;
    }
  }
```
Ik heb in mijn h2 een animation duration toegevoegd (hoe lang de animatie duurt),
een animation timing function (de animatie is in tijd gelijk verdeeld, word even snel groot en even snel klein),
een animation iteration count op infinite (de animatie blijft zich oneindig herhalen), 
en een animation name. Deze animation name gebruik om de keyframes aan te koppelen.

Bij de keyframes heb ik 0% en 100% gebruikt. Zo vind de animatie binnen de 0 en 100 procent plaats. Deze animatie is dat het font van dikte veranderd van een weight van 100 naar een weight van 1000. Zo krijg je een mooie transitie.

### Balletjes animatie
Voor de animatie van de balletjes is veel javascript gebruikt, omdat ik nog niet heel goed ben in javascript heb ik er juist wel voor gekozen om het te gebruiken. Wel heb ik heel veel comments toegevoegd bij elk stukje code zodat ik weet wat ik er allemaal is gebruikt en wat je allemaal nodig hebt voor deze animatie.
```Javascript
 // Canvas id word aangesproken
    var canvas = document.getElementById("canvas");
    //  Hier wordt de 2D-context van het canvas verkregen en toegewezen aan de variabele c. Deze context wordt vaak gebruikt voor het tekenen van grafische elementen op het canvas.
    var c = canvas.getContext("2d");
    // Breedte van het canvcas geef je een variabele
    var tx = window.innerWidth;
    // Hoogte van het canvas geef je een variabele
    var ty = window.innerHeight;
    canvas.width = tx;
    canvas.height = ty;

    // Plek van de muis word gevolgd
    var mousex = 0;
    var mousey = 0;

    addEventListener("mousemove", function () {
      mousex = event.clientX;
      mousey = event.clientY;
    });

    // "zwaartekracht"
    var grav = 0.99;

    // Roze kleur word ingesteld
    function pinkColor() {
      return "rgba(255, 192, 203, 0.6)"; // Roze kleur met 60% transparantie (0.6)
    }

    // Er word een functie aangemaakt voor het ball element
    function Ball() {
      // De roze kleur word aangesproken die we eerder hebben ingesteld
      this.color = pinkColor();
      // De radius wordt ingesteld op een willekeurige waarde tussen 14 en 34 (20 + 14), waardoor de straal van de bal varieert.
      this.radius = Math.random() * 20 + 14;
      // Hier wordt startradius ingesteld op dezelfde waarde als radius op het moment dat hij word aangemaakt. Dit lijkt te worden gebruikt om de oorspronkelijke straal van de bal te onthouden.
      this.startradius = this.radius;
      //  De x-positie (this.x) wordt willekeurig ingesteld binnen het canvas, rekening houdend met de grootte van de bal.
      this.x = Math.random() * (tx - this.radius * 2) + this.radius;
      // Dit hetzelfde als voor de x-positie
      this.y = Math.random() * (ty - this.radius);
      // De dy (delta-y) eigenschap wordt ingesteld op een willekeurige waarde tussen 0 en 2, wat de verticale snelheid van de bal voorstelt.
      this.dy = Math.random() * 2;
      //  De dx (delta-x) eigenschap wordt ingesteld op een willekeurige waarde tussen -5 en 5, de horizontale snelheid van de bal.
      this.dx = Math.round((Math.random() - 0.5) * 10);
      // De vel (snelheid) eigenschap wordt ingesteld op een willekeurige waarde tussen 0 en 0.2. Dit is de snelheid van de bal.
      this.vel = Math.random() / 5;
      // Een methode genaamd update wordt gedefinieerd op het balobject. Deze methode wordt gebruikt om de weergave van de bal bij te werken op basis van zijn huidige eigenschappen.
      this.update = function () {
        // Bal word getekend met de waardes die we hierboven hebben ingesteld
        c.beginPath();
        c.arc(this.x, this.y, this.radius, 0, 2 * Math.PI);
        c.fillStyle = this.color;
        c.fill();
      };
    }

    // Hier wordt een lege array genaamd bal gedeclareerd. Deze array zal worden gebruikt om de balobjecten op te slaan.
    var bal = [];
    // Dit is een for-lus die 50 keer wordt doorlopen. De lus heeft een teller i die begint bij 0 en wordt verhoogd met 1 bij elke iteratie. De lus zal doorgaan zolang i kleiner is dan 50.
    for (var i = 0; i < 50; i++) {
      // Binnen de lus wordt een nieuwe instantie van het Ball object gemaakt met behulp van de constructorfunctie Ball(). Deze nieuwe instantie wordt vervolgens toegevoegd aan de array bal met behulp van de push-methode
      bal.push(new Ball());
    }

    // Deze functie word gebruikt om een animatie te maken op basis van de eerder gedefinieerde ballen en hun gedrag.
    function animate() {
      if (tx != window.innerWidth || ty != window.innerHeight) {
        tx = window.innerWidth;
        ty = window.innerHeight;
        canvas.width = tx;
        canvas.height = ty;
      }
      // Deze blok code controleert of de breedte (tx) of hoogte (ty) van het venster zijn gewijzigd sinds de laatste frame. Als dat het geval is, worden de variabelen tx en ty bijgewerkt met de actuele breedte en hoogte van het venster, en het canvas wordt opnieuw ingesteld op deze nieuwe grootte.

      // Dit vraagt de browser aan om de functie animate opnieuw aan te roepen voordat de volgende repaint plaatsvindt. Hiermee wordt een soepele animatieloop gemaakt.
      requestAnimationFrame(animate);
      // Dit zorgt ervoor dat het canvas aan het begin van elk frame wordt gewist om de oude posities van de ballen te verwijderen voordat de bijgewerkte posities worden getekend.
      c.clearRect(0, 0, tx, ty);
      // Deze for-lus itereert over alle ballen in de array bal en voert een reeks bewerkingen uit op elk balobject.
      for (var i = 0; i < bal.length; i++) {
        // Dit roept de update-methode aan voor het huidige balobject. Deze methode was eerder gedefinieerd in de Ball constructor en is verantwoordelijk voor het tekenen van de bal op het canvas.
        bal[i].update();
        // Hier worden de x- en y-posities van elk balobject bijgewerkt op basis van hun snelheid (dy en dx).
        bal[i].y += bal[i].dy;
        bal[i].x += bal[i].dx;
        // Dit deel controleert of de bal de onderkant van het canvas heeft bereikt. Als dat het geval is, wordt de verticale snelheid (dy) omgekeerd (vermenigvuldigd met -1) en vermenigvuldigd met de zwaartekrachtconstante (grav).
        if (bal[i].y + bal[i].radius >= ty) {
          bal[i].dy = -bal[i].dy * grav;
        }
        // Als de bal nog niet de onderkant heeft bereikt, wordt de verticale snelheid verhoogd met de snelheid (vel) van de bal.
        else {
          bal[i].dy += bal[i].vel;
        }
        // Hier wordt gecontroleerd of de bal de rechter- of linkergrens van het canvas heeft bereikt. Als dat het geval is, wordt de horizontale snelheid (dx) omgekeerd (vermenigvuldigd met -1).
        if (bal[i].x + bal[i].radius > tx || bal[i].x - bal[i].radius < 0) {
          bal[i].dx = -bal[i].dx;
        }
        // Hier wordt gecontroleerd of de muis zich binnen een bepaald gebied rondom een bal bevindt (mousex en mousey worden gebruikt om de muispositie bij te houden). Als dat het geval is en de straal van de bal is kleiner dan 70, wordt de straal van de bal met 5 verhoogd. Anders, als de straal groter is dan de oorspronkelijke straal, wordt de straal met 5 verminderd. Dit creëert een interactie waarbij ballen groter worden als de muis zich in de buurt bevindt, en kleiner als dat niet het geval is.
        if (
          mousex > bal[i].x - 20 &&
          mousex < bal[i].x + 20 &&
          mousey > bal[i].y - 50 &&
          mousey < bal[i].y + 50 &&
          bal[i].radius < 70
        ) {
          bal[i].radius += 5;
        } else {
          if (bal[i].radius > bal[i].startradius) {
            bal[i].radius += -5;
          }
        }
      }
    }

    animate();
    //  Deze intervalfunctie voegt elke 400 milliseconden een nieuwe bal toe aan de bal-array en verwijdert tegelijkertijd de oudste bal uit de array. Het resultaat is dat er elke 400 milliseconden een nieuwe bal wordt gecreëerd, en na verloop van tijd zal het aantal ballen in de array constant blijven, omdat er één wordt toegevoegd en één wordt verwijderd.
    setInterval(function () {
      // Voegt een nieuwe bal toe aan het einde van de bal-array door een nieuw Ball-object te maken met behulp van de constructorfunctie Ball() en het toe te voegen aan het einde van de array met push.
      bal.push(new Ball());
      // Verwijdert het eerste element uit de bal-array (index 0) met behulp van splice. Hierdoor blijft het aantal ballen in de array constant, wat een visueel effect creëert waarbij het lijkt alsof nieuwe ballen continu worden gegenereerd en de oudste ballen verdwijnen.
      bal.splice(0, 1);
    }, 400);
```

# Integreren
Ik heb mijn website via Netlify en Vercel live gezet, maar de background-image verdwijnt helaas. [Hier](https://back-to-static-creative-coding-gamma.vercel.app/) is de live link naar mijn footer. 

# Testen
## W3C validator
Ik heb mijn code door de w3c validator gehaald
<img width="1185" alt="Scherm­afbeelding 2023-12-08 om 12 37 31" src="https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/b7473a95-0492-4d64-adef-5f5ebf2c168b">

## Zonder javascript
<img width="657" alt="Scherm­afbeelding 2023-12-08 om 12 43 11" src="https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/74e9ab3d-0fb3-4622-bc29-60c3af059421">
Ik heb mijn website getest en javascript uit gezet. Hier kun je zien dat de balletjes verdwijnen (logisch) maar dat de font transition wel blijft omdat het met css is gemaakt. De footer blijft functioneel
<img width="1262" alt="Scherm­afbeelding 2023-12-08 om 12 45 25" src="https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/50bb3fa0-dd57-4cad-9ced-42f08d614fd4">



