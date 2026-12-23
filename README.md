# Panruti Academy (demo site)

A single-page static site for a coaching centre, built to be shown to a real centre and rebranded in a minute. One HTML file, no build step, no dependencies to install.

- Live: https://sivajenani.github.io/panruti-academy-demo/
- Everything you need to change is in the `window.SITE` config at the top of `index.html`.

## Rebrand checklist

1. `name`, `initials`, `headline`, `headlineAccent`, `tagline`, `taglineTamil`
2. `phoneDisplay` (what visitors see), `phoneRaw` (the tel: link), `whatsapp` (digits with country code, e.g. 919000000000), `whatsappMessage`
3. `address`, `mapQuery` (used for the Google Maps link)
4. `hours`, `courses` (name, detail, fee, timing), `whyUs`, `stats`, `toppers`, `faculty`, `testimonials`
5. `credit` (footer line, set to "" to hide), `demoNote` (the small note under the courses)

## Publishing

Any commit to `main` rebuilds the GitHub Pages site in about a minute. No cost, no card, no domain needed.
