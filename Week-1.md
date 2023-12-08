## Concept
<img width="1375" alt="Scherm­afbeelding 2023-12-06 om 14 56 14" src="https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/31d96513-09ef-48ab-a00c-07f5708c50fc">

## Inspiratiebord
<img width="574" alt="Scherm­afbeelding 2023-12-07 om 21 14 29" src="https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/5811152d-a4b4-4205-aeab-5af02e225ac9">

## Code
In mijn code heb ik veel javascript gebruikt.

### Variable font animation
```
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