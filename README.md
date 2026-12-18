# 🚀 Burger King

<p align="center">
<img src="public/Hero.png" alt="Burger King screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />
  <img src="https://img.shields.io/badge/-ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />

</div>

---

## 📖 Overview

> **Burger King** is a modern, responsive restaurant landing page with featured burgers, service cards, app download links, and customer testimonials.

Built with **React 18**, **Vite 5**, and **Tailwind CSS 3**, the application provides a polished food-ordering experience entirely on the client. It uses local burger images and React state without requiring a backend, authentication, or external API.

### 🔍 What You Can Do

| Feature | Details |
| :--- | :--- |
| **Featured Burgers** | Browse and switch between highlighted burger images |
| **Menu Services** | Explore burger, chicken burger, and vegetarian options |
| **Featured Banner** | Discover an additional highlighted burger collection |
| **App Downloads** | View Android and iOS download sections |
| **Testimonials** | Browse customer reviews in an automatic carousel |
| **Responsive Navigation** | Use the page across desktop and mobile screens |

### 🧭 How It Works

<table>
  <tr>
    <td width="33%" align="center">
      <h3>🍔 1. Discover</h3>
      <p>Explore the bold hero section and choose a featured burger from the interactive image gallery.</p>
    </td>
    <td width="33%" align="center">
      <h3>🎯 2. Experience</h3>
      <p>Browse service cards, featured offers, app promotions, and animated customer testimonials.</p>
    </td>
    <td width="33%" align="center">
      <h3>🛒 3. Take Action</h3>
      <p>Use the order buttons and navigation links to begin a fast, engaging restaurant journey.</p>
    </td>
  </tr>
</table>

> ⚡ **Built for a smooth experience** — React manages the interactive state, Tailwind CSS creates responsive layouts, AOS delivers polished scroll animations, and React Slick powers the rotating testimonial section.

## ✨ Features

- Browse featured and service burgers
- Switch highlighted burgers in the hero section
- View burger service cards
- Explore an additional featured product section
- View Android and iOS app download links
- Browse customer testimonials
- Enjoy scroll entrance animations
- Responsive desktop and mobile layout

## 🛠️ Tech Stack

- ⚛️ React 18
- ⚡ Vite 5
- 🎨 Tailwind CSS 3
- ✨ AOS
- 🎯 React Icons
- 🎞️ React Slick
- 🖼️ Slick Carousel
- ⭐ React Star Ratings
- 🧹 ESLint

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 📦 Installation

```bash
npm install
```

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

### 🏗️ Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### 👀 Preview the Production Build

```bash
npm run preview
```

### 🧹 Run Lint Checks

```bash
npm run lint
```

## 🖥️ Local Preview

After starting the development server, open `http://localhost:5173` in a browser. Vite automatically reloads the page whenever source files change.

To preview the production build:

```bash
npm run build
npm run preview
```

## 🔗 Available Sections

| Section | Description |
| :--- | :--- |
| `Home` | Displays the featured-burger hero carousel |
| `About` | Links to the featured product section |
| `Menu` | Links to the main menu area |
| `Services` | Shows the burger service cards |
| `App Downloads` | Displays Android and iOS store sections |

## 🎨 Customization

- Update colors and fonts in `tailwind.config.js`.
- Replace brand and product images in `src/assets/`.
- Edit burger content in `src/components/Hero/Hero.jsx`.
- Update services in `src/components/Services/Services.jsx`.
- Update testimonials in `src/components/Testimonial/Testimonial.jsx`.
- Modify footer details and social links in `src/components/Footer/Footer.jsx`.

## 🌐 Browser Support

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

## 🗺️ Roadmap

| Status | Planned Enhancement |
| :---: | :--- |
| 🟢 | Add real menu items, categories, and pricing |
| 🟢 | Connect order buttons to a complete checkout flow |
| 🟡 | Add functional App Store and Google Play links |
| 🟡 | Improve mobile navigation and menu interactions |
| 🔵 | Replace placeholder content with production-ready copy and media |

<div align="center">

**🟢 Ready to build • 🟡 In exploration • 🔵 Planned for the future**

</div>

## 📁 Project Structure

```text
burger-shop/
├── public/
│   └── Hero.png
├── src/
│   ├── assets/
│   │   ├── burger/
│   │   ├── app_store.png
│   │   ├── play_store.png
│   │   ├── logo.png
│   │   └── vector.png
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

## 📝 Development Notes

> A lightweight, component-driven storefront built to stay simple, responsive, and easy to extend.

| Area | Implementation |
| :--- | :--- |
| 🍔 **Content** | Burger, navigation, and testimonial data live directly inside reusable React components |
| 🎨 **Design System** | Tailwind CSS defines responsive layouts plus the reusable primary and secondary theme colors |
| ✨ **Animations** | AOS initializes scroll and entrance effects from `App.jsx` |
| 🎠 **Carousel** | React Slick and Slick Carousel power the testimonial experience |
| 🧩 **Architecture** | Each landing-page section is separated into a dedicated component |
| 🔌 **Integration** | Order and app-download interactions are front-end demonstrations; no backend or payment service is configured |

<div align="center">

**Fast ⚡ • Modular 🧩 • Responsive 📱 • Easy to customize 🎨**

</div>
