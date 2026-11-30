# Threads of India website

A responsive, static wholesale womenswear website concept for boutiques and retailers. This export contains the complete website, with no build step or package installation required.

## Open the website

Extract the ZIP, then open `index.html` in your browser. Keep the CSS, JavaScript, and `assets` folder alongside it.

For a local server, run this from the extracted folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Files

- `index.html`: page content, navigation, wholesale form, dialogs and enquiry drawer.
- `styles.css`: base layout and responsive styles.
- `refinements.css`: luxury visual styling, transitions and scroll animations.
- `app.js`: illustrative catalogue, search, saved styles, wholesale enquiry list, message preparation and scroll effects.
- `assets/`: campaign image and 19 numbered product images (`1.jpeg`–`19.jpeg`).

## Customise

Edit the `products` list at the beginning of `app.js` to rename styles or update their catalogue references. The numbered JPEGs in `assets` are the product images. All pricing is on enquiry. Edit brand copy and Instagram links in `index.html` and `app.js`.

Product names and details are illustrative catalogue entries. Confirm current designs, stock, minimum order quantities, pack sizes, size runs, trade rates, payment terms and delivery with the brand.

Buyers can shortlist styles, enter requested quantities and size requirements, add business/contact/city details and prepare a message to copy and send on Instagram. The form does not submit data to a server or send messages automatically. Business details stay in memory for the current page session; saved styles and enquiry items are stored in the visitor's browser. Payments and order processing are not connected.

The header and footer use a temporary typographic wordmark. Instagram requires sign-in, so the exact logo could not be retrieved and must be supplied by the client before it can be integrated.

Fonts load from Google Fonts when an internet connection is available; local serif and sans-serif fallbacks are included. All fashion imagery is included locally.

## Motion

The site includes staggered product reveals, section fades, an editorial image reveal, a reading-progress line, and animated dialogs and bag transitions. It uses native scrolling without a scrolling library, and scripted navigation follows the visitor’s reduced-motion preference. Scroll effects avoid image parallax and clipped layers to keep page movement lightweight. Reduced-motion preferences disable animations, and content stays visible if IntersectionObserver is unavailable.

## Publish elsewhere

Upload the contents of the extracted folder to any static website host. `index.html` should be at the site's root. No API keys, repository credentials or hosting-account configuration are included in this export.
