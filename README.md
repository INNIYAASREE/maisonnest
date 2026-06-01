# 🏡 MaisonNest – Home Décor Website

A fully structured, production-ready React frontend for a premium home décor e-commerce website.

## 🚀 Getting Started

### Prerequisites
- Node.js 16+
- npm or yarn

### Installation

```bash
# Clone or extract the project
cd maisonnest

# Install dependencies
npm install

# Start the development server
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
```

## 📁 Project Structure

```
maisonnest/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── AnnouncementBar.js/css   # Rotating top banner
│   │   ├── Navbar.js/css            # Sticky navbar with dropdowns
│   │   ├── CartSidebar.js/css       # Slide-out cart panel
│   │   ├── ProductCard.js/css       # Reusable product card
│   │   ├── Footer.js/css            # Footer with newsletter
│   │   └── Toast.js/css             # Notification toast
│   ├── context/
│   │   ├── CartContext.js           # Global cart state
│   │   └── ToastContext.js          # Global toast notifications
│   ├── data/
│   │   └── products.js              # Product & collection data
│   ├── pages/
│   │   ├── HomePage.js/css          # Full homepage
│   │   ├── ShopPage.js/css          # Filterable shop grid
│   │   ├── CollectionsPage.js/css   # Curated collections
│   │   ├── ProductPage.js/css       # Product detail view
│   │   ├── AboutPage.js/css         # About / brand story
│   │   └── ContactPage.js/css       # Contact + FAQs
│   ├── styles/
│   │   └── global.css               # CSS variables + utilities
│   ├── App.js                       # Root app with routing
│   └── index.js                     # Entry point
└── package.json
```

## 🎨 Features

- **6 Pages**: Home, Shop, Collections, Product Detail, About, Contact
- **Working Cart**: Add/remove/update quantity, running total, slide-out sidebar
- **Shop Filters**: Category, price range, search, sort by
- **React Router**: Full client-side routing
- **Responsive Design**: Mobile, tablet, and desktop layouts
- **Animations**: Hover effects, toast notifications, announcement bar cycling
- **Context API**: Global cart & toast state management

## 🛠 Tech Stack

- React 18
- React Router DOM v6
- CSS Modules (per-component styles)
- Google Fonts (Cormorant Garamond + Jost)

## 🚢 Deploy to GitHub Pages

```bash
# Install gh-pages
npm install --save-dev gh-pages

# Add to package.json:
# "homepage": "https://yourusername.github.io/maisonnest"
# "predeploy": "npm run build"
# "deploy": "gh-pages -d build"

npm run deploy
```

---

Built with ♡ by MaisonNest
