# 🍔 BestellApp

A responsive food ordering web app inspired by Lieferando, built with **vanilla JavaScript, HTML and CSS** as part of my retraining as a *Fachinformatiker für Anwendungsentwicklung* at Developer Akademie.

**🔗 Live demo:** https://cristianjaraba.github.io/BestellApp/

<p align="center">
  <img src="assets/screenshots/desktop.jpg" alt="BestellApp desktop view with menu and basket" width="72%" />
  &nbsp;
  <img src="assets/screenshots/mobile.jpg" alt="BestellApp mobile view" width="22%" />
</p>

## ✨ Features

- **Dynamic menu:** all dishes are rendered from a JavaScript data file (`scripts/db.js`) using template functions
- **Three categories:** burgers & sandwiches, pizza and salads, each with its own section
- **Shopping basket:** add dishes, change quantities with + / – and remove items; subtotal and total update automatically
- **Delivery or pick-up:** a €4.99 delivery fee is added unless you tick "I pick it up"
- **Order confirmation** shown in a native `<dialog>` element
- **Responsive design:** sticky basket on desktop, basket dialog and bottom navigation on mobile

## 🛠 Tech stack

| Area | Used |
|---|---|
| Markup | HTML5 (semantic tags, `<dialog>`) |
| Styling | CSS3, split into section files (`styles/`), self-hosted fonts (WOFF2) |
| Logic | Vanilla JavaScript (no frameworks) |
| Hosting | GitHub Pages |

## 📁 Project structure

```
BestellApp/
├── index.html          # main page
├── imprint.html        # legal notice
├── script.js           # app logic (rendering, basket, delivery fee)
├── scripts/
│   ├── db.js           # menu data
│   └── template.js     # HTML templates
├── styles/             # CSS per section + responsive.css
└── assets/             # icons, images, fonts
```

## 🚀 Run locally

No build step needed. Clone the repo and open `index.html` in your browser:

```bash
git clone https://github.com/cristianjaraba/BestellApp.git
```

## 👤 Author

**Cristian Jaraba Castilla** · [LinkedIn](https://www.linkedin.com/in/cristian-jaraba-castilla/) · [GitHub](https://github.com/cristianjaraba)
