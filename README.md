# Étoile Sportive du Sahel — Jawharat El-Sahel (Est. 1925)

A responsive static web application celebrating **Étoile Sportive du Sahel (ESS)** — showcasing a stadium photograph of Stade Olympique de Sousse, the club's history from 1925 to the present, its major football and multisport honours, and its greatest club legends.

Built strictly with **semantic HTML5 and pure CSS3** (zero JavaScript).

---

## Features

- **Club Photo Spotlight**: Features a photograph of **Stade Olympique de Sousse** (40,000 capacity) under matchnight floodlights (`images/ess-stadium.jpg`).
- **History Timeline (1925–2023)**: Covers ESS's founding on 11 May 1925 in Sousse, early domestic crowns and the Abdelmajid Chetali era, the 1995–2008 African golden age (including the 2007 CAF Champions League win in Cairo), and the modern era.
- **Interactive Trophy Cabinet (Pure CSS)**: Uses CSS `:checked` radio tabs to filter between **All Football Honours**, **Continental & Arab (10)**, and **Domestic Honours (25)** without JavaScript.
- **Legends Hall of Fame**: Highlights club icons including **Habib Mougou**, **Abdelmajid Chetali**, **Othman Jenayah**, **Raouf Ben Aziza**, **Zoubeir Baya**, **Kaies Ghodhbane**, **Francileudo Santos**, **Aymen Mathlouthi ("Balbouli")**, **Amine Chermiti**, and **Yassine Chikhaoui**, each with an expandable `<details>` career legacy dossier.
- **Multisport Heritage**: Overview of ESS's championship sections in **Basketball**, **Handball**, and **Volleyball**.
- **Responsive & Accessible Design**: Sticky header with a pure-CSS mobile navigation drawer, keyboard focus indicators, and `prefers-reduced-motion` support.

---

## Project Structure

```text
etoile-sportive-du-sahel/
├── index.html             # Semantic HTML5 markup
├── styles.css             # Pure CSS3 layout, theme, and interactive states
├── images/
│   └── ess-stadium.jpg    # Stade Olympique de Sousse matchnight photograph
└── README.md              # Project documentation
```

---

## Run Locally

1. Clone or download this repository:
   ```powershell
   git clone https://github.com/YOUR_USERNAME/etoile-sportive-du-sahel.git
   cd etoile-sportive-du-sahel
   ```
2. Open `index.html` directly in your browser, or serve the folder locally with any static file server (for example Node.js, VS Code Live Server, or Python).

---

## Live Demo (GitHub Pages)

Once GitHub Pages is enabled in **Settings → Pages** (`main` branch, `/ (root)`), your site will be live at:

`https://YOUR_USERNAME.github.io/etoile-sportive-du-sahel/`

---

## Tech Stack

- **HTML5** (semantic sections, `<figure>`, `<details>` / `<summary>`, inline SVG emblem)
- **CSS3** (Custom Properties, Grid, Flexbox, `:checked` tab filtering, responsive media queries)
- **Zero JavaScript**
