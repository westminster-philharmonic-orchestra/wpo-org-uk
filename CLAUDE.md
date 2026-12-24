# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this repository.

## Project

Static website for the Westminster Philharmonic Orchestra (WPO). Plain HTML, CSS, and minimal JavaScript — no build tools, no framework, no site generator.

## Audience

- Orchestra members — rehearsal schedules, concert details
- The public — upcoming concerts, how to attend or support
- Curious visitors — orchestra history, people, and how to get involved

## Development

A local webserver may already be running (commonly on port 8080, not necessarily 8000) — check before starting a new one, e.g. `curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/index.html`.

Otherwise, serve locally to avoid CORS issues with any fetch calls:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` (or whichever port is in use) in a browser. Files can also be opened directly, but fetch-based features may not work.

## Deployment

The `docs/` directory is served via GitHub Pages. `docs/CNAME` sets the custom domain. Do not remove or rename the CNAME file.

## Structure

Website files live in `docs/`. Other directories (`exported-from-wordpress/`, `making-music-logos/`) are support and administration material.

The `supporting/` directory is a local working area for admin documents (AGM minutes, reports, etc.) — it is not committed to the repo and should not be linked from the site directly; PDFs for publication are copied into `docs/assets/agm/YYYY/`.

Within `docs/`:

- `index.html` — home page; includes upcoming concerts listing
- `support/index.html` — supporting the orchestra (easyfundraising, Friends, sponsorship)
- `support/registration.html`, `support/registration-thanks.html` — registration and Gift Aid form for players and supporters (posts to Formspree)
- `contact.html` — contacting the orchestra
- `concerts/YYYY-MM-DD/` — one subdirectory per concert; the detail page (if present) is named `concert-YYYY-MM-DD.html`; assets (flyers, programme notes) live alongside it. Some directories contain only flyer images with no HTML page — that is valid. A detail page can also exist before flyer/programme-notes assets are ready — omit the `concert-hero-flyer` image and the programme notes link until they're supplied, rather than inventing placeholders. Programme notes are an HTML page, `programme-YYYY-MM-DD.html` (programme PDFs are kept in `supporting/`, not published); it is a deliberately stand-alone page with its own inline styles and no site navigation, only the logo and orchestra name linking to the home page.
- `css/style.css` — single stylesheet
- `js/main.js` — minimal site-wide JavaScript (nav toggle etc.)
- `assets/` — images, logos, icons; `assets/images/` for photos; `assets/agm/YYYY/` for AGM PDFs organised by year
- `fonts/fonts.css` — `@font-face` declarations for the Merriweather family
- `fonts/` — web font files (.woff2)

`about/` — public-facing orchestra information:
- `about/index.html` — about page
- `about/history.html` — orchestra history
- `about/people.html` — people
- `about/images.html` — gallery
- `about/previous-seasons.html` — archive of past concert seasons

`players/` — player and member resources:
- `players/index.html` — joining, rehearsal info, dress code, subscriptions, and AGM documents (`#agm`, linking to `assets/agm/YYYY/`)
- `players/players-apply.html`, `players/players-apply-thanks.html` — application form for prospective players (posts to Formspree)
- `players/schedule-YYYY-YYYY.html` / `players/schedule-YYYY-YYYY.ics` — per-season rehearsal schedule and iCal feed

## Sub-navigation

Each section (`about/`, `players/`) has a sub-nav bar that appears on every page within that section. The section's `index.html` is reached from the main nav and is not listed in its own sub-nav; nor are form thank-you pages, though they carry the sub-nav. When adding a new page to a section:

- Add a `<li><a href="new-page.html">Title</a></li>` to the sub-nav on every existing page in that section
- On the new page itself, use `<li><span aria-current="page">Title</span></li>` instead of a link

## Conventions

- Semantic HTML throughout
- Accessibility: use ARIA attributes and skip-links as established in existing pages
- JavaScript: dependency-free, minimal, progressive enhancement only
- CSS: plain, no preprocessors; single `style.css`
- Support both desktop and mobile browsers
- Every page has exactly one `<h1>`; where it shouldn't be visible (the home page), use `class="visually-hidden"`
- Links to other sites, and links that open flyers or PDFs, use `target="_blank" rel="noopener noreferrer"`
- Forms post to Formspree: use Formspree's hidden field names (`_subject`, `_next` for the thank-you redirect), not those of other form services
- New concert pages go in `concerts/YYYY-MM-DD/` following the existing subdirectory pattern
- Ticket sales are external (e.g. wegottickets.com); link to them with plain text links (e.g. "Book tickets") near the venue/date details — on the home page's Next Concert overlay (`.concert-overlay-tickets`) and on concert detail pages — rather than building a styled button component
- Once a flyer image exists for a concert, add a thumbnail link to it in the relevant schedule table (home page season table, `about/previous-seasons.html`): an extra `<td>` per row containing `<a href="...concert-flyer-YYYY-MM-DD.jpg" target="_blank" rel="noopener noreferrer"><img src="...-preview.jpg" alt="Concert flyer, D Month YYYY" height="60"></a>`, even though the `<thead>` only lists Date/Programme/Venue. Rows without a flyer yet simply omit the cell.
