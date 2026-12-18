# 🍔 Burger King Landing Page

A responsive restaurant landing page built with React, Vite, and Tailwind CSS. The page showcases featured burgers, services, app-store links, customer testimonials, and a restaurant footer.

![Burger King landing page](public/Hero.png)

## ✨ Features

- Interactive hero section with selectable burger images
- Responsive navigation and mobile-friendly layout
- Burger services cards
- Featured product banner
- Android and iOS app-store section
- Automatic customer testimonial carousel
- Scroll animations powered by AOS
- Social and contact links in the footer

## 🛠️ Tech Stack

- React 18
- Vite 5
- Tailwind CSS 3
- AOS
- React Slick
- React Icons
- React Star Ratings

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 📦 Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd burger-shop
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local URL printed by Vite, usually `http://localhost:5173`.

## ▶️ Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## 📁 Project Structure

```text
burger-shop/
├── public/
│   └── Hero.png
├── src/
│   ├── assets/
│   │   └── burger/
│   ├── components/
│   │   ├── AppStore/
│   │   ├── Banner/
│   │   ├── Footer/
│   │   ├── HeaderTitle/
│   │   ├── Hero/
│   │   ├── Navbar/
│   │   ├── Services/
│   │   └── Testimonial/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── package.json
├── tailwind.config.js
└── vite.config.js
```

## 🎨 Customization

- Update colors and fonts in `tailwind.config.js`.
- Replace burger and brand images in `src/assets/`.
- Edit section content in the corresponding components under `src/components/`.
- Update testimonial data in `src/components/Testimonial/Testimonial.jsx`.

## 🏗️ Build for Production

```bash
npm run build
```

The optimized output is generated in the `dist/` directory.
