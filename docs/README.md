# Juragan Cukur Rambut documentation

Website for Juragan Cukur Rambut, a neighbourhood barbershop on Jl. S. Parman, Krandegan, Banjarnegara (since 2016, regular cut from Rp15.000). A one-page storefront in Indonesian and English with prices, services, style gallery, contact and Google Maps reviews, plus a password-protected admin panel (PWA and Android TWA) where the owner edits prices, texts, photos and reviews without code.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://juragan-haircut.vercel.app) in a browser.
- Watch the [promo video](https://drive.google.com/file/d/1Nl5cll9ujymBW3kZFkenRq9ajh1DhOs0/view).
- See the screenshots in the [README](../README.md).

## Features

- One-page storefront in Indonesian and English
- Price list by category, style gallery and five-step service flow
- Contact, map link and Google Maps rating and reviews
- Scroll-driven motion: GSAP timelines, Lenis smooth scroll, animated type, preloader
- Owner admin panel to edit prices, texts, images and testimonials, with instant revalidation
- Signed, expiring admin sessions; no session possible until the admin is configured
- Admin installable as a PWA and as an Android Trusted Web Activity
- Local SEO: BarberShop structured data, per-language metadata, sitemap and llms.txt
- Unit tests for admin sessions and content overrides

## Platforms and technology

| | |
|---|---|
| Version | 1.0.0 |
| Category | Business |
| Platforms | Web, Android |
| Built with | Next.js, React, TypeScript, Tailwind CSS, shadcn/ui, GSAP, Framer Motion, Lenis, Vercel Postgres, Vitest, PWA, Vercel |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
