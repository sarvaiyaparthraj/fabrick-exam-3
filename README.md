# Fabric — Landing Page

> A responsive landing page for a fabric / textile business built with HTML & CSS.

---


<img width="1920" height="3895" alt="image" src="https://github.com/user-attachments/assets/3cfe5645-5158-47d4-ac66-551ea444a54b" />


## Project overview

This repository contains a static landing page for a fabric/textile company. The design includes a hero section with a background image, navigation bar, services cards, pricing cards, an about section, gallery and footer. The project is built using plain HTML and CSS (no frameworks) so it's easy to customize and deploy.

The code you see in this repo comes from the files:

* `index.html` — the main HTML page
* `style.css` — styling for the page
* `img/` — folder that contains images used by the page (logo, hero background, service images, gallery, etc.)

> Tip: Keep all images inside the `img/` folder to avoid broken links.

---

## Live demo

You can host this page on GitHub Pages or open `index.html` directly in your browser.

### Quick local preview options

* **Using VS Code Live Server extension**: right‑click `index.html` → *Open with Live Server*.
* **Using Python** (works if you have Python installed):

```bash
# Python 3.x
python -m http.server 5500
# then open http://localhost:5500 in your browser
```

---

## Features

* Hero section with large background image and call-to-action buttons
* Fixed translucent navigation bar with logo and menu links
* About section with image and content blocks
* Services grid with cards and hover effects
* Pricing cards with badges and purchase buttons
* Footer with contact details and social icons
* Simple, easy-to-read structure so beginners can learn and customize

---

## Installation & setup

1. Clone the repo:

```bash
git clone https://github.com/<your-username>/fabric-website.git
cd fabric-website
```

2. Open `index.html` in a browser or run a local server (see *Quick local preview*).

3. Edit HTML/CSS files to customize text, colors, and images.

---

## File structure

```
fabric-website/
├─ index.html
├─ style.css
├─ img/
│  ├─ logo.png
│  ├─ p1.png         # hero background
│  ├─ fab.png
│  ├─ second.png
│  ├─ 3img.png
│  ├─ 4imggg.png
│  └─ ...
└─ README.md
```

Adjust file names in HTML if you rename any images.

---

## How to customize (quick pointers)

* **Change logo**: replace `img/logo.png` with your own logo file (same filename or update `index.html`).
* **Hero image**: update `background-image: url(img/p1.png);` inside `style.css` (in the `main` rule).
* **Navigation links**: update the anchor `href` values in the `.title` section to point to real pages or `#` anchors.
* **Fonts & icons**: you already included Font Awesome via CDN — swap or add a Google Font by linking it in the `<head>` and applying in `style.css`.

---

## Accessibility & best practices

* Ensure images have meaningful `alt` attributes (some `img` tags currently have empty `alt=""`).
* Keep contrast high for text on background images. Use an overlay layer if text becomes hard to read.
* Replace `<br>` line breaks inside heading text with block-level elements or CSS-controlled line wrapping when possible.
* Use semantic elements (`header`, `nav`, `main`, `section`, `footer`) for better screen-reader support.

---

## Common fixes & suggestions (based on current code)

* Fix typos in class names (`contanier` → `container`) to keep consistent naming.
* Avoid inline styles like `<h2 style="color:pink;">`. Move them into CSS for maintainability.
* There are some invalid color values in CSS (example: `background-color: rgb(2288, 63, 91);` — `2288` is out of range). Use `rgb(228, 63, 91)` or hex `#E43F5B`.
* Ensure heading hierarchy follows a logical order (`h1` then `h2`, etc.) for SEO and accessibility.
* Remove duplicate CSS rules (I noticed `.contanier2`, `.images img`, `.main2` repeated twice) — keep one copy.

---

## Responsive tips

* Use media queries to adjust `.lines` font-size and layout at smaller screen widths. Example:

```css
@media (max-width: 768px) {
  .lines { font-size: 36px; }
  .contanier { padding: 10px; }
  .box { flex-direction: column; gap: 16px; }
}
```

* Consider making the navigation collapse to a hamburger menu for mobile using a small JavaScript snippet or a CSS-only toggle.

---

## Deployment (GitHub Pages)

1. Commit your code to a GitHub repository.
2. In the repository's **Settings → Pages** set the source branch to `main` (or `gh-pages`) and folder to `/root`.
3. After a few minutes your site will be live at `https://<your-username>.github.io/<repo-name>/`.

---

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit changes: `git commit -m "Add feature"`.
4. Push branch and open a pull request.

Please follow consistent naming for classes and keep styles modular.

---

## Issues & TODOs (suggested)

* [ ] Improve responsive behavior for tablet & mobile
* [ ] Add real content to replace Lorem Ipsum
* [ ] Optimize and compress images inside `img/`
* [ ] Add contrast overlays for hero section
* [ ] Replace fixed height values with padding/margins where appropriate

---

## License

This project is released under the MIT License — feel free to reuse and adapt.

```
MIT License

Copyright (c) 2025 <Your Name>

Permission is hereby granted, free of charge, to any person obtaining a copy
... (standard MIT text) ...
```

---

## Author / Contact



If you'd like, provide your GitHub profile URL here.

---

## A note from me

If you want, I can:

* Turn this README into a shorter version for display on GitHub's front page.
* Generate a `README` that includes badge markup, or add a `screenshot/` folder and a sample screenshot for the repository.
* Clean up your HTML/CSS and produce a more maintainable version (I can do that next).

> Tell me which option you prefer and I’ll update the repo README accordingly.
