Voordat we waren begonnen met bouwen, hebben wij met z'n drieeën de taken verdeeld. Wij hebben met behulp van Github Projects, een backlog opgesteld waarbij we een aantal user stories hebben opgeschreven voor de developer en de gebruiker van de website. Verder hebben wij ook een aantal requirements opgesteld om de user stories concreet mogelijk op te stellen. Na het opstellen van de user stories, hebben wij een aantal regels opgesteld. Dit noemen wij "The Golden Rules". Deze regels waren erg belangrijk voor ons aangezien we veel merge conflicts kunnen voorkomen. 

💛 _Golden Rules_


<img src="https://raw.githubusercontent.com/DaanKorver/fdnd-programma-microsite-autonomous/main/docs/golden-rules.jpg" alt="Golden rules" width="400"/>

### Abdurabi
Voordat Abdurabi de opleiding heeft verlaten, heeft hij de header gemaakt. Die bevat het logo van de HvA. Dit heeft hij gedaan met HTML & CSS.

HTML

```html
<header>
  <img src="/assets/logo.svg" alt="logo" class="logo">
  <p class="fdnd"> Frontend<br>Design & Development</p>
</header>
```

CSS 
```css
header {
  display: flex;
  justify-content: flex-start;
  align-items: center;
  margin-left: 1em;
}

.logo {
  width: 200px;
  height: 150px;
  margin: 0 1.8em;
}

.fdnd {
  border-left: 1px solid var(--white);
  padding-left: 1em;
}
```

### Justin 
Heeft de hero section, de footer en de sprint-semester section gebouwd. Dit is gedaan met behulp van HTML, CSS en Javascript.

HTML - Hero Section
```html
    <div class="home">
        <div class="fdnd__logo">
            <span>FDND</span>
        </div>
        <div class="title">
            <div>Programma</div>
        </div>
    </div>
```
CSS - Hero Section
``` css
.home .fdnd__logo span {
  display: block;
  padding: 0.5rem 1.2rem;
  border: 1px solid var(--turquoise);
  border-radius: var(--rounded);
  box-shadow: calc(-1 * var(--shadow)) var(--shadow) 0 0 var(--turquoise);
  color: var(--turquoise);
  font-size: 2.5rem;
  text-transform: lowercase;
}
``` 
