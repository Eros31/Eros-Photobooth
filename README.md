# Eros Photo Booth Services

Web storefront, responsive print layout customizer, 300 DPI PNG mockup exporter, and Gmail booking inquiry application for **Eros Photo Booth Services**.

## Project Filing & Directory Structure

```text
eros-photobooth-services/
├── index.html          # Semantic page sections and UI controls
├── main.css            # Root stylesheet entry / compatibility import
├── app.js              # Root script entry / compatibility loader
├── styles/
│   └── main.css        # Design tokens, animations, responsive grids & print frames
└── scripts/
    └── app.js          # Application controller (navigation, packages, gallery, customizer, booking)
```

## Configuration

1. Open `scripts/app.js` (or `app.js`) and set `CONFIG.studioGmail` to your target studio Gmail address.
2. Serve the project folder over any static HTTP server (such as VS Code Live Server or `python3 -m http.server`) or open `index.html` directly in a browser.

## Key Features & Fixes

- **Responsive Print Layout Preview:** Uses fluid aspect ratios (`6/4`, `4/6`, `3.5/4.2`, and twin `2/6` photo strips) and grid track sizing so layouts scale cleanly across mobile, tablet, and desktop viewports without horizontal overflow or squished slots.
- **Multi-Photo Slot Upload:** Filters image files, appends up to `4` photos into available slots (or replaces when full), and resets the file input after selection so re-selecting files works reliably.
- **Package & Magnet Selector:** Toggle `+1000` magnet add-ons and sync selections directly to the booking form and default print layout.
- **Filterable Keepsake Gallery:** Filter sample keepsake cards by event category with staggered entrance animations.
- **Strip Studio Customizer & 300 DPI PNG Export:** Supports 10 print formats, 4R landscape/portrait toggle, 6 typography styles, top/bottom/remove positioning, dedication notes on supported strip layouts, and offscreen `<canvas>` PNG export at 300 DPI.
- **Gmail Compose Integration:** Generates pre-addressed Gmail compose links (`mail.google.com`) and `mailto:` fallbacks with formatted booking and layout notes.
