# Repository Overview

This is a dependency-free static website for the Ruffino family adventures. The deployable application is the repository-root `index.html`; it contains the complete HTML, embedded CSS, and the inline SVG wave background. `README.md` only identifies the project as `randsruffino.org`.

# Build, Test, and Preview

There is no package manifest, build step, test suite, linter, or generated output:

- Serve the site locally with `python3 -m http.server 4173`
- Open `http://localhost:4173/`
- Validate changes by loading the page at desktop and mobile widths, especially around the `600px` responsive breakpoint

Do not introduce a package manager or build pipeline unless the project is intentionally expanded beyond the current static implementation.

# Architecture

- `index.html` is the only application page. Its `<head>` defines page metadata and all page styles; its `<body>` contains the visible coming-soon content.
- The visual system is defined in the `:root` CSS variables for navy, blue, gold, white, and soft-white colors.
- The ocean/wave treatment is a CSS pseudo-element on `body` using an embedded `data:` SVG, not a separate asset.
- The page is centered as a single `.container`; `.cruise-info` is the glass-style voyage details card, and `@media (max-width: 600px)` adjusts the card and heading layout.
- The copy describes Ronnie and Sandy Ruffino's September 14-24 Mediterranean/Adriatic voyage aboard the Silver Muse.

# Repository Conventions

- Keep runtime assets dependency-free and self-contained when practical. There is currently no JavaScript, external stylesheet, font package, or image asset.
- Preserve the existing visual palette through the `:root` custom properties instead of adding duplicate color literals.
- Changes that affect text or voyage details should update the visible copy in `index.html` consistently with the page title and family identity.
- Maintain responsive behavior with fluid typography and the existing CSS clamp/mobile media-query pattern.
- New pages or reusable sections should follow the existing semantic HTML, custom-property, and kebab-case class naming style rather than introducing a framework for a small static page.
