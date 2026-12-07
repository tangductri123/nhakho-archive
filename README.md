# 89 Warehouse Archive (nhakho-archive)

## Overview

nhakho-archive is a static, dark-themed web catalog for 89 Warehouse, a curated archive of vintage and modern denim. The site presents a home page with the brand philosophy, a product archive page with per-item image carousels and sizing details, and an editorial page. The project has no build step and no server-side code.

## Features

- Home page with brand introduction and current collection highlight.
- Product archive with a grid of items, each showing a horizontal image carousel with snap scrolling.
- Editorial page for long-form content.
- Product data for the full catalog is kept in a CSV file (glowstore_full_catalog.csv).
- Static hosting configuration for response headers (_headers) and URL redirects (_redirects).
- Responsive layout built with Tailwind CSS and the Inter and Playfair Display typefaces.

## Architecture

The site is plain HTML with inline styles and Tailwind CSS loaded from its CDN.

- index.html: Home page.
- archive.html: Product archive. Product entries sit between the START_COLLECTION and END_COLLECTION markers.
- editorial.html: Editorial page.
- assets/products/: Product photographs referenced by the archive page.
- glowstore_full_catalog.csv: Catalog data file.
- _headers: Security headers (X-Content-Type-Options, X-Frame-Options, X-XSS-Protection) and cache rules. Static assets under /assets/* are cached as immutable.
- _redirects: URL redirect rules for static hosting.
- scripts/: Helper files for local environment setup (setup.ps1 for PowerShell).
- .claude/, .cursor/, .gemini/, .vscode/: Editor and AI-assistant configuration directories.

The repository is documented as deployable to Cloudflare Pages, with the production branch set to main and no build command.

Some product images are loaded from placehold.co placeholder URLs and should be replaced with real photographs before production use.

## Setup and Installation

No dependencies or build tools are required.

1. Clone the repository:

   git clone https://github.com/tangductri123/nhakho-archive.git
   cd nhakho-archive

2. Open index.html directly in a browser, or serve the directory with any static file server, for example:

   npx serve .

An internet connection is needed to load Tailwind CSS, Google Fonts, and any remote images.

## Usage

- Open index.html for the home page.
- Open archive.html to browse the product grid. Swipe or scroll horizontally within a product card to view its images.
- Open editorial.html for editorial content.
- To add or update products, edit the product blocks in archive.html between the START_COLLECTION and END_COLLECTION markers, and keep catalog data in glowstore_full_catalog.csv in sync.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

Copyright (c) 2026 Tang Duc Tri (Tăng Đức Trí)
