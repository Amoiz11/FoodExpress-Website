# 🍗 FoodExpress — Online Food Ordering Website

<p align="center">
  <a href="https://amoiz11.github.io/FoodExpress-Website/">
    <img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
</p>

<p align="center">
  🌐 <strong>Live Website:</strong> <a href="https://amoiz11.github.io/FoodExpress-Website/">https://amoiz11.github.io/FoodExpress-Website/</a>
</p>

> **FoodExpress** is a multi-page online food ordering website featuring an interactive menu, shopping cart, checkout flow, order receipt modal, and persistent order notification history.

> 🎓 **First University Project:** This was my **first university project**, where I applied **HTML, CSS, and JavaScript** in a practical, real-world web development setting — built collaboratively with **Team A-Z**.

---

## ✨ Features

- **🏠 Home Page (`index.html`):** Splash screen loader, hero banner, service highlights, and recent order notification history.
- **🍔 Interactive Menu (`menu.html`):** Browse food items across categories (**Burgers**, **Broast**, **Rolls**, and **Drinks**) with category filtering and item cards.
- **🛒 Shopping Cart & Checkout:** Add/remove items, view real-time totals, enter customer delivery details via modal form, and generate a formatted **order receipt**.
- **🔔 Order Notifications (`notif.html`):** Order status updates persisted locally in the browser using `localStorage`.
- **ℹ️ About & Contact (`about.html`, `contact.html`):** Brand story, team section, contact details, FAQ section, and message submission form.
- **⚡ Optional Backend Prototype (`main.py`):** Includes a lightweight FastAPI server with sample REST endpoints (`/api/menu`, `/api/orders`, `/api/notifications`, `/api/register`, `/api/login`, `/api/health`) and static file serving.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (`localStorage` for notifications)
- **Hosting:** GitHub Pages
- **Backend Prototype (optional):** Python, FastAPI, Uvicorn

---

## 📁 Project Structure

```text
FoodExpress-Website/
├── index.html                  # Home page
├── menu.html                   # Interactive food menu, cart & receipt modals
├── about.html                  # About page & team credits
├── contact.html                # Contact form & FAQ page
├── notif.html                  # Notifications page
├── api_test.html               # API test helper page
├── style.css                   # Main stylesheet
├── notification-style.css      # Notification styles
├── script.js                   # Menu data & frontend logic
├── main.py                     # Optional FastAPI prototype backend
├── requirements.txt            # Python dependencies for main.py
└── Orange_and_White_Illustrative_Catering_Food_Logo-removebg-preview.png
```

---

## 🚀 Running Locally

### Frontend (Static Site)
Open `index.html` directly in any browser (or serve the folder using VS Code Live Server).

### Optional FastAPI Backend
```bash
git clone https://github.com/Amoiz11/FoodExpress-Website.git
cd FoodExpress-Website
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

---

## 👥 Team

A project by **Team A-Z**:
- **Zohaib Rashid** — Group Leader
- **Syed Affan** — Member
- **Abdul Moiz** — Member (Project Idea)

---

<p align="center">
  <em>© 2025 FoodExpress — First University Web Project</em>
</p>
