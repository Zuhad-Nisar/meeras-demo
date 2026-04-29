<p align="center">
  <img src="screenshots/logo.png" alt="Meeras Couture" width="500" />
</p>

<h3 align="center">Premium Abayas E-Commerce Platform</h3>

<p align="center">
  A dark luxury WordPress + WooCommerce theme built for Meeras Couture — an elegant abayas brand.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20Development-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/WordPress-6.5-21759B?style=flat-square&logo=wordpress" />
  <img src="https://img.shields.io/badge/WooCommerce-E-Commerce-96588A?style=flat-square&logo=woocommerce" />
  <img src="https://img.shields.io/badge/PHP-8.0+-777BB4?style=flat-square&logo=php" />
</p>

> **This is a demo repository.** It showcases the design and features of the Meeras theme. The full source code is in a private repository.

---

## About

Meeras Couture is a premium abayas brand. This custom WordPress theme was built from scratch to deliver a luxury shopping experience with a dark, warm gold aesthetic — no off-the-shelf themes, no page builders.

---

## Screenshots

### Homepage — Hero
Full-bleed hero with animated lantern imagery, "A legacy of grace" tagline, and Explore Collection CTA.

<p align="center">
  <img src="screenshots/01-hero.png" alt="Homepage Hero" width="700" />
</p>

### Shop by Occasion
Curated category cards — Everyday, Formal, Eid Collection, Work Wear — with gold accent icons and hover effects.

<p align="center">
  <img src="screenshots/02-products.png" alt="Shop by Occasion" width="700" />
</p>

### Brand Story
Editorial-style brand story section with photography and "Read Our Story" CTA.

<p align="center">
  <img src="screenshots/03-newsletter.png" alt="Brand Story" width="700" />
</p>

### About Page
About page with alternate hero imagery and brand narrative.

<p align="center">
  <img src="screenshots/04-about.png" alt="About Page" width="700" />
</p>

### Footer — Payment & Navigation
Structured footer with newsletter signup, navigation links, and local payment methods (COD, JazzCash, Easypaisa, SadaPay, NayaPay, Raast).

<p align="center">
  <img src="screenshots/05-footer.png" alt="Footer" width="700" />
</p>

---

## Features

### Storefront
- **Hero banner** with full-bleed imagery and animated CTAs
- **New arrivals** carousel with auto-rotation
- **Featured products** grid with hover effects
- **Shop by occasion** category navigation
- **Lookbook** page — editorial-style product photography
- **Brand story** section with scroll-triggered animations

### Shopping Experience
- **Product pages** with image zoom, size guide, and related items
- **Quick-view** product cards
- **Wishlist** functionality
- **Recently viewed** products tracking
- **Cart & checkout** with WooCommerce integration
- **Order tracking** page

### Customer Engagement
- **Live chat prompt** for customer support
- **Instagram feed** integration
- **Newsletter** signup with popup
- **Social proof** — real-time purchase notifications
- **Testimonials** carousel
- **Exit-intent popup** with discount offer
- **Welcome popup** for first-time visitors

### Admin
- **Custom admin panel** for managing theme settings
- **About** and **Contact** pages with custom templates

---

## Design System

```css
/* Dark luxury colour palette */
--color-black:          #0b0b0b
--color-dark:           #131313
--color-dark-elevated:  #1a1a1a
--color-gold:           #c8a87c
--color-gold-light:     #d9be98
--color-offwhite:       #f0eee9
--color-cream:          #cdc4b7
```

The entire theme follows a **warm dark luxury** aesthetic — matte blacks with gold accents, cream typography, and subtle border reveals on hover.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **CMS** | WordPress 6.5 |
| **E-Commerce** | WooCommerce |
| **Language** | PHP 8.0+ |
| **Styling** | Custom CSS (no frameworks, no page builders) |
| **Theme Structure** | Custom theme from scratch (not a child theme) |

### Theme Structure

```
meeras/
├── style.css               # Theme metadata + design system
├── functions.php            # Theme setup, enqueues, WooCommerce hooks
├── header.php / footer.php  # Global layout
├── front-page.php           # Homepage template
├── page-templates/
│   ├── template-about.php
│   ├── template-contact.php
│   ├── template-lookbook.php
│   ├── template-track-order.php
│   └── template-admin-panel.php
├── template-parts/          # 16 reusable components
│   ├── hero.php
│   ├── featured-products.php
│   ├── new-arrivals.php
│   ├── shop-occasions.php
│   ├── testimonials.php
│   ├── instagram-feed.php
│   ├── newsletter.php
│   └── ...
├── woocommerce/             # WooCommerce template overrides
│   ├── cart/
│   ├── checkout/
│   ├── myaccount/
│   └── single-product/
└── assets/                  # Images, fonts, JS
```

---

## Contact

**Zuhad Nisar** — Full-Stack & Mobile App Developer (AI Enhanced)

[![Email](https://img.shields.io/badge/Email-Zuhadnisar@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:Zuhadnisar@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Zuhad--Nisar-181717?style=flat-square&logo=github)](https://github.com/Zuhad-Nisar)
