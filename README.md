# Add a "Current Demonstrator Vehicle" tag to demo cars

**Site:** mclarensanfrancisco.com (WordPress, theme `aanWordpress`)
**Type:** Front-end change (CSS + inventory templates)
**Estimate:** about 15 minutes
**Files in this repo:** [`demo-tag.css`](demo-tag.css), [`screenshots/`](screenshots/)

## Summary

Vehicles flagged as demonstrators must be clearly marked on the site, so shoppers can see they are current demo cars. The tag has to be visible from the inventory listing (SRP) and on the vehicle detail page (VDP). It should also appear on the home page "Selected Inventory" slider, which uses the same card.

No new data is needed. The inventory feed already has a `demo` field (`"1"` = demonstrator).

## Requirements

1. Show the tag on every vehicle where `demo == '1'`. Hide it everywhere else.
2. **Inventory cards** (SRP `/all-vehicles/`, `/new-vehicles/`, `/used-vehicles/`, and the home "Selected Inventory" slider): a band across the top of the vehicle photo that reads **CURRENT** over **DEMONSTRATOR VEHICLE**.
3. **Vehicle detail page:** a label directly above the vehicle title (H1). One line on desktop, two lines on phones.
4. **Sold** and **Sale Pending** overlays take priority. A demo car that is sold or pending shows only that overlay.
5. The card photo must stay clickable through the tag.
6. Use only the theme's existing font and colours: McLaren Sans Display, `#17181d`, and the CTA gradient `#FF8A1C → #FF3914`.

## Implementation

### 1. CSS

Add [`demo-tag.css`](demo-tag.css) to the theme stylesheet, or enqueue it as its own file.

### 2. Inventory cards: `printVehicle`

Inside `.car-col__image`, extend the existing Sold / Sale Pending overlay condition with a third branch:

```js
${ veh.sold == "Sold"
? '<img class="image-overlay img-fluid" alt="Car Sold" src="'+ template_directory_uri +'/images/car-sold.png" />'
: veh.pending_sale == '1'
? '<img class="image-overlay img-fluid" alt="Car Sale Pending" src="'+ template_directory_uri +'/images/car-sale-pending.png" />'
: veh.demo == '1'
? '<div class="demo-tag"><span class="demo-tag__kicker">Current</span><span>Demonstrator Vehicle</span></div>'
: ''}
```

`printVehicle` exists in **two copies** on the live site:

- the shared inventory template, used by `/all-vehicles/`, `/new-vehicles/`, `/used-vehicles/` and the similar-vehicle cards on the VDP (one identical function on all of them);
- the home page, which has its own copy for the "Selected Inventory" slider.

Add the branch in both. The `demo` field is already in the card data: the fees block reads `veh.demo == '1'`.

### 3. Vehicle detail page

The VDP title block is rendered on the server: the page loads its HTML from `/api/cars/{id}`. In that template's title block (`.inventory-heading-section > .inventory-optopn-left`), output this element directly before the vehicle `<h1>` when the vehicle's demo flag is `1`:

```html
<div class="demo-tag demo-tag--inline"><span class="demo-tag__kicker">Current</span><span>Demonstrator Vehicle</span></div>
```

> **To confirm:** the `demo` field is not visible in the rendered VDP HTML, so check that it is available in the server-side detail template. If it is not, pass it through from the vehicle record. The card change does not depend on this.

## How it should look

### Inventory listing (SRP)

| Desktop | Phone |
|---|---|
| ![SRP desktop: the first card has a dark band across the top of the photo reading CURRENT DEMONSTRATOR VEHICLE](screenshots/srp-desktop.jpg) | ![SRP phone: the same band on the card photo, below the Sort by bar](screenshots/srp-mobile.jpg) |

### Vehicle detail page (VDP)

| Desktop | Phone |
|---|---|
| ![VDP desktop: a dark CURRENT DEMONSTRATOR VEHICLE label sits above the vehicle title](screenshots/vdp-desktop.jpg) | ![VDP phone: the label breaks into two lines above the title](screenshots/vdp-mobile.jpg) |

### Home page: "Selected Inventory" slider

| Desktop | Phone |
|---|---|
| ![Home desktop: the demo card in the slider carries the band](screenshots/home-desktop.jpg) | ![Home phone: the demo card in the slider carries the band](screenshots/home-mobile.jpg) |

## Acceptance criteria

- [ ] Every vehicle with `demo == '1'` shows the tag on its SRP card, its home-slider card and its VDP.
- [ ] Vehicles without the flag look exactly as before.
- [ ] A demo vehicle that is Sold or Sale Pending shows only the Sold / Pending overlay.
- [ ] Clicking the card photo still opens the vehicle.
- [ ] On phones the VDP label breaks into two lines and the box fits the text.
- [ ] Checked at 1920, 1440, 1024, 768 and 390 px: no text touches an edge, and nothing overflows horizontally.

### Vehicles to check after deploy

These currently carry the demo flag in the feed:

| Vehicle | Stock # | VDP |
|---|---|---|
| 2024 McLaren 750S Spider | RW008217 | `/used-vehicle-2024-mclaren-750s-spider-c-15/` |
| 2025 McLaren Artura Spider Performance | SW003166 | `/used-vehicle-2025-mclaren-artura-spider-performance-c-24/` |
| 2027 McLaren GTS TechLux | VW003698 | `/used-vehicle-2027-mclaren-gts-techlux-c-97/` |

## Notes

- The screenshots show the intended result, made by applying this CSS and markup to the site in a local browser. Nothing was changed on the live site.
- Text is 14–15 px and keeps its inner padding at every width. Contrast is about 6:1 for orange on the dark plate and higher for white.
- Out of scope: changing which vehicles are flagged as demo. That comes from the inventory feed.
