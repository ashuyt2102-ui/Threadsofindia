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
- `assets/`: all four campaign and product images.

## Customise

Edit the `products` list at the beginning of `app.js` to replace the illustrative products and catalogue references. All pricing is on enquiry. Add corresponding images to `assets`. Edit brand copy and Instagram links in `index.html` and `app.js`.

The product images are original AI-generated concepts. Replace them with the client's approved wholesale catalogue before commercial launch. Minimum order quantities, pack sizes, size runs, trade rates, stock, payment terms and delivery are confirmed by the brand; this preview does not invent them.

Buyers can shortlist styles, enter requested quantities and size requirements, add business/contact/city details and prepare a message to copy and send on Instagram. The form does not submit data to a server or send messages automatically. Business details stay in memory for the current page session; saved styles and enquiry items are stored in the visitor's browser. Payments and order processing are not connected.

The header and footer use a temporary typographic wordmark. Instagram requires sign-in, so the exact logo could not be retrieved and must be supplied by the client before it can be integrated.

Fonts load from Google Fonts when an internet connection is available; local serif and sans-serif fallbacks are included. All fashion imagery is included locally.

## Motion

The site includes staggered product reveals, section fades, an editorial image reveal, a reading-progress line, and animated dialogs and bag transitions. It uses native scrolling without a scrolling library, and scripted navigation follows the visitor’s reduced-motion preference. Scroll effects avoid image parallax and clipped layers to keep page movement lightweight. Reduced-motion preferences disable animations, and content stays visible if IntersectionObserver is unavailable.

## Publish elsewhere

Upload the contents of the extracted folder to any static website host. `index.html` should be at the site's root. No API keys, repository credentials or hosting-account configuration are included in this export.
