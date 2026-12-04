# Practice Studio Dashboard

A responsive studio overview dashboard built with **HTML**, **Vanilla JavaScript**, and **Tailwind CSS v4**. It features a mobile-first layout, accessible interactive states, and a class-based light/dark theme switcher.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Installation & Execution](#installation--execution)
  - [Customization](#customization)
- [Author](#author)

---

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the dashboard depending on their device's screen size (mobile single-column vs. desktop two-column layout with a `160px` fixed sidebar).
- Toggle between **light and dark modes** using the **Theme** button, updating container surfaces, card borders, and text contrast smoothly.
- See clear interactive states (`hover`, `focus-visible` outlines, and `disabled` styles) on navigation links and action buttons.

### Screenshot

| Light Mode | Dark Mode |
| :---: | :---: |
| **Desktop** | **Desktop** |
| ![Desktop Light](./screenshots/desktop-light.jpeg) | ![Desktop Dark](./screenshots/desktop-dark.jpeg) |
| **Mobile** | **Mobile** |
| ![Mobile Light](./screenshots/mobile-light.png) | ![Mobile Dark](./screenshots/mobile-dark.png) |

### Links

- **Repository URL:** [GitHub Repository](https://github.com/rolando2012/studio-dashboard-tailwind)
- **Live Site URL:** [Live Demo](https://rolando2012.github.io/studio-dashboard-tailwind/)

---

## My process

### Built with

- Semantic **HTML5** markup
- **Tailwind CSS v4** (`@theme`, `@custom-variant`, CSS-first configuration)
- **CSS Grid** & **Flexbox** (Mobile-first workflow)
- **Vanilla JavaScript** (DOM class toggling for theme switching)

### What I learned

In this project, I practiced building a scalable design token architecture directly in CSS using **Tailwind CSS v4**:

- **CSS-First Theme Tokens:** Defining custom surfaces and hover states via `@theme` instead of relying on a legacy `tailwind.config.js` file.
- **Class-Based Dark Mode in v4:** Overriding the default `prefers-color-scheme` behavior with `@custom-variant dark (&:where(.dark, .dark *));` so JavaScript can toggle the `.dark` class dynamically.
- **Visual Hierarchy:** Using layered surface colors (`day-surface` / `night-surface`) to give metric cards depth in both light and dark modes.

```css
@import 'tailwindcss';

@theme {
  --color-night: #162438;
  --color-night-surface: #1e314b;
  --color-night-hover: #263d5c;

  --color-day-surface: #f1f5f9;
  --color-day-hover: #e2e8f0;
}

@custom-variant dark (&:where(.dark, .dark *));
```

### Installation & Execution

1. **Prerequisites:** Make sure you have [Node.js](https://nodejs.org) (v18+) installed.

2. **Clone the repository:**
   ```bash
   git clone https://github.com/rolando2012/studio-dashboard-tailwind.git
   cd studio-dashboard-tailwind
   ```

3. **Install dependencies:**
   ```bash
   npm install
   ```

4. **Run in development mode (watch for changes):**
   ```bash
   npm run dev
   ```

5. **Build minified CSS for production:**
   ```bash
   npm run build
   ```

6. **Preview locally:**
   Open `index.html` in your browser (or use **Live Server** in VS Code) and click **Theme** to switch modes.

### Customization

To adjust the color palette, modify the `@theme` variables in `./src/input.css` and re-run the Tailwind CLI build command.

---

## Author

- Github - [@rolando2012](https://github.com/rolando2012)
- LinkedIn - [Rolando Mercado Rojas
](https://www.linkedin.com/in/rolando-mercado-rojas/)