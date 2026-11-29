# JDIH-prov-lampung-backend

Backend API for **JDIH Provinsi Lampung** (Legal Documentation and Information Network of Lampung Province), a Node.js/Express service that aggregates legal documents, news, articles, and photo galleries.

## Features

- Article endpoints (`controllers/artikel.controller.js`)
- News endpoints with scraping helpers (`controllers/berita.controller.js`, `helpers/scrapersBerita.js`)
- Monograph (legal document) endpoints with scrapers (`controllers/monografi.controller.js`)
- Gallery endpoints with scraper (`controllers/galery.controller.js`, `helpers/scrapeGalery.js`)
- JWT authentication middleware (`middleware/authJwt.js`)
- REST client collection in `api.rest`

## Tech Stack

- Node.js (CommonJS) + Express
- Web scraping helpers for the JDIH Lampung site
- Deployed via Heroku (a `Procfile` is included)

## Installation

```bash
npm install
```

Configure environment variables (port, database/credentials as used by the app) in `.env`.

## Running

```bash
npm start        # or node index.js
```

## Project Structure

```
├── api.rest                     # REST client requests
├── controllers/                 # artikel, berita, galery, monografi
├── helpers/                     # Scrapers and file utils
├── middleware/authJwt.js        # JWT verification
├── routes/                      # Route definitions
└── index.js                     # Entry point
```

## License

No license declared.
