
Voordat wij zijn begonnen met het bouwen van de website hebben wij code afspraken gemaakt waar wij aan gaan houden. 

## Code conventies

## `HTML`
* Zo min mogelijk `div` gebruiken
* Goede semantische objecten gebruiken
* Wanneer je `ejs` objecten gebruikt dat er een spatie zit tussen de ejs benamingen.
```html
<%- article.rendered.image %>
```
## `CSS`
* Maak de css code `DRY`. Dus eerst de basiselementen stijlen, waarna je de classes stijlt
* Werk `mobile-first` !!!
* Wanneer je meerdere objecten aanroept, er een enter tussen elk object komt 
```css
p,
ul,
li,
button {
    font-family: var(--font-sans-serif);
    font-size: 1.1em;
    line-height: 1.5em;
}
```
* Wanneer je gebruik maakt van een `@media-query` gebruikt, de waarde binnen het object zet en niet onderaan het bestand. 
Zo moet je het dus niet doen.

https://github.com/SamaraFellaDina/pleasurable-ui/blob/83b0d5311269e8d1128cffbc9cd704a81ab2b71a/public/style.css#L227-L238

maar zo: 

```css
header {
    background-color: var(--primary-color-3);
    border-bottom: var(--border-style-black);
    width: 100%;

  @media (min-width: 768px) {
        border-bottom: none;
}
```
### Naamgeving
* Wanneer je een class aanroept, geeft de volgende naamgeving. 
* Maak gebruik van de `BEM` methode. Hierbij geef je de code de volgende naamgeving:
  * Je doet dus `onderwerp` + `object`
```css
.stickman-head
```
  
## `JavaScript`
* naamgeving: Maak gebruik van `CamelCase`
## Commits & Pull requests
### Commits
* Wanneer je met een issue bezig bent, noem de issue in de titel. Benoem deze nog niet als `fix`, dit is handiger in de `pull-request` message.
* Geef de titel een goede uitleg die samenvat wat je allemaal hebt gedaan
* Hou commits klein! Kleine taken en deze per taak commiten
### Branch
* Naamgeving: Wanneer je aan een specifieke feature werkt, geef je de volgende naamgeving aan een branch. `Feature` + `onderwerp` + `eigen naam`. Dus bijvoorbeeld `feature-header-sammy`
* Wanneer je een nieuwe branch wilt aanmaken, doe dit via GitHub. Dit is handiger, omdat je het anders eerst moet pushen. Dus doe dit direct via de website i.p.v GitHub Desktop
### Pull request
* Wanneer je een pull request maakt, benoem de volgende dingen:
  * Alle aanpassingen die je hebt gemaakt
  * Wat er gecontroleerd moet worden
  * De mensen taggen die naar de request moeten kijken
* Als je aan bepaalde issues hebt gewerkt in deze request, zet deze dan neer met een `fix`, zodat deze meteen wordt afgevinkt in het project board

***

# Detailpagina

## Responsive Images, Lazy Loading & onerror

In de HTML heb ik voor de performance aan de images gewerkt. Hierbij heb ik een `picture` element aan toegevoegd, `source srcset`, lazy loading en een `onerror`

``` HTML

                <picture>
                    <!-- Gebruik de .avif, als je dit type kent -->
                    <source srcset="<%-article.jetpack_featured_media_url%>?format=avif" type="image/avif">
                    <!-- Gebruik de .webp, als je dat type kent -->
                    <source srcset="<%-article.jetpack_featured_media_url%>?format=webp" type="image/webp">
                    <!-- En als je beide niet kent, of geen idee hebt wat <source> betekent, doe dan gewoon dit -->
                    <img src="<%-article.jetpack_featured_media_url%>" 
                     width="<%=article.yoast_head_json.og_image[0].width%>"
                     height="<%=article.yoast_head_json.og_image[0].height%>"
                     loading="lazy"
                     onerror="this.onerror=null; this.scr='../assets/images/placeholder.wepb'">
                </picture>

```

## Media Queries

Volgens de code afspraken heb ik `mobile first` gewerkt. Hierbij heb ik voor de `article img` media queries gebruikt. 

``` CSS

article img {
  width: 100%;
  max-width: 100%;
  height: auto;

  @media (min-width: 820px) {
    padding-top: 2em;
    border-radius: 0.5rem;
  }

  @media (min-width: 1064px) {
    padding-top: 2em;
    border-radius: 0.5rem;
    width: 100%;
    height: 100%;
  }
}

```


# Share POST-button

Voor de share POST-button heb ik gewerkt volgens het principe Progressive Enhancement en heb ik volgens de vier lagen gebouwd. In deze sprint lag de focus op het maken van de pleasurable laag van deze button. Dit waren de voorgaande 3 lagen:

* **Laag 1 (functional)**: HTML / server-side post
* **Laag 2 (reliable)**: Styling met CSS zodat dit voldoet aan de huisstijl van Red Pers
* **Laag 3 (usable)**: POST-button heeft een client-side fetch zodat de pagina niet herladen hoeft te worden voor de feedback van de share counter. 
* **Laag 4 (pleasurable)**: Een confetti animatie wanneer er op deze button geklikt wordt. 

De interactie ziet er zo uit:


https://github.com/zainablfz/pleasurable-ui/assets/144009548/ee03a1d9-e9d3-485a-8b7b-56e27d14c77f




## Ik ben begonnen met de HTML waarbij de button in een form zit en de aantal shares gerefereerd wordt in de partial:


``` HTML
<form action="/article/<%=article.slug%>" method="post">
      <input type="hidden" name="slug" value="<%-article.slug%>" />
      <label for="copy-link"><%= article.copy %></label>
      <button type="submit" id="share" class="share-button">
        <?xml version="1.0" encoding="iso-8859-1"?>
        <svg
          fill="#000000"
          height="20px"
          width="20px"
          version="1.1"
          id="Layer_1"
          xmlns="http://www.w3.org/2000/svg"
          xmlns:xlink="http://www.w3.org/1999/xlink"
          viewBox="0 0 512 512"
          xml:space="preserve"
        >
          <g>
            <g>
              <path
                d="M512,241.7L273.643,3.343v156.152c-71.41,3.744-138.015,33.337-188.958,84.28C30.075,298.384,0,370.991,0,448.222v60.436
			l29.069-52.985c45.354-82.671,132.173-134.027,226.573-134.027c5.986,0,12.004,0.212,18.001,0.632v157.779L512,241.7z
			 M255.642,290.666c-84.543,0-163.661,36.792-217.939,98.885c26.634-114.177,129.256-199.483,251.429-199.483h15.489V78.131
			l163.568,163.568L304.621,405.267V294.531l-13.585-1.683C279.347,291.401,267.439,290.666,255.642,290.666z"
              />
            </g>
          </g>
        </svg>
        <!-- <%-share%> -->
        <p><%- include('./partials/shares') %></p>
      </button>
     </form>

```

## Daarna ben ik aan de slag gegaan met de styling (UI-states) van de button, zoals :hover :active en :focus states:

``` CSS 

.share-button:active {
  scale: 0.8;
}

.share-button:hover {
  background-color: var(--active-color-1);
  border: var(--active-color-1);
  box-shadow: var(--active-color-1) 0px 7px 29px 0px;
  /* font-weight: bold; */
}

.share-button:focus {
  border: var(--primary-color-1);
}

```

## Vervolgens ben ik de client-side fetch in JS gaan bouwen:

``` JavaScript

// Selecteer share formulier
let form = document.querySelector('form');

// Luister naar het submit event
form.addEventListener('submit', function(event) {
    // Voorkom dat het formulier de pagina herlaadt
    event.preventDefault();

    // Selecteer de .shares div
    let shares = document.querySelector('.shares');

    // Lees de data van het formulier in
    let data = new FormData(this);

    // Voeg een extra eigenschap aan de formulierdata toe
    data.append('enhanced', true);

    // Gebruik een client-side fetch om een POST te doen naar de server
    fetch(this.action, {
        method: this.method,
        body: data // Gebruik FormData object als body
    }).then(function(response) {
        // Als de server een antwoord geeft, krijgen we een stream terug
        // We willen hiervan de text gebruiken, wat in dit geval HTML teruggeeft
        return response.text();
    }).then(function(responseHTML) {
        // Creëer een tijdelijke div om de HTML te parseren
        let tempDiv = document.createElement('div');
        tempDiv.innerHTML = responseHTML;

        // Selecteer alleen de inhoud van .shares uit de ontvangen HTML
        let newSharesContent = tempDiv.querySelector('.shares').innerHTML;

        // Hier wordt alleen de .shares div geüpdate met de nieuwe inhoud
        shares.innerHTML = newSharesContent;
    });
});

```

## Loading state 

Ik heb ook een loading state toegevoegd in CSS en JS:

``` CSS
.loader {
  border: 8px solid #f3f3f3; /* Light grey */
  border-top: 8px solid #3498db; /* Blue */
  border-radius: 50%;
  width: 40px;
  height: 40px;
  animation: spin 2s linear infinite;
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 1000;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

```


``` JavaScript

form.classList.add('is-loading');

form.classList.remove('is-loading');

```

## Tot slot heb ik voor de pleasurable laag een confetti animatie toegevoegd 🎉


``` JavaScript

const btn = document.querySelector('.share-button');

function fire (ratio, opt) {
    confetti(Object.assign({}, opt, {
        origin: {y: .6},
        particleCount: Math.floor(200 * ratio)
    }));
}

btn.addEventListener('click', () => {
    fire(.25, {
        spread: 30,
        startVelocity: 60
      });
    fire(.2, {spread: 60});
    fire(.35, {
        spread: 100,
        decay: .9,
        scalar: 1
      });
      fire(.1, {
        spread: 130,
        startVelocity: 30,
        decay: .92,
        scalar: 1.2
      });
      fire (.2, {
        spread: 120,
        startVelocity: 45
      });
    });

```

### Uitleg code: 

* `btn.addEventListener('click', () => { ... });`: Dit voegt een click-event listener toe aan de knop. Wanneer op de knop wordt geklikt, wordt de functie binnen de haakjes uitgevoerd.

De code binnen de click-event handler roept de fire functie meerdere keren aan met verschillende parameters om verschillende confetti-effecten te creëren:

* `fire(.25, {spread: 30, startVelocity: 60});`
   * Vuur confetti met 25% van 200 deeltjes, een verspreiding van 30 graden en een start snelheid van 60.
* `fire(.2, {spread: 60});`
   * Vuur confetti met 20% van 200 deeltjes en een verspreiding van 60 graden.
* `fire(.35, {spread: 100, decay: .9, scalar: 1});`
   * Vuur confetti met 35% van 200 deeltjes, een verspreiding van 100 graden, een afname snelheid van 0.9 en een schaal van 1.
* `fire(.1, {spread: 130, startVelocity: 30, decay: .92, scalar: 1.2});`
   * Vuur confetti met 10% van 200 deeltjes, een verspreiding van 130 graden, een startsnelheid van 30, een afname snelheid van 0.92 en een schaal van 1.2.
* `fire(.2, {spread: 120, startVelocity: 45});`
   * Vuur confetti met 20% van 200 deeltjes, een verspreiding van 120 graden en een start snelheid van 45.




