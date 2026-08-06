# BigBiz Web Design

A marketing website for **BigBiz Web Design** — a project that builds free and
affordable websites for local businesses around the neighborhood that don't
have one yet.

The site explains how the program works, showcases recent builds, lists
pricing tiers, and includes a form for nominating a local business (or
requesting a site for your own).

## Structure

```
index.html              Single-page site: hero, how-it-works, services,
                         recent builds, testimonials, pricing, FAQ, and a
                         nomination/contact form.
assets/css/style.css     Styling (responsive, light/dark aware, no build step).
assets/js/main.js        Mobile nav, scroll reveals, animated stats,
                         FAQ accordion, and client-side form handling.
assets/img/favicon.svg   Logo / favicon.
```

No build tools or dependencies — it's plain HTML/CSS/JS.

## Running locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Wiring up the form

The nomination form in `index.html` (`#nominateForm`) currently confirms
submission client-side only. To actually receive submissions, point it at a
form backend (e.g. Formspree, Netlify Forms, or your own API) inside the
`submit` handler in `assets/js/main.js`.
