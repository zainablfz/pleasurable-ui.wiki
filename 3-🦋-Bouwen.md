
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

## Responsive Images

``` HTML
      <picture>
        <img
          src="<%-article.jetpack_featured_media_url%>"
          alt="artikel afbeelding"
          width="<%=article.yoast_head_json.og_image[0].width%>"
          height="<%=article.yoast_head_json.og_image[0].height%>"
        />
      </picture>

```

## Lazy Loading



## Media Queries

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



``` HTML 

 <article>
    <div class="article-header">
      <picture>
        <img
          src="<%-article.jetpack_featured_media_url%>"
          alt="artikel afbeelding"
          width="<%=article.yoast_head_json.og_image[0].width%>"
          height="<%=article.yoast_head_json.og_image[0].height%>"
        />
      </picture>

      <div class="article-text-header">
        <div class="article-date-header">
          <a href=""
            ><%=article.yoast_head_json.schema["@graph"][0].articleSection[0]%></a
          >

          <time>
            <%= new Date(article.date).getDate() %>/<%= new
            Date(article.date).getMonth() %>/<%= new
            Date(article.date).getFullYear() %>
          </time>
        </div>
 <h1><%-article.title.rendered%></h1>
      </div>
    </div>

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
    <section class="article-detail-author">
      <strong><%-article.excerpt.rendered%></strong>
      <h2>
        <span class="article-detail_author_type">Auteur:</span>
        <!-- <img src="images/fallback.png" /> -->
        <%=article.yoast_head_json.author%>
      </h2>
      <!-- <img src="https://media.istockphoto.com/id/1300512215/photo/headshot-portrait-of-smiling-ethnic-businessman-in-office.jpg?s=612x612&w=0&k=20&c=QjebAlXBgee05B3rcLDAtOaMtmdLjtZ5Yg9IJoiy-VY="> -->

      <h2><span class="article-detail_author_type">Leestijd:</span> < 3 min</h2>
    </section>
    <div class="article-detail-content"><%-article.content.rendered%></div>
  </article>
    </form>

```

``` CSS 

article {
  display: flex;
  flex-direction: column;
  margin: auto;
  line-height: 1.5;
}

article,
.hoofdpagina,
.categories-home,
.featured-carousel {
  max-width: 768px;
}

article img {
  object-fit: cover;
  inset: 0px;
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

article h1 {
  padding: 1em 2em 1em 1em;
  font-size: 1.375em;
  display: flex;
  flex-direction: column;
  max-width: 800px;
  margin: auto;
}

.article-header {
  max-width: 800px;
}

.article-date-header {
  padding: 1em 1em 0 1em;
  display: flex;
  flex-direction: row;
  max-width: 800px;
  font-weight: 800;
  /* margin: auto; */
}

.article-date-header time {
  padding-left: 1em;
}

.article-detail-author,
.article-detail-content {
  padding: 2em;
}

.article-detail-author h2 {
  padding: 1em 1em 1em 2em;
  font-size: 18px;
  border: 1px solid rgb(238, 238, 238);
  border-radius: 0.25rem;
}

.wp-block-heading {
  color: var(--active-color-1);
  font-size: 20px;
}

.article-detail-content figure {
  max-width: 600px;
  width: 100%;
  height: auto;
  margin: auto;
}
```




## Share POST-button

Voor de share POST-button heb ik gewerkt volgens het principe Progressive Enhancement en heb ik volgens de vier lagen gebouwd. In deze sprint lag de focus op het maken van de pleasurable laag van deze button. Dit waren de voorgaande 3 lagen:

**Laag 1 (functional)**: HTML / server-side post
**Laag 2 (reliable)**: Styling met CSS zodat dit voldoet aan de huisstijl van Red Pers
**Laag 3 (usable)**: POST-button heeft een client-side fetch zodat de pagina niet herladen hoeft te worden voor de feedback van de share counter. 
**Laag 4 (pleasurable)**: Een confetti animatie wanneer er op deze button geklikt wordt. 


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

``` CSS 

button {
  height: 44px;
  padding: 1em;
  /* background: var(--active-coloro-1); */
  color: black;
  border: var(--border-style-black);
  transition: var(--transition-flow);
  font-size: 1em;
  cursor: pointer;
}

.share-button {
  margin: auto;
  padding: 1rem 2rem;
  border-radius: 4px;
  display: flex;
  align-items: center;
  margin-top: 2em;
}

.share-button svg {
  padding-right: 0.5em;
}

.share-button:active {
  scale: 0.8;
}

.share-button:hover {
  background-color: var(--active-color-1);
  border: var(--active-color-1);
  box-shadow: var(--active-color-1) 0px 7px 29px 0px;
  /* font-weight: bold; */
}

a,
button, {
  cursor: pointer;
}

form {
  display: flex;
  align-items: center;
}

```


***
### Confetti animatie 🎉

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

### Client-side fetch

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





