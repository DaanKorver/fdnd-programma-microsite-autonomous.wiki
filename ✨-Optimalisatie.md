## 🐌 Traag laden

Nadat wij alle images hadden geimplementeerd op de website kwamen wij erachter dat de site nogal traag was met laden. Dit kwam omdat de site 20+ images moest laden met een totale grootte van 41.2MB. Dit is natuurlijk veel te veel en dit kon beter. We zijn daarom bezig geweest om met doormiddel van [Google Lighthouse](https://developers.google.com/web/tools/lighthouse) de site te optimaliseren.

Om dit allemaal mooi te documenteren hebben wij van tevoren een screenshot gemaakt van de huidige statistics.
![Lighthouse initial stats](https://raw.githubusercontent.com/DaanKorver/fdnd-programma-microsite-autonomous/main/docs/lighthouse_initial.png)

## 🤝 Aanpak

Vooral bij de performance waren wat issues maar dit is een lijst van wat wij hebben gedaan om de site te optimaliseren:
* Images resizen, compressen en omzetten naar een .avif file
* Meta data toevoegen
* Missende tags vullen
* Missende attributes aanvullen

Toen wij de site hierna opnieuw door Lighthouse haalde behaalde wij het volgende resultaat.
![Lightouse final stats](https://raw.githubusercontent.com/DaanKorver/fdnd-programma-microsite-autonomous/main/docs/lighthouse_optimized.gif)

## 🪰 Bugs

Wij hebben binnen 3 browsers onze site getest: Chrome, Firefox en Safari. Safari was de browser die het minst wilde meewerken als het gaat over moderen features. Veel CSS properties zoals gap zijn niet supported binnen Safari dus moesten wij hiervoor andere oplossingen voor vinden.

```css
/* gap: 10px; */
margin-right: 10px;
```