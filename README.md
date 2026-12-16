<p align="center">
  <img src="assets/favicon.svg" width="76" height="76" alt="CAFE89 cup mark">
</p>

<h1 align="center">CAFE89 — Product Documentation</h1>

<p align="center">
  <strong>One small café, run beautifully.</strong><br>
  The buyer manual, feature tour and screenshot gallery for the CAFE89 Django coffee-shop platform.
</p>

<p align="center">
  <a href="https://cafe89.dakidarts.com"><img src="https://img.shields.io/badge/docs-cafe89.dakidarts.com-c79c60?style=flat-square" alt="Documentation site"></a>
  <a href="https://demo-cafe89.dakidarts.com"><img src="https://img.shields.io/badge/live%20demo-demo--cafe89.dakidarts.com-282726?style=flat-square" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Django-5.2-0C4B33?style=flat-square&logo=django&logoColor=white" alt="Django 5.2">
  <img src="https://img.shields.io/badge/Python-3.11%20--%203.14-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11 to 3.14">
  <img src="https://img.shields.io/badge/tests-401%20passing-c79c60?style=flat-square" alt="401 automated tests passing">
  <img src="https://img.shields.io/badge/editions-dakidarts%20%C2%B7%20codester%20%C2%B7%20demo-8a5f24?style=flat-square" alt="dakidarts, codester and demo editions">
</p>

<p align="center">
  <a href="https://cafe89.dakidarts.com"><strong>Read the manual</strong></a> ·
  <a href="https://demo-cafe89.dakidarts.com"><strong>Open the live demo</strong></a> ·
  <a href="https://cafe89.dakidarts.com/features.html"><strong>Feature tour</strong></a> ·
  <a href="https://dakidarts.com/shop/cafe89"><strong>Buy CAFE89</strong></a>
</p>

---

![CAFE89 public home page](assets/shots/home.png)

## Overview

**CAFE89** is a complete, database-driven coffee-shop platform built with Django 5.2: a polished public
storefront, shop and counter menu, bookings, journal, services and projects, a richly redesigned customer
account area, and a staff Studio that runs the day. Every screen is backed by real models, real forms,
real email and real telemetry — no placeholder pages and no dead settings.

This build covers the **dakidarts** edition with LicenseHub activation and enforcement.

## What's inside

- **Content Studio** — a Shopify-style three-pane CMS editor with a left tool rail (**Structure**, **Theme
  tokens**, **SEO & sharing**, **History**, **Page settings**), real desktop/tablet/mobile preview, draft
  autosave with conflict detection, page locks, revisions, reusable presets, JSON export/import and a media
  picker wired to the library.
- **Email Studio** — a rich WYSIWYG block editor for campaigns, notifications and transactional email, with
  an extensive template library (images included), "Select from library" media insertion, live device
  previews, sample-rendered previews on the template gallery, and DB-editable system templates for every
  outbound email flow.
- **Banner Studio** — an equally rich visual editor for announcement bars, inline strips and popups, with
  popup templates, image and video media library selection, targeting, schedules, frequency caps, weighted
  variants, live preview, metrics, translations and polished list previews.
- **Media library & CDN** — folders, search, slices by type, duplicates, unused assets, trash/restore,
  generated WebP variants, usage telemetry, a right-side details drawer with rich telemetry and actions, and
  a keyboard-friendly full-screen lightbox with zoom and prev/next controls. Local public media can be
  synced to S3 + CloudFront from the console (or `manage.py`), and CDN-only delivery is supported through
  environment configuration.
- **Commerce** — products, options, server-side basket, coupons, Stripe, PayPal, Flutterwave v4, Paystack
  and manual payments with signature-verified idempotent webhooks, invoices, refunds, downloads and
  per-order licenses.
- **Bookings, services, support** — table/room/workshop bookings with calendar and reminders, service
  inquiries through engagements and proposals, threaded support tickets, contact inbox and canned replies.
- **Audience & analytics** — lists, segments, double opt-in, campaigns, open/click telemetry, first-party
  analytics, search console and Cmd+K palette.
- **Craft** — six locales including RTL Arabic, light/dark theme tokens, accessible public and staff
  surfaces, flat coffee-house design (no gradients, no dot motifs), and three distribution editions.

## Screenshots

Captured from the running seeded build.

| | |
| --- | --- |
| <img src="assets/shots/home.png" alt="Public home - The welcome hero, popular items, specials and the daily menu." width="100%"><br><strong>Public home</strong> — The welcome hero, popular items, specials and the daily menu. | <img src="assets/shots/studio.png" alt="Content Studio - Left rail, section list, true device preview and the field inspector." width="100%"><br><strong>Content Studio</strong> — Left rail, section list, true device preview and the field inspector. |
| <img src="assets/shots/email-templates.png" alt="Email templates - Every campaign and system transactional template renders a true scaled preview." width="100%"><br><strong>Email templates</strong> — Every campaign and system transactional template renders a true scaled preview. | <img src="assets/shots/email-editor.png" alt="Email Studio - Rich WYSIWYG block editor with library media picker and live device preview." width="100%"><br><strong>Email Studio</strong> — Rich WYSIWYG block editor with library media picker and live device preview. |
| <img src="assets/shots/banners.png" alt="Banners - Announcements, strips and popups with true previews, CTR and schedules." width="100%"><br><strong>Banners</strong> — Announcements, strips and popups with true previews, CTR and schedules. | <img src="assets/shots/banner-editor.png" alt="Banner Studio - Layers, live preview, targeting, schedule and metrics in one studio shell." width="100%"><br><strong>Banner Studio</strong> — Layers, live preview, targeting, schedule and metrics in one studio shell. |
| <img src="assets/shots/media.png" alt="Media library - Folders, duplicate detection and generated variants." width="100%"><br><strong>Media library</strong> — Folders, duplicate detection and generated variants. | <img src="assets/shots/account.png" alt="Customer account - Orders, downloads, licenses, support and privacy." width="100%"><br><strong>Customer account</strong> — Orders, downloads, licenses, support and privacy. |
| <img src="assets/shots/console.png" alt="Studio overview - Traffic, queues, recent orders and activity." width="100%"><br><strong>Studio overview</strong> — Traffic, queues, recent orders and activity. | <img src="assets/shots/product.png" alt="Product page - Gallery, specs, price, basket and buy-now checkout." width="100%"><br><strong>Product page</strong> — Gallery, specs, price, basket and buy-now checkout. |
| <img src="assets/shots/search.png" alt="Site search - Facets by type, counts and filtered results." width="100%"><br><strong>Site search</strong> — Facets by type, counts and filtered results. | <img src="assets/shots/home-dark.png" alt="Dark theme - Every surface has a dark peer; tokens drive both." width="100%"><br><strong>Dark theme</strong> — Every surface has a dark peer; tokens drive both. |

## Documentation map

| Page | What it covers |
| --- | --- |
| [Overview](https://cafe89.dakidarts.com/overview.html) | What CAFE89 is, what ships, and how the pieces fit. |
| [Getting started](https://cafe89.dakidarts.com/getting-started.html) | A first hour with CAFE89: sign in, brand the site, edit a page, publish. |
| [Installation](https://cafe89.dakidarts.com/installation.html) | Requirements, local setup, first-run checklist and troubleshooting. |
| [Configuration](https://cafe89.dakidarts.com/configuration.html) | Environment, database settings and the three configuration layers. |
| [Features](https://cafe89.dakidarts.com/features.html) | The complete feature tour, area by area. |
| [Content Studio](https://cafe89.dakidarts.com/content-studio.html) | The block registry, draft/publish pipeline and three-pane editor. |
| [Dashboard & design system](https://cafe89.dakidarts.com/dashboard.html) | The staff console framework, layout rules and accessibility. |
| [Commerce & payments](https://cafe89.dakidarts.com/commerce.html) | Products, checkout, providers, webhooks, downloads and refunds. |
| [Services workspace](https://cafe89.dakidarts.com/services.html) | Inquiries, engagements, proposals, milestones and delivery. |
| [Newsletter & email](https://cafe89.dakidarts.com/newsletter.html) | Audience, double opt-in, providers, campaigns and telemetry. |
| [Search](https://cafe89.dakidarts.com/search.html) | The inverted index, ranking, facets and reindexing. |
| [Languages & RTL](https://cafe89.dakidarts.com/i18n.html) | Six locales, hand-written catalogues, content translations and Arabic. |
| [Deployment](https://cafe89.dakidarts.com/deployment.html) | Production setup, probes, media and backups. |
| [Licensing](https://cafe89.dakidarts.com/licensing.html) | LicenseHub activation, verification and the write lock. |
| [Distribution](https://cafe89.dakidarts.com/distribution.html) | Dakidarts®, Codester and demo archives, and how licensing differs. |
| [Testing](https://cafe89.dakidarts.com/testing.html) | How to run the suite and what it covers. |
| [Architecture](https://cafe89.dakidarts.com/architecture.html) | Request flow, app map, identifiers, branding, draft/publish and storage. |
| [Roadmap](https://cafe89.dakidarts.com/roadmap.html) | Shipped systems and the next slices. |

The live site also includes full-text search, dark mode, responsive navigation and a screenshot lightbox.

## Editions

| Edition | Behaviour |
| --- | --- |
| **dakidarts** | LicenseHub activation, signed verification and write gate. Direct from Dakidarts. |
| **codester** | Marketplace build without LicenseHub enforcement. Available on Codester. |
| **demo** | Read-only preview seeded for public exploration at demo-cafe89.dakidarts.com. |

## Quick start

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python manage.py migrate
.venv/bin/python manage.py seed_cafe89
.venv/bin/python manage.py runserver 127.0.0.1:8052
```

Sign in at `/space/` with the seeded owner account, or open the live demo. The full installation,
configuration, deployment and licensing guides are in the manual links above.

## About this repository

This repository contains the generated static documentation site published at
**https://cafe89.dakidarts.com**. The HTML, assets and this README are generated from the CAFE89
application repository by `scripts/build_documentation.py`; screenshots are captured from a running build
with `scripts/capture_docs_shots.py`. Do not hand-edit the generated pages — update the Markdown sources
in `docs/` and regenerate.

<p align="center">
  <sub>Built with Django 5.2 · Designed and developed by <a href="https://dakidarts.com">Dakidarts®</a> · © 2026 CAFE89</sub>
</p>
