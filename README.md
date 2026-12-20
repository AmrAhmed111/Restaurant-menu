# Restaurant menu

A one page restaurant menu in Arabic, with a right-to-left layout, dish sections and prices.

**Demo:** https://amrahmed111.github.io/Restaurant-menu/

## Sections

- Hero with the restaurant name and a short line
- Menu section with dish cards: name, description, price in EGP and a photo
- Responsive grid, right-to-left text direction

## Stack

HTML, CSS and vanilla JavaScript (`index.html`, `style.css`, `main.js`). No build step, no dependencies. Dish photos are loaded from Unsplash.

## Run locally

```bash
git clone https://github.com/AmrAhmed111/Restaurant-menu.git
cd Restaurant-menu
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## What it demonstrates

An Arabic RTL layout: `dir="rtl"` with mirrored spacing, card grids that reflow on phones, and a menu that stays readable at any width.
