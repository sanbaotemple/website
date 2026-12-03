# 佛光山三寶寺 · Fo Guang Shan San Bao Temple

A bilingual website for San Bao Temple in San Francisco, home of the American Buddhist Cultural Society.

[Visit the website](https://sanbaotemple.org/) · [English version](https://sanbaotemple.org/en/)

## Design showcase

Temple photography, warm paper tones, deep green and gold accents, and Chinese serif typography create a calm, welcoming experience.

### Homepage

![San Bao Temple homepage with temple photography and Chinese typography](docs/screenshots/homepage.jpg)

### A thoughtful 404 page

![Bilingual 404 page with temple entrance photography and coordinated typography](docs/screenshots/404.jpg)

## Features

- Traditional Chinese and English pages.
- Temple history, space tours, news, events, and visitor information.
- Announcement slideshow and links to Dharma service registration.
- Interactive scratch cards featuring sayings from Master Hsing Yun.
- Responsive layouts and a bilingual custom 404 page.

## Run locally

Use Node.js 18 or newer.

```bash
npm install
npm run dev
```

The development server serves `dist/` at `http://localhost:8731/`. Source changes require rebuilding with `npm run build`; the server reloads when generated files change.

## Build

```bash
npm run build
```

The static builder generates Chinese and English pages in `dist/`. Event information is fetched from the registration site during the build, with `src/forms.snapshot.js` as an offline fallback.

## Project structure

| Path | Purpose |
| --- | --- |
| `src/content.mjs` | Chinese and English content and page definitions |
| `src/styles.css` | Shared visual design and responsive styles |
| `src/main.js` | Browser interactions |
| `src/news.json` | News content |
| `src/quotes.json` | Sayings used in the scratch cards |
| `src/forms.snapshot.js` | Cached registration and event data |
| `public/` | Images and other static assets |
| `scripts/build.mjs` | Static page generator |
| `vercel.json` | Build, routing, and response-header configuration |
| `dist/` | Generated website output |

## Deployment

The website is hosted on Vercel. Build with `npm run build` and publish `dist/`.

GitHub automatic deployment requires the Vercel GitHub App to be authorized for `sanbaotemple/website` and connected to the Vercel project. Until that connection is complete, deploy manually from the latest `main` branch.

## Contributors

**[Swindar Zhou](https://github.com/swindar-zhou) is the major contributor to the website redesign and implementation.**

Thank you to the temple community and everyone who contributes content, photography, and improvements.
