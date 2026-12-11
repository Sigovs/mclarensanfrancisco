# Current Demonstrator Vehicle tag

A tag for vehicles flagged as demo (`demo == '1'`): on inventory cards, the home page slider and the vehicle detail page.

**Preview:** https://sigovs.github.io/mclarensanfrancisco/

## Desktop and mobile

| | Desktop | Mobile |
|---|---|---|
| Inventory (SRP) | ![SRP desktop](screenshots/srp-desktop.jpg) | ![SRP mobile](screenshots/srp-mobile.jpg) |
| Vehicle detail (VDP) | ![VDP desktop](screenshots/vdp-desktop.jpg) | ![VDP mobile](screenshots/vdp-mobile.jpg) |
| Home slider | ![Home desktop](screenshots/home-desktop.jpg) | ![Home mobile](screenshots/home-mobile.jpg) |

## CSS

[`demo-tag.css`](demo-tag.css)

```html
<!-- card: inside the photo container -->
<div class="demo-tag"><span class="demo-tag__kicker">Current</span><span>Demonstrator Vehicle</span></div>

<!-- vehicle detail page: above the title -->
<div class="demo-tag demo-tag--inline"><span class="demo-tag__kicker">Current</span><span>Demonstrator Vehicle</span></div>
```
