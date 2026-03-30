# 🎨 Paint Color Tournament

A **mobile-first web app** that helps you discover your favorite paint colors through **elimination-style tournaments**.

Instead of scrolling endlessly through color palettes, this app lets you **compare colors head-to-head**, rank them over time, and refine your taste with each tournament.

---

## 🚀 Features

### 🏆 Tournament System

* 32 random colors per tournament
* Single-elimination bracket (5 rounds)
* Head-to-head color comparisons
* Progressive winner selection

### 📊 Smart Ranking

* Colors earn points based on how far they advance:

  * Round 1 → 1 point
  * Round 2 → 2 points
  * Round 3 → 3 points
  * Round 4 → 4 points
  * Finalist → 5 points
  * Winner → 6 points
* Rankings persist across tournaments

### 🔁 Iterative Learning

* Each new tournament:

  * Prioritizes high-ranking colors
  * Reintroduces random colors to avoid bias
* Helps you converge toward your true favorites

---

## 👤 Profiles System

* Create multiple user profiles
* Each profile stores:

  * Color rankings
  * Tournament progress
* Manage profiles:

  * Rename
  * Delete
  * Switch between users

---

## 💾 Data Storage

* 100% client-side
* Uses **localStorage / cookies**
* No backend required
* Data persists across sessions

---

## 📱 Mobile-First Design

* Fully responsive
* Touch-friendly interface
* Clean and minimal UI
* Smooth transitions between rounds

---

## 🎨 Color Dataset

* Large dataset (1000+ colors)
* Inspired by real paint systems (Trimetal, RAL, etc.)
* Each color includes:

  * Name
  * HEX value
* Visual swatches for easy comparison

---

## 🧩 Tech Stack

* HTML (single file)
* CSS (responsive design)
* Vanilla JavaScript (no frameworks)

---

## 📦 Installation

Simply open the HTML file in your browser:

```bash
git clone https://github.com/your-username/paint-color-tournament.git
cd paint-color-tournament
open index.html
```

---

## 🎯 Use Case

Perfect for:

* Choosing wall colors for your home
* Narrowing down paint options
* Designers exploring palettes
* Anyone overwhelmed by too many color choices

---

## ✨ Future Improvements

* Export favorite palette
* Visual room mockups
* Brand-specific filters (Trimetal, RAL, etc.)
* Share results with others

---

## 📄 License

MIT License

---

## 💡 Inspiration

Choosing colors is hard — this app turns it into a **game-like decision process** that gets smarter over time.
