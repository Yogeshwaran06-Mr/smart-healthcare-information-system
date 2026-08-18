# SmartCare India – Smart Healthcare Information System

A modern, responsive, and intuitive **Smart Healthcare Information System** web application designed for Indian healthcare users, built as a college micro-project.

---

## 📌 Project Overview

**SmartCare India** simplifies healthcare accessibility across India by helping citizens:
1. Discover accredited hospitals (AIIMS, Apollo, Fortis, Tata Memorial, KIMS, etc.) with real-time bed availability indicators.
2. Search and consult verified specialist doctors across multiple departments with clear consultation fees (₹).
3. Book OPD queue appointment tokens with instant printable/downloadable official appointment slips.
4. Manage patient health vitals (Blood Pressure, Pulse, Sugar, BMI) and view ABHA digital health cards in a dedicated Patient Dashboard.
5. Learn from an educational Indian disease & health awareness library (Diabetes, Dengue, Thyroid, Asthma) with nutritional lifestyle tips.
6. Access 24x7 emergency medical helplines (112, 108, 102, 1075, 104) and interactive first-aid guides with a 1-click SOS simulator.

---

## 🚀 Live Demo & How to Run

### Option 1: Direct File Opening
1. Double-click [`index.html`](file:///c:/Users/yoges/OneDrive/Desktop/micro%20project/index.html) to open the application directly in Google Chrome, Microsoft Edge, Mozilla Firefox, or Safari.

### Option 2: Local Python Server (Recommended for Presentation)
Open PowerShell or Terminal in the project root directory and run:
```powershell
python -m http.server 8000
```
Then visit:
```
http://localhost:8000/
```

---

## 🌟 Key Pages & Modules

| Module / Page | Highlights & Key Features |
| :--- | :--- |
| **1. Home Page** | Modern medical hero with animated health badges, 4 quick action cards (*Find Hospital, Find Doctor, Book OPD, Emergency SOS*), search bar with city filter, services grid, and health advisory ribbon. |
| **2. Patient Login & Register** | Dual-tab authentication system with real-time validation, 10-digit Indian phone verification, and a **1-Click Demo Login** button for instant college evaluation. |
| **3. Patient Dashboard** | Digital ABHA Health ID card, live vitals tracker (BP, Sugar, Pulse, BMI) with a "Log Vitals" modal, upcoming scheduled visits with *Print Slip, Reschedule, and Cancel* actions, and past consultation history. |
| **4. Find Hospitals** | Multi-city directory (Delhi, Mumbai, Bengaluru, Hyderabad, Chennai, Pune) with live General/ICU/Oxygen bed status pills, department badges, and interactive detail modals with affiliated doctors. |
| **5. Find Doctors** | Specialist doctor directory with ratings, experience, AIIMS/PGI alumni badges, OPD timings, INR (₹) consultation fees, and direct booking integration. |
| **6. Appointment Booking** | Interactive 4-step wizard: Hospital selection ➔ Doctor & date/time slot chips ➔ Patient details ➔ Review summary ➔ Instant confirmation token (`TK-014`) and printable receipt. |
| **7. Health Information** | Educational encyclopedia on high-prevalence Indian health conditions (Diabetes, Dengue, Hypertension, Thyroid, Asthma) with symptoms, causes, prevention, and Indian diet advice. |
| **8. Emergency & Safety** | 24/7 Indian emergency shortcuts (112, 108 Ambulance, 102 Maternity, 1075 Health Line, 104 Blood Bank), 1-Click SOS distress simulator with GPS coordinates, and step-by-step visual first-aid guides. |

---

## 🛠️ Technology Stack & Architecture

- **Frontend Structure**: Semantic HTML5 with accessibility standards (ARIA, clean hierarchy).
- **Styling & Design System**: Modern Vanilla CSS3 with CSS variables, Glassmorphism, medical color palette (cyan `#0284c7`, teal `#0d9488`, emergency red `#ef4444`, emerald `#10b981`), rounded cards, and smooth CSS micro-animations.
- **Client-Side Engine**: Modular Vanilla JavaScript (ES6+) with hash-based single-page application (SPA) routing, toast alerts, modal managers, and live search/filter listeners.
- **State Persistence**: Browser `localStorage` for patient accounts, health vitals, and booked appointments.
- **Responsive Layout**: Media queries tailored for mobile (320px–480px), tablets (768px–992px), and desktop displays (1200px+).

---

## 📁 File Structure

```
micro project/
├── index.html              # Main application shell with seamless 8-view SPA navigation & modals
├── css/
│   ├── main.css            # Base design system, typography, colors, resets, top emergency bar
│   ├── components.css      # Reusable UI components (buttons, badges, modals, wizard, cards, toasts)
│   ├── pages.css           # View-specific styles for Home, Auth, Dashboard, Hospitals, Doctors, SOS
│   └── responsive.css      # Media queries and responsive breakpoints
├── js/
│   ├── data.js             # Mock Indian healthcare database (hospitals, doctors, diseases, first-aid)
│   ├── auth.js             # Session management, validation, 1-click demo login, local storage
│   ├── search-filter.js    # Live searching & multi-parameter filtering for hospitals, doctors & health
│   ├── appointment.js      # 4-Step interactive booking wizard, dynamic slot picker, printable slip
│   ├── dashboard.js        # Patient profile, vitals editor, appointment reschedule/cancel actions
│   ├── emergency.js        # 1-Click SOS trigger simulator, 108/112 dialer, first aid accordion
│   └── app.js              # Central router, toast notification engine, mobile menu, app bootstrap
└── README.md               # Project documentation, college demo guide, architecture & viva notes
```

---

## 🎓 College Viva & Presentation Cheatsheet

### Q1: What is the main objective of SmartCare India?
> **Answer**: SmartCare India is designed to streamline healthcare access by providing a unified digital portal for hospital discovery, doctor consultations, instant OPD queue token generation, and emergency helpline access tailored for Indian citizens.

### Q2: How is data managed without a complex server setup?
> **Answer**: The application utilizes a modular client-side JavaScript architecture with realistic mock data (`js/data.js`) and `localStorage` for session persistence. This allows seamless demonstration of registration, login, vitals tracking, and appointment booking without requiring external database dependencies during evaluation.

### Q3: Why is there an explicit medical disclaimer?
> **Answer**: As per digital health and medical ethics standards, the system functions as an **information and appointment-management demo**. It does not perform automated clinical diagnosis or replace professional medical consultations.

### Q4: How is mobile responsiveness achieved?
> **Answer**: Through responsive CSS3 flexbox and grid layouts, dynamic font scaling, collapsible slide-out mobile navigation menus, and media query breakpoints (at 1200px, 992px, 768px, and 480px).

---

## 🛡️ Medical Disclaimer
*This system is developed strictly for college micro-project educational and demonstration purposes. All doctor, hospital, and appointment records are simulated mock data. In actual medical emergencies, dial 112 or 108 immediately.*
