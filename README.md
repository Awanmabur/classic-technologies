# Classic Technologies

**Business software, web platforms and automation.**

This repository contains the public-facing Classic Technologies website and its product portfolio, service pages, and discovery assets.

**Website:** [classictechgroup.com](https://classictechgroup.com/)

## Explore the product portfolio

| Product | Focus |
| --- | --- |
| [Classic Trip](project-classic-trip.html) | Travel and booking technology |
| [Classic Mart](project-classic-mart.html) | Multi-vendor marketplace |
| [Classic FinHub](project-classic-finhub.html) | Financial operations management |
| [Classic Academy](project-classic-academy.html) | School management and school profiles |
| [Classic Campus](project-classic-campus.html) | Education-institution management and profiles |
| [AutoBrand AI](project-autobrand-ai.html) | Brand and social media automation |
| [Classic Events Pro](project-classic-events-pro.html) | Event management |
| [Classic Rentals](project-classic-rentals.html) | Rental marketplace |

More product and client project pages are available under [the portfolio](portfolio.html). This website describes the products; the application backends are maintained separately.

## Repository structure

- `index.html` and service pages — public marketing website
- `portfolio.html` and `project-*.html` — product and project pages
- `assets/` and `data/` — site resources
- `robots.txt`, `sitemap.xml`, `llms.txt` — search and discovery metadata
- `scripts/` — portfolio verification scripts
- `CNAME` and `wrangler.jsonc` — domain and hosting configuration

## Preview and checks

Serve the repository from a local static web server, then check navigation, responsive layouts, links, contact actions and product pages. The site includes these portfolio checks:

```sh
node scripts/check-portfolio.cjs
node scripts/check-project-portfolio.mjs
```

Run checks in a clean working copy before updating a live deployment. Keep domain settings, canonical URLs and sitemap entries consistent. Never commit server credentials or private client assets to the public website repository.

The existing [website package notes](README.txt), [final build notes](README_FINAL.txt), and [project section restoration notes](README_PROJECT_SECTION_RESTORE.txt) document prior revisions and remain available.

## Contact

Visit [Classic Technologies](https://classictechgroup.com/contact.html) for product inquiries and software development services.
