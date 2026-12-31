<p align="center"><img src="assets/icon.png" width="96" alt="Juragan Cukur Rambut icon" /></p>

<div align="center">

# Juragan Cukur Rambut

**Website for a neighbourhood barbershop in Krandegan, Banjarnegara, with an owner admin panel.**

[**Live site →**](https://juragan-haircut.vercel.app)

<img src="assets/promo/juragan-promo.gif" width="720" alt="Juragan Cukur Rambut website walkthrough">

</div>

## About

Juragan Cukur Rambut has been cutting hair on Jl. S. Parman, Banjarnegara (Central Java) since 2016, with a regular cut from Rp15.000. The website tells customers what they want to know before walking in: prices, services, the shop's story, location, phone and what other customers say on Google Maps. The owner can update prices, texts, photos and reviews from a password-protected admin panel, on the web or as an installable Android app.

This repository is the public showcase. The source code is in a private repository.

## Features

- **One-page storefront** in Indonesian and English: profile, price list by category, style gallery, five-step service flow, contact, Google Maps rating and reviews, house notes and a call to action.
- **Motion design**: scroll-driven timelines, smooth scrolling, animated type, preloader and custom cursor, tuned for phones.
- **Owner admin panel**: log in with a password, edit prices, texts, images and testimonials; the public page updates straight away. Signed, expiring session cookies; no session is possible until the admin is configured.
- **Installable admin app**: the panel is a PWA and is also packaged as an Android Trusted Web Activity.
- **Local SEO**: per-language metadata and Open Graph, BarberShop structured data with address, map and rating, sitemap, and an `llms.txt` for AI agents.
- **Quality**: TypeScript, ESLint with no errors, unit tests for admin sessions and content overrides.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · shadcn/ui (Radix) · GSAP · Framer Motion · Lenis · Vercel Postgres · Vitest · Vercel

## Previews

| | |
| --- | --- |
| <img src="assets/previews/preview-1.png" alt="Hero"> | <img src="assets/previews/preview-2.png" alt="Profile"> |
| <img src="assets/previews/preview-3.png" alt="Services and prices"> | <img src="assets/previews/preview-4.png" alt="Mobile gallery and contact"> |
| <img src="assets/previews/preview-5.png" alt="Call to action"> | <img src="assets/previews/preview-6.png" alt="Admin app"> |

## Screenshots

### Desktop

| | |
| --- | --- |
| <img src="assets/screenshots/d-hero.png" alt="Hero"> | <img src="assets/screenshots/d-profil.png" alt="Profile"> |
| <img src="assets/screenshots/d-layanan.png" alt="Services"> | <img src="assets/screenshots/d-galeri.png" alt="Gallery"> |
| <img src="assets/screenshots/d-langkah.png" alt="Service steps"> | <img src="assets/screenshots/d-kontak.png" alt="Contact"> |
| <img src="assets/screenshots/d-catatan.png" alt="House notes"> | <img src="assets/screenshots/d-ajakan.png" alt="Call to action"> |
| <img src="assets/screenshots/d-footer.png" alt="Footer"> | <img src="assets/screenshots/d-menu.png" alt="Menu with language switch"> |
| <img src="assets/screenshots/d-hero-en.png" alt="English version"> | <img src="assets/screenshots/d-admin-dashboard.png" alt="Admin dashboard"> |

### Mobile

| | | | |
| --- | --- | --- | --- |
| <img src="assets/screenshots/m-hero.png" alt="Hero"> | <img src="assets/screenshots/m-layanan.png" alt="Services"> | <img src="assets/screenshots/m-galeri.png" alt="Gallery"> | <img src="assets/screenshots/m-kontak.png" alt="Contact"> |
| <img src="assets/screenshots/m-testimoni.png" alt="Reviews"> | <img src="assets/screenshots/m-admin-login.png" alt="Admin login"> | <img src="assets/screenshots/m-admin-dashboard.png" alt="Admin dashboard"> | |

Screenshots were taken from a local production build; the admin screens use a demo password and no real data.

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The code lives in a private repository:

<img src="assets/source/private-repo.png" width="720" alt="Private source repository on GitHub">

## Credits

Built on top of [Kintarowwwards](https://github.com/xkintaro/kintarowwwards), an open-source Next.js portfolio template by Mustafa Taşal (kintaro), MIT License. Gallery stock photos from [Unsplash](https://unsplash.com).

<sub>© 2026 Alvin Ahmad. Shown for portfolio purposes.</sub>
