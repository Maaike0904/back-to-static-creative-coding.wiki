# Analyseren
## Concept
Uit de conceptroulette kreeg ik het volgende onderwerp:
<img width="1262" alt="Scherm­afbeelding 2023-12-12 om 13 28 04" src="https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/44b3ab69-6d16-4773-9747-dc92441cfa3b">

# Bouwen
## Balletje effect:
### HTML
```HTML
  <ul class="menu">
      <li><a href="/over">Over</a></li>
      <li><a href="/expertise">Expertise</a></li>
      <li><a href="/#projecten">Projecten</a></li>
      <li><a href="/#kennisbank">Kennisbank</a></li>
      <li><a href="/team">Team</a></li>
      <li><a href="/contact"><span>Contact</span></a></li>
      <div class="cursor"></div>
    </ul>
```
### CSS
```CSS
    .cursor {
      position: fixed;
      width: 40px;
      height: 40px;
      background: #4ecd5d;
      border-radius: 50%;
      pointer-events: none;
      transform: translate(-50%, -50%);
      mix-blend-mode: multiply;
    }
```


# Testen
Ik testte of het balletje op mobiel ook werkte. Dit werkte helaas niet, dus heb ik een andere animatie toegevoegd op mobiel die wel zichtbaar is. Dit effect laat ik ook op desktop zien voor het "silly" effect uit mijn concept.

![WhatsApp Image 2023-12-14 at 22 04 03](https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/fd425da6-cd4f-4108-92ce-cae1401a15b2)
