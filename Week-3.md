# Analyseren
<img width="1361" alt="Scherm­afbeelding 2023-12-19 om 14 07 46" src="https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/e081f9a6-1677-44e7-9b3e-d95128522e71">

### Code
```CSS
  img {
    filter: blur(5px);
    /* filter: grayscale(100%); */
  }

  img:hover {
    filter: none;
    filter: drop-shadow(0px 0px 30px var(--green));
  }
```

```CSS
.card:hover {
    color: var(--spat);
    transition: color 1s;
    filter: none;
    transform: scale(1, 1);
  }
  .card:hover:before,
  .card:hover:after {
    animation: none;
    opacity: 0;
  }

  .card::before {
    content: "";
    width: 104%;
    height: 102%;
    border-radius: 8px;
    background-image: linear-gradient(
      var(--rotate),
      var(--green),
      var(--spat) 43%,
      var(--darkblue)
    );
    position: absolute;
    z-index: -1;
    top: -1%;
    left: -2%;
    animation: spin 2.5s linear infinite;
  }

```
<img width="1134" alt="Scherm­afbeelding 2024-01-28 om 21 18 39" src="https://github.com/Maaike0904/back-to-static-creative-coding/assets/112861144/9cad0168-85a0-4ed0-9034-d81710756c31">

