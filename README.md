# Explore Odisha

A responsive tourism discovery website built with HTML5, CSS3 and vanilla JavaScript.

## Run in VS Code

1. Open this folder in Visual Studio Code.
2. Install the **Live Server** extension if it is not already installed.
3. Open `index.html`, then select **Go Live** in the VS Code status bar (or right-click the file and select **Open with Live Server**).
4. Visit the local address shown by Live Server. The page also works when opened directly, though a local server gives the best development experience.

Place-matched destination and gallery photography is served from Wikimedia Commons. Food photography and optional web fonts load from Unsplash and Google Fonts. These visuals need an internet connection. See `assets/image-credits.html` for photographers and license links. A CSS colour fallback appears if a photo cannot load.

## Project structure

```text
odisha-tourism/
├── index.html
├── css/
│   ├── style.css
│   └── fixes.css
├── js/
│   └── script.js
├── assets/
│   ├── images/
│   ├── icons/
│   │   └── mark.svg
│   └── image-credits.html
└── README.md
```

## How it is built

- **HTML (`index.html`)** provides the semantic page structure: navigation, destination discovery, experiences, culture, food, trip planner, map, gallery, travel notes, contact form and footer. Native `<dialog>` elements host the destination details and gallery lightbox.
- **CSS (`css/style.css`, `css/fixes.css`)** controls the editorial visual style, responsive breakpoints, accessible focus states, reduced-motion preference, card layouts, modal presentation and image fallbacks. The layouts adapt from wide desktop grids to stacked mobile content.
- **JavaScript (`js/script.js`)** renders the destination catalogue, applies category/search filters, opens detail dialogs, stores favourites and planner selections in LocalStorage, builds a day-by-day itinerary, powers the schematic map and image lightbox, validates the contact form, and manages mobile navigation and scroll effects.

## Presenting the project

You can explain it as three layers: HTML describes the content and accessible controls, CSS gives those sections their visual design and responsive layout, and JavaScript connects user actions to useful results. For example, category buttons update the destination grid, and the planner combines the selected base, trip length and travel style into a sample itinerary. The contact form validates in the browser but does not send messages; a backend service would be needed for delivery.

## Notes

- The map is a schematic, interactive orientation graphic and is explicitly not to scale; it does not require a map API.
- Itinerary costs are broad sample estimates in INR per person per day, not quotes. Actual rates and access conditions can change.
- Destination descriptions are concise visitor guidance. Confirm current entry rules, transport, weather and protected-area access with official/local sources before travel.
- The site is frontend-only. No personal data is transmitted. Favourites and planner preferences are stored in the visitor's browser.
