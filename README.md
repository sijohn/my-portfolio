# Sijohn Mathew — Personal Portfolio

A lightweight, responsive static portfolio built with pure HTML, CSS, and JavaScript (no Node.js build step required), packaged with `nginx:alpine` on port `8080` for Google Cloud Run.

## Project Structure

- `index.html` — Semantic editorial layout and content
- `styles.css` — Dark/light theme variables, responsive grid, typography, and micro-interactions
- `script.js` — Theme toggle, mobile navigation, skill category filters, copy-to-clipboard, and scroll animations
- `assets/sijohn-mathew.jpg` — Portfolio portrait
- `nginx.conf` — Nginx server listening on port `8080` with gzip and caching headers
- `Dockerfile` — Minimal `nginx:alpine` container image

## Local Preview

Open `index.html` directly or serve locally with Python:

```bash
python3 -m http.server 8080
```

Or test the production container locally with Docker:

```bash
docker build -t sijohn-portfolio .
docker run --rm -p 8080:8080 sijohn-portfolio
```

Then visit `http://localhost:8080`.

## Deploy to Google Cloud Run

```bash
gcloud run deploy sijohn-portfolio \
  --source . \
  --region europe-north1 \
  --allow-unauthenticated
```
