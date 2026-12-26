# Nature Canada — Website Concept

A conservation website concept built with **HTML, CSS, and JavaScript**.

> **Portfolio concept:** This is an independent front-end concept, not the official Nature Canada website, and it is not affiliated with or endorsed by Nature Canada. The donation, subscription, and contact forms are demonstrations: they do not process payments, subscriptions, or messages, and the donation form does not collect payment details. For the official site, visit [naturecanada.ca](https://naturecanada.ca/).

**[View the live demo](https://kyla-zeit.github.io/nature-canada/)**

## What is included

- Seventeen static pages covering the home page, about, history, staff, campaigns, news, species profiles, contact, and a demonstration donation form
- Responsive layout for desktop, tablet, and mobile
- Shared navigation, footer, and reveal-on-scroll behaviour in `script.js`
- Font Awesome icons loaded from a CDN, and Google Fonts for typography

## Project structure

```text
nature-canada/
├── assets/
│   ├── css/header.css
│   ├── fontawesome.css   # local copy; pages load Font Awesome from a CDN
│   └── js/header.js
├── partials/header.html  # reference header markup
├── index.html            # home page, plus 16 other .html pages
├── style.css             # main stylesheet
├── script.js             # navigation and reveal behaviour
├── logo.png
└── hero.png
```

## Run locally

No build step or dependencies are required. Serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. Opening `index.html` directly in a browser also works for most pages.

## Deployment

The live demo is deployed with GitHub Pages from the `main` branch:

https://kyla-zeit.github.io/nature-canada/

## Licence

No licence is granted for reuse of this code or content. Nature Canada's name, logo, and content belong to their respective owners.
