# 佛光山三寶寺 · Fo Guang Shan San Bao Temple

A bilingual website for San Bao Temple in San Francisco, home of the American Buddhist Cultural Society.

[Visit the website](https://sanbaotemple.org/) · [English version](https://sanbaotemple.org/en/)

## Temple history

San Bao Temple began in 1987 at 5499 California Street in San Francisco. Under the guidance of Venerable Master Hsing Yun, the community established its home at 1750 Van Ness Avenue, where the Fo Guang Bookstore opened on New Year's Day in 1991.

For more than three decades, the temple has offered Buddhist study, meditation, Dharma services, and community care. Its rebuilt temple reopened on New Year's Day in 2026, with spaces for worship, learning, reflection, and gathering. Its work continues the Fo Guang Shan tradition of Humanistic Buddhism, bringing Buddhist practice into everyday life.

[Read the temple's history](https://sanbaotemple.org/about/).

## Design showcase

Temple photography, warm paper tones, deep green and gold accents, and Chinese serif typography create a calm, welcoming experience.

### Homepage

![San Bao Temple homepage with temple photography and Chinese typography](docs/screenshots/homepage.jpg)

### Temple spaces

![Temple tour with spacious typography and shrine imagery](docs/screenshots/temple-tour.jpg)

### Dharma services and community events

![Annual Dharma services displayed as illustrated event cards](docs/screenshots/events.jpg)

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

**[Swindar Zhou](https://swindarzhou.com) is the major contributor to the website redesign and implementation.**

As a Buddhist, Swindar brings a personal commitment to this project: using design and technology to serve the temple community and make Buddhist teachings, practice, and community life more accessible. This website is an expression of that passion.

[Personal website](https://swindarzhou.com) · [GitHub](https://github.com/swindar-zhou)

Thank you to the temple community and everyone who contributes content, photography, and improvements.
