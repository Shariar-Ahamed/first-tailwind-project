<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=0:0f172a,55:312e81,100:06b6d4&height=185&section=header&text=Smart%20Coders%20%E2%80%94%20Tailwind%20v4%20Landing&fontSize=34&fontColor=ffffff&fontAlignY=42&desc=Responsive%20Multi-Section%20Web%20Page%20Built%20with%20Tailwind%20CSS%20v4%20%26%20Vite&descAlignY=68&descSize=15" alt="First Tailwind Project Banner" width="100%" />
</div>

<p align="center">
  <a href="https://shariar-ahamed.github.io/first-tailwind-project/">
    <img src="https://img.shields.io/badge/Live_Preview-GitHub_Pages-06B6D4?style=plastic&logo=githubpages&logoColor=white" alt="Live Preview" />
  </a>
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4.1-38BDF8?style=plastic&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Vite-v6.2-646CFF?style=plastic&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/PostCSS-v8.5-DD3A0A?style=plastic&logo=postcss&logoColor=white" alt="PostCSS" />
  <img src="https://img.shields.io/badge/Layout-8_Responsive_Sections-F65023?style=plastic" alt="8 Responsive Sections" />
</p>

---

## ⚡ Project Overview

**First Tailwind Project (Smart Coders)** is a dark-themed, responsive multi-section landing page built as a hands-on introduction to utility-first styling with **Tailwind CSS v4** and **Vite**. It demonstrates responsive grid layouts, Tailwind utility animations (`animate-pulse`, `animate-ping`, `animate-bounce`), custom arbitrary hex colors, and modern section composition—all without writing custom CSS rules.

---

## 🧩 Landing Page Architecture (8 Sections)

| # | Section | Tailwind Utilities & Layout Highlights |
| :---: | :--- | :--- |
| **01** | **Sticky Navbar** | `sticky top-0`, Flexbox alignment (`sm:flex justify-between`), custom brand accent (`#F65023`) |
| **02** | **Hero Header** | Full-height (`h-[80vh]`) indigo-bordered split hero with animated CTA (`animate-ping`) & hero illustration (`animate-pulse`) |
| **03** | **Services Grid** | Responsive 1 → 2 → 3 column grid (`grid md:grid-cols-2 lg:grid-cols-3`) showcasing 6 developer courses |
| **04** | **Client Showcase** | Centered dual-pane section (`bg-slate-900`) displaying a 3×3 grid of 9 partner brand logos |
| **05** | **Ask a Question Form** | Responsive inquiry form (`w-5/6 sm:w-1/2`) with amber-accented inputs and hover-transition submit CTA |
| **06** | **Pricing Plans** | 3-column dark pricing tier cards with feature checklists and purchase buttons |
| **07** | **Newsletter Banner** | Custom background-image strip (`bg-lime-950`) with inline email subscription input |
| **08** | **Multi-Column Footer** | 4-column structured navigation (`My Account`, `Web Links`, `Community`, `Contact`) & legal bar |

---

## 🛠️ Tech Stack

| Layer | Tool / Version |
| :--- | :--- |
| **Styling Engine** | Tailwind CSS `^4.1.3` (`@import "tailwindcss";` + `@tailwindcss/postcss`) |
| **Build & Dev Server** | Vite `^6.2.5` |
| **CSS Processor** | PostCSS `^8.5.3` |
| **Markup** | Semantic HTML5 (`index.html`) |

---

## 📁 Directory Structure

```text
first-tailwind-project/
├── images/
│   ├── hero-img.png            # Hero section illustration
│   ├── frontEnd.png            # Service card thumbnail
│   ├── javascript.png          # Course graphic asset
│   ├── subscribe-bg.png        # Newsletter section backdrop
│   └── client-01.png .. 09.png # 9 client showcase logos
├── index.html                  # Multi-section Tailwind landing page
├── style.css                   # Tailwind CSS v4 entry (@import "tailwindcss")
├── postcss.config.mjs          # PostCSS plugin configuration
├── package.json                # Vite & Tailwind v4 scripts/dependencies
└── README.md                   # Documentation
```

---

## 🚀 Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Shariar-Ahamed/first-tailwind-project.git
cd first-tailwind-project

# 2. Install dependencies
npm install

# 3. Start Vite development server
npm run dev
```

Or open `index.html` directly in your browser (Tailwind v4 browser CDN fallback is included).

---

## 👨‍💻 Author

**Shariar Ahamed**  
GitHub: [@Shariar-Ahamed](https://github.com/Shariar-Ahamed)
