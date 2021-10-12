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
Justin heeft de hero section, de footer en de sprint-semester section gebouwd. Dit is gedaan met behulp van HTML, CSS en Javascript. Justin  heeft eerst de HTML geschreven 
