# Birdwell Computer Services website

Static GitHub Pages website. The public domain is `birdwellcomputers.com`.

## Source map

- `index.html` — home and services
- `remoteSupport.html` — technician support links and responsive card layout
- `contact.html` — contact details and map
- `pay.html` — Stripe payment and reviews
- `custPortal.html` — link to hosted customer portal
- `Tech.html` — technical reference and copy/search controls
- `assets/css/style.css` — Birdwell-specific styling
- `assets/css/templatemo-style.css` — original template styling and responsive rules
- `assets/js/custom.js` — navigation and carousel behavior

## Maintenance conventions

Use `MARK: Section Name` in single-line comments (`<!-- MARK: ... -->`, `/* MARK: ... */`, or `// MARK: ...`) so VS Code's minimap section headers can find the pages' main sections. Indent consistently, keep existing link destinations, and avoid editing minified third-party libraries directly.

Verify the home carousel, support buttons (inspect destinations without launching installers), contact map, payment/review links, and mobile navigation before publishing. GitHub Pages is public: keep credentials and private customer data out of the repository. Changes to payment or remote support destinations require explicit review.
