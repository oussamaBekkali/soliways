# SOLIWAYS — Homepage Maquette (Personal Remake)

A standalone homepage maquette I built for **SOLIWAYS**, with my own
touch on the design. It is a personal remake/prototype of the event's
homepage — not the official website.

The official site is [soli-ways.online](https://www.soli-ways.online).

## About SOLIWAYS

SOLIWAYS is a four-day IT event and web hackathon held at SOLICODE in
Tangier, Morocco, from **13 to 16 April 2027** (opening 13 April at
14:00 Morocco time). It brings together young people, students,
developers and digital enthusiasts around digital technologies and
innovation: workshops (web development, AI, AI agents, cybersecurity,
IT freelancing and entrepreneurship, AI automation with n8n), meetups,
talks, a jobs and internships forum, and a web hackathon where teams
of 2–3 build a web prototype and present it to a jury. Participation
is entirely free, with registration from 20 March to 12 April 2027 on
the official website.

I am taking part in the hackathon with my team **hacknate**, and this
maquette was my way of exploring how the event's homepage could look
and feel.

## What's inside

- `index.html` — the complete homepage maquette in French: hero
  ("Construisez. Partagez. Progressez."), event presentation, the four
  days, themes, who it is for, why participate, photo gallery,
  partners, sponsors, and participation FAQ.
- `assets/css/app.css` — the custom styling.
- `assets/js/app.js` — interactions, with Alpine.js from CDN.
- `assets/img/` — logos, cover and gallery images.
- `site.webmanifest` — web app manifest.
- `vercel.json` — deployment redirects: navigation links that point to
  pages this maquette does not include (programme, hackathon,
  inscription, ateliers, intervenants, themes, faq, contact,
  editions-precedentes, and the English version) redirect to the
  corresponding pages on the official site instead of breaking.
- `.vercelignore` — keeps this README out of the deployed site.

## Technologies

HTML, CSS, JavaScript, Alpine.js. Deployed as a static site on
Vercel.
