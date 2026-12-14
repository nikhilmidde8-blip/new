# Halden/Rue

A single-page storefront for a fictional designer clothing label, built with plain HTML and CSS. The only JavaScript is a small email check on the signup form.

## Files

- `index.html`: the whole site, with the CSS inside `<style>` blocks and the script at the end.

## Run it

Open `index.html` in any modern browser. There is nothing to install or build.

The page loads two fonts from Google Fonts (Syne and DM Sans). Without a connection it falls back to Arial and Helvetica.

## Sections

1. **Header**: sticky navigation and a bag button.
2. **Hero**: large headline, a featured coat illustration and a scrolling ticker.
3. **Collection**: eight products with category filters (All, Coats, Dresses, Knitwear, Tailoring).
4. **Lookbook**: three styling panels.
5. **Atelier**: the brand story and four key facts.
6. **Join**: email signup form, then the footer.

## Customize

- **Colors and fonts**: edit the variables in the `:root` block at the top of the file (`--paper`, `--ink`, `--mute`, `--line`, `--accent`, `--display`, `--body`). The current theme is dark with an orange accent.
- **Brand name**: search for `Halden` and replace it in the logo, the page title and the footer.
- **Products**: each product is an `<article class="card">`. Change the name, material and price, and set `data-cat` to one or more of `coats`, `dresses`, `knit`, `tailoring`.
- **Product colors**: the `--bg` and `--fg` values in each card's `style` attribute set the background and garment color.
- **Garment shapes**: the flat illustrations are SVG `<symbol>` shapes near the top of `<body>`. Cards pick one with `<use href="#g-coat"/>`. Available shapes are `g-coat`, `g-dress`, `g-trouser`, `g-knit`, `g-skirt` and `g-shirt`.
- **Real photos**: replace the `<svg>` inside a card's `.art` block with an `<img>`, and add `object-fit: cover` and `width: 100%` to `.card .art img`.

## Known limits

- All products, prices and copy are sample content.
- The bag and Add to bag buttons only scroll to other sections. There is no cart or checkout.
- The signup form checks the email format but does not send it anywhere. Connect it to your own mailing-list service.
- The category filter uses the CSS `:has()` selector, which needs a current browser.
