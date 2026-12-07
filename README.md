# LALEVOU

## Project Overview

LALEVOU is a static, single-page brand presentation for a luxury watch and leather-goods label. It introduces the brand and presents visual collections and leather imagery in a responsive editorial-style layout.

The page is intended for visitors exploring the LALEVOU brand and its product aesthetic. The repository contains a front-end presentation only; it does not implement shopping, product-detail pages, customer accounts, or a contact service.

## Screenshots

The following supplied screenshots show the landing page and its sections. The image files are kept in this directory and are referenced by their existing filenames.

### Landing page and hero

![LALEVOU landing page hero](LALEVOU1.webp)

![Hero video and brand statement](LALEVOU2.webp)

### About and collections

![About section](LALEVOU3.webp)

![Collections section](LALEVOU4.webp)

### Leather and footer

![Leather carousel and handcrafted statement](LALEVOU5.webp)

![Footer and connection call to action](LALEVOU6.webp)

## Features

- Single-page brand presentation with hero, about, collections, leather, handcrafted statement, and footer sections.
- Muted, looping hero video with overlaid brand messaging.
- Responsive navigation that collapses into a Bootstrap offcanvas menu on smaller screens.
- About-image carousel and leather-image carousel, with Swiper pagination and navigation controls.
- Responsive product and collection image grid.
- Loading overlay with a progress indicator and fade-out.
- Scroll-responsive navbar styling and AOS-based entrance animations.
- Custom font faces, supplied image assets, and responsive layout rules.

The navigation includes links to Watches, Leather, Collections, Heritage, Journal, and Contact paths, but this repository contains no corresponding page or route implementations. Search and “Read More”/“Show More” controls are presentational and do not implement search or additional content loading.

## Technologies Used

### Frontend

- HTML5
- CSS3
- JavaScript

### Backend

- None. No server-side application code is included.

### Database

- None. No database schema, migrations, or seed data are included.

### Frameworks & Libraries

- Bootstrap 5.3.3 — layout, responsive navigation, and UI components.
- jQuery 3.7.1 — DOM event handling.
- Swiper 12 — image carousels.
- AOS 2.3.1 — scroll-triggered animations.
- Bootstrap Icons 1.11.3 stylesheet is loaded; no backend or icon service is used.

These libraries are referenced from public CDNs in `index.html`, so a network connection is needed to load them.

### Tools & APIs

- No application API or third-party service integration is implemented.
- The page uses a local MP4 video and local image/font assets.

## Project Structure

```text
.
├── index.html                 # Single-page markup and carousel setup
├── css/
│   └── style.css              # Brand styling, custom fonts, and responsive rules
├── js/
│   ├── 1-aos-random-animations.js  # Assigns AOS animation attributes
│   ├── 2-handleScrollTo.js         # Shared hash/scroll navigation helper
│   ├── script.js                   # Page-level initialization
│   └── script/
│       ├── 1-navbar-shrink.js      # Navbar scroll behavior
│       └── 4-loading-overlay.js    # Loading overlay behavior
├── images/                    # Brand, about, collection, leather, and footer images
├── video/
│   └── hero.mp4               # Hero video
├── Fonts/                     # Local font files
├── Lalevou Website/           # Additional logo and icon image assets
└── documentation/
    ├── README.md              # This documentation
    └── LALEVOU1.webp ...      # Supplied project screenshots
```

## Application Architecture

This is a static front-end page rather than a client/server application. `index.html` defines the content and loads the stylesheet, local scripts, and browser libraries. `css/style.css` provides the visual system and responsive adjustments. JavaScript initializes the loading and navbar behavior, AOS animations, and Swiper carousels. Bootstrap supplies responsive layout and offcanvas behavior.

There are no application routes, controllers, models, middleware, authentication or authorization layers, database connections, or API clients in the repository. The URLs in the navigation are links only; the listed destination pages are not implemented here.

## How It Works

The browser loads `index.html` and its local assets, then requests Bootstrap, jQuery, AOS, and Swiper from their CDNs. The page displays the hero video and brand sections. Swiper cycles through the about and leather images; carousel controls are provided for the leather section. The navigation menu uses Bootstrap's offcanvas component at smaller widths. On page load, the loading overlay is removed and AOS is initialized when available.

The visible footer contact details and search/menu links are static content or presentation elements; no contact form submission, search, checkout, or product interaction is implemented.

## Installation & Setup

### Prerequisites

- A modern web browser.
- Python 3 for the optional built-in local static web server.
- Internet access if the CDN-hosted libraries are to load.

No package manager installation is required: the repository has no `package.json`, Composer manifest, or build configuration.

### Run locally

From the repository root, start Python's built-in static file server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/` in a browser. Serving the repository root is important because the page references local assets with root-relative paths such as `/css/style.css` and `/images/logo.webp`.

There is no environment file to configure, database to create, or migration/seed command to run.

## Configuration

The project has no application environment variables or secret configuration. Library versions and CDN URLs are specified directly in `index.html`; local asset paths are referenced from the site root. No credentials or API keys are required.

## Main Features Explained

### Brand hero

The hero combines a large LALEVOU wordmark, a locally stored video (`video/hero.mp4`), a logo overlay, and a brand statement. The video is marked autoplay, muted, and loop in the markup.

### About and collections

The about section presents brand copy and a three-image Swiper carousel. The collections section displays a static responsive grid of watch and leather-goods imagery with accompanying labels. Its “Read More” button has no implemented action.

### Leather carousel

The leather section uses Swiper with responsive slide counts, pagination, previous/next controls, and autoplay. The slide content and captions are defined directly in `index.html`; “Show More” does not load additional items.

### Responsive navigation and layout

Bootstrap's responsive navbar and offcanvas menu provide a compact navigation presentation on smaller screens. Bootstrap grid classes and custom CSS breakpoints adjust selected sections and spacing. Source breakpoints include 576px and 768px in the stylesheet, with additional Bootstrap and Swiper breakpoints. These are implementation settings, not a claim of device-specific testing.

## Database Design

Not applicable. No database, tables, relationships, foreign keys, or migration files are present.

## API Documentation

Not applicable. The project does not define or call application API endpoints. Navigation links such as `/watches`, `/leather`, `/collections`, `/heritage`, `/journal`, and `/contact` are present in the markup, but their destination pages or server routes are not included in this repository.

## Future Improvements

The following are suggestions, not existing functionality:

- Implement the navigation destinations as real pages or routes.
- Connect search and the “Read More”/“Show More” controls to useful behavior.
- Add a working contact method or form with an appropriate backend/service.
- Add automated checks for responsive behavior, accessibility, and asset loading.
- Consider self-hosting or documenting the CDN dependencies for offline use.

## Author

The page metadata identifies the author as **LALEVOU**. No individual developer or maintainer details are provided in the repository.
