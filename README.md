<div align="center">

# Restaurantly

### A one-page restaurant website built on the BootstrapMade "Restaurantly" template

A dark, gold-accented restaurant landing page with a filterable menu, specials, events, table booking, gallery, chefs and contact sections. A template-based practice build.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.0_beta3-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![Template](https://img.shields.io/badge/Template-BootstrapMade-4E73DF)](https://bootstrapmade.com/restaurantly-restaurant-template/)
<br>
[![Live on GitHub Pages](https://img.shields.io/badge/Live_on-GitHub_Pages-222222?logo=github&logoColor=white)](https://eslamraafat1.github.io/RESTAURANTLY/)

**[Live demo](https://eslamraafat1.github.io/RESTAURANTLY/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="Restaurantly hero section on desktop" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="Restaurantly hero on an iPhone 13 viewport"></td>
    <td width="67%"><img src="docs/screenshots/menu.jpg" alt="Filterable menu section with starters, salads and specialty tabs"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>Filterable menu section</sub></td>
  </tr>
</table>

---

## Overview

This is a **template-based practice build**. It is based on the free **[Restaurantly](https://bootstrapmade.com/restaurantly-restaurant-template/) template by [BootstrapMade](https://bootstrapmade.com/)** (version 3.1.0, see `Readme.txt` and `changelog.txt`). The design, layout and most of the scripts come from the template.

I used it to practise working inside an existing Bootstrap 5 codebase: editing content and contact details, embedding a Google Map for a location in Egypt, and publishing the site on GitHub Pages. Some sections still have the template's placeholder text.

## Features

From the template, all working in the demo:

- **Sticky header** with a top bar (phone and opening hours), scroll-spy navigation and a mobile menu.
- **Hero** with a video lightbox (GLightbox).
- **Filterable menu** with All / Starters / Salads / Specialty tabs (Isotope).
- **Specials** tabs, an **events** slider and a **testimonials** slider (Swiper).
- **Book a table** and **contact** forms with client-side validation.
- **Gallery** lightbox, **chefs** cards and an embedded Google Map.
- Scroll animations (AOS), a preloader and a back-to-top button.

> The booking and contact forms post to PHP scripts in `forms/`, which need a PHP host and the template's email library. They do not send email on GitHub Pages. The "Ar" link is a placeholder.

## Tech stack

| Layer | Tools |
| --- | --- |
| Template | Restaurantly 3.1.0 by BootstrapMade |
| Framework | Bootstrap 5.0.0-beta3, Bootstrap Icons, Boxicons |
| Scripting | Vanilla JavaScript (`assets/js/main.js`) |
| Plugins | AOS, Swiper, GLightbox, Isotope, Animate.css |
| Forms | PHP Email Form (validation script; PHP handlers in `forms/`) |
| Fonts | Google Fonts: Open Sans, Playfair Display, Poppins |
| Hosting | GitHub Pages |

## Project structure

```text
.
├── index.html            # one-page site: hero, about, why us, menu, specials, events,
│                         # book a table, testimonials, gallery, chefs, contact
├── inner-page.html       # blank inner-page layout from the template
├── assets/
│   ├── css/style.css     # template styles
│   ├── js/main.js        # nav, scroll-spy, sliders, filters, lightbox
│   ├── img/              # photos
│   └── vendor/           # Bootstrap, AOS, Swiper, GLightbox, Isotope, icons, form validation
├── forms/                # PHP handlers for the booking and contact forms
├── Readme.txt            # template credits and licence link
├── changelog.txt         # template changelog
└── docs/screenshots/     # README images
```

## Getting started

No build step is needed.

```bash
git clone https://github.com/Eslamraafat1/RESTAURANTLY.git
cd RESTAURANTLY
npx serve .        # or just open index.html in a browser
```

## Deployment

The site is deployed on **GitHub Pages** from the `master` branch: <https://eslamraafat1.github.io/RESTAURANTLY/>

## Credits

- Template: [Restaurantly](https://bootstrapmade.com/restaurantly-restaurant-template/) by [BootstrapMade](https://bootstrapmade.com/). Licence: <https://bootstrapmade.com/license/>

## Author

**Eslam Raafat** — Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)
