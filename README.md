# Unit Conversion App

A **Unit Conversion web application Metric / Imperial** that allows users to enter a single number and instantly receive all related unit conversions for **distance, volume, and mass**.

The goal of this project is to provide a fast, clear, and user‑friendly way to understand how a value translates across the two measurements systems at once.

---

## 📸 Preview

![Unit Converter Screenshot](./Screenshot.png)

```
./Screenshot.png
```

## 🧠 How It Works

1. The user enters **one numeric value** in the input field.
2. After submitting the form, the application automatically calculates and displays:
   - **Distance conversions** (meters ⇄ feet)
   - **Volume conversions** (liters ⇄ gallons)
   - **Mass conversions** (kilograms ⇄ pounds)
3. All results are shown together, so the user can immediately compare conversions without switching tools or re‑entering values.

No page reloads are required — all calculations happen instantly in the browser.

---

## ✨ Features

- 🔢 Single input → multiple conversions
- 📏 Distance: meters ⇄ feet
- 🧪 Volume: liters ⇄ gallons
- ⚖️ Mass: kilograms ⇄ pounds
- ⚡ Instant results using JavaScript
- 🎨 Dark / Light theme toggle
- 💾 Theme preference saved with `localStorage`
- 📱 Fully responsive layout (mobile‑first)

---

## 🛠️ Technologies Used

- **HTML5** – semantic structure
- **CSS3**
  - Flexbox layout
  - CSS custom properties (variables)
  - `clamp()` for responsive sizing
  - `data-theme` attribute for theming
- **Vanilla JavaScript (ES6+)**
  - DOM manipulation
  - Event handling
  - Real‑time calculations

No frameworks or external libraries are used.

---

## 📂 Project Structure

```
├── index.html
├── style.css
├── script.js
└── README.md
```

---

## 🎨 Theme System

The application uses **CSS variables** to manage colors.
A `data-theme` attribute on the `<html>` element controls whether the app is displayed in **dark** or **light** mode.

The user can toggle the theme using the icon in the top‑right corner, and their preference is remembered across sessions.

---

## 🚀 Running the Project Locally

1. Clone or download the repository
2. Open `index.html` in your browser
3. Enter a number and view all related conversions instantly

No build tools or setup steps are required.

---

## 🔮 Possible Future Improvements

- Additional unit categories (temperature, speed, area)
- Conversion history
- Keyboard‑only interaction improvements
- Animated transitions between themes

---

## 👤 Author

Created by **Federico Celia** - https://www.linkedin.com/in/federico-celia-13b3851a8/

FullStack Web developer in progress — passionate about clean UI and functional JavaScript.

---

## 📄 License

This project is licensed under the
**Creative Commons Attribution–NonCommercial 4.0 International (CC BY‑NC 4.0)** license.

You are free to:

✔ Use the code  
✔ Modify it  
✔ Share it

…but **only for personal and non‑commercial purposes**.  
Commercial use is **not permitted**.

For full legal details, see the official license:  
🔗 https://creativecommons.org/licenses/by-nc/4.0/
