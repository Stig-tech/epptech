# Epptech LLC — Website

Modern marketing site for Epptech (epptechllc.com), a managed IT services provider in Pelham, AL serving Birmingham, Hoover, and Tuscaloosa.

## Structure

```
index.html                  Homepage
services.html               Services overview
services/                   Seven service detail pages
about.html                  About Us
contact.html                Contact form, info, and map
privacy-policy.html         Privacy policy
assets/css/styles.css       Single shared stylesheet (design system)
assets/js/main.js           Navigation, scroll reveal, testimonial rail
assets/img/                 Logo, mark, favicon, partner logos
```

## Running locally

It's a fully static site with no build step. Open `index.html` directly, or serve the folder:

```
python -m http.server 8080
```

## Deploying

Upload the folder contents to any static host (Netlify, Cloudflare Pages, GitHub Pages, or traditional cPanel hosting).

## Things to wire up before launch

- **Contact form**: currently shows a confirmation without sending. Point the form at a backend or a service such as Formspree, Basin, or Netlify Forms (add `action`/`method` to the `<form data-contact-form>` in `contact.html` and remove the JS submit handler in `assets/js/main.js`).
- **Analytics**: add your tracking snippet to each page before `</head>` if desired.

## Branding

- Primary blue `#0088cc`, deep navy `#0f2533`, with the four pinwheel logo colors (red, blue, green, amber) used as accents throughout.
- Type: Sora (headings) and Inter (body) via Google Fonts.
