<div align="center">

<img src="https://img.shields.io/badge/MediCore-Hospital%20Management%20System-00c8ff?style=for-the-badge&logo=heart&logoColor=white"/>

# 🏥 MediCore — Hospital Management System

**A beautifully designed, role-based hospital management system built entirely in vanilla HTML, CSS & JavaScript.**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![No Framework](https://img.shields.io/badge/No%20Framework-Zero%20Dependencies-00e0a0?style=flat-square)](.)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

<br/>

> *Built by **PRMSH TECH** — empowering African healthcare through smart technology.*

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Role-Based Access](#-role-based-access-control)
- [Screenshots](#-screenshots)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Team](#-team)
- [License](#-license)

---

## 🌟 Overview

**MediCore** is a full-featured, web-based Hospital Management System that brings every aspect of hospital operations into one unified platform. Designed with a modern dark UI, cinematic login experience, and strict role-based architecture, MediCore gives each staff member — administrator, doctor, nurse, or receptionist — their own personalised dashboard with exactly the tools they need and nothing they shouldn't have.

The entire system runs from a **single HTML file** with no backend, no database server, and no external dependencies beyond a CDN for icons and fonts. User accounts and session data are persisted through the browser's `localStorage`.

---

## ✨ Features

### 🔐 Authentication & Security
- Beautiful split-screen login with a **full-bleed hero carousel** (4 auto-rotating hospital images)
- **User registration** — create your own account with name, username, department, password, and role
- Accounts stored persistently in `localStorage` — survive browser refresh and restarts
- **Session persistence** — stay logged in across tabs and page reloads
- Password validation, duplicate username detection, and friendly error messaging
- **Quick-pick saved accounts** — one-click sign-in from registered account cards

### 👥 Role-Based Access Control (RBAC)
Each role gets a unique dashboard and restricted navigation — no role can access what they aren't permitted to.

### 📊 Admin Dashboard
- Full-screen slideshow hero with hospital stats
- Live patient, doctor, appointment and pharmacy counters
- Recent patients, today's schedule, department occupancy bars, and announcements

### 🏥 Patient Management
- Add, edit, view and delete patient records
- Search and filter by department and status
- Full patient profile with medical notes, assigned doctor, and contact info

### 👨‍⚕️ Doctor Management *(Admin only)*
- Doctors start **blank** — the admin builds the roster from scratch
- Add doctors with specialization, department, rating and duty status
- Edit or remove doctor records
- Visual card grid with gradients and star ratings

### 📅 Appointments
- Book appointments linking patients to doctors
- Filter by status (Confirmed, Waiting, Urgent, Completed, Cancelled)
- Edit and cancel existing appointments

### 💊 Pharmacy
- Drug inventory management with stock and expiry tracking
- **Low stock alerts** (under 20 units) and **expiry warnings**
- Add, edit and remove drugs *(Admin only)*
- Read-only view for Doctors and Nurses

### 🔬 Laboratory
- Create and manage lab test requests
- Link tests to patients and requesting doctors
- Track status: Pending → Scheduled → Processing → Completed

### 💰 Billing & Invoices
- Create invoices with services, amounts, and payment method
- Live revenue and outstanding payment stats
- Status tracking: Pending, Paid, Overdue

### 🛏️ Room & Bed Management
- Visual room grid with colour-coded status (Available, Occupied, Maintenance)
- Real-time occupancy summary
- Add and update rooms *(Admin only)*

### 🔔 Live Notification System
- **Every CRUD action fires a real notification** — adding a patient, booking an appointment, adding a drug, etc.
- Notifications panel accessible via the bell icon in the topbar
- Unread count badge with bump animation
- Mark individual notifications as read, mark all read, or clear all
- Notifications persist in `localStorage` across sessions
- System notifications seeded on first login

### 📈 Reports & Analytics
- Monthly admissions bar chart
- Revenue trend line chart
- Department revenue breakdown
- Patient type donut chart

---

## 🛡️ Role-Based Access Control

| Feature | Admin | Doctor | Nurse | Receptionist |
|---|:---:|:---:|:---:|:---:|
| Admin Dashboard | ✅ | ❌ | ❌ | ❌ |
| Doctor Dashboard | ❌ | ✅ | ❌ | ❌ |
| Nurse Dashboard | ❌ | ❌ | ✅ | ❌ |
| Front Desk Dashboard | ❌ | ❌ | ❌ | ✅ |
| View Patients | ✅ | ✅ | ✅ | ✅ |
| Add / Edit Patients | ✅ | ✅ | ✅ | ❌ |
| Delete Patients | ✅ | ✅ | ✅ | ❌ |
| Add / Edit / Delete Doctors | ✅ | ❌ | ❌ | ❌ |
| Book Appointments | ✅ | ✅ | ✅ | ✅ |
| Pharmacy (View) | ✅ | ✅ | ✅ | ❌ |
| Pharmacy (Add / Edit / Delete) | ✅ | ❌ | ❌ | ❌ |
| Lab Requests | ✅ | ✅ | ✅ | ❌ |
| Billing | ✅ | ❌ | ❌ | ✅ |
| Room Management (View) | ✅ | ❌ | ✅ | ❌ |
| Room Management (Add / Edit) | ✅ | ❌ | ❌ | ❌ |
| Reports & Analytics | ✅ | ❌ | ❌ | ❌ |

---

## 🚀 Getting Started

### Prerequisites
- Any modern web browser (Chrome, Firefox, Edge, Safari)
- No installation required
- No server required
- No internet required after first load *(fonts and icons are CDN-loaded)*

### Running the App

**Option 1 — Direct open**
```bash
# Simply double-click medicore.html
# or drag it into your browser window
```

**Option 2 — Clone and open**
```bash
git clone https://github.com/PRMSHTECH/medicore.git
cd medicore
# Open medicore.html in your browser
```

**Option 3 — Local server (recommended for development)**
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Then visit http://localhost:8000/medicore.html
```

---

## 📖 Usage

### First Time Setup

1. Open `medicore.html` in your browser
2. Click **"Create Account"** tab on the login screen
3. Select your role (Admin recommended for first setup)
4. Fill in your details and create your account
5. Sign in — a default `admin / admin123` account is also pre-seeded

### Adding Doctors (Admin)
> ⚠️ The doctor list starts **completely empty** by design. The administrator must add all doctors before they can be assigned to patients or appointments.

1. Log in as **Admin**
2. Navigate to **Doctors** in the sidebar
3. Click **"Add Doctor"**
4. Fill in name, specialization, department, status and rating
5. Save — the doctor will now appear in appointment and patient dropdowns

### Notifications
- Every action (adding patients, booking appointments, low stock alerts, etc.) automatically fires a notification
- Click the **🔔 bell icon** in the top bar to open the notifications panel
- Use **"Mark all read"** or **"Clear all"** to manage your notification inbox

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **HTML5** | Structure and markup |
| **CSS3** | Styling, animations, glassmorphism, grid/flex layouts |
| **Vanilla JavaScript (ES6+)** | All logic, CRUD operations, routing, state management |
| **localStorage API** | User accounts, sessions, notifications persistence |
| **Font Awesome 6.5** | Icons (CDN) |
| **Google Fonts** | Cormorant Garamond + DM Sans + Space Mono (CDN) |
| **Unsplash** | Hero carousel images (CDN) |

**Zero npm. Zero build tools. Zero backend. One file.**

---

## 📁 Project Structure

```
medicore/
│
├── medicore.html          # The entire application (HTML + CSS + JS)
├── README.md              # This file
└── LICENSE                # MIT License
```

> The entire application — all styles, all logic, all markup — lives inside `medicore.html`. This makes it trivially easy to deploy, share, and run anywhere.

---

## 🎨 Design Highlights

- **Dark navy theme** with cyan (`#00c8ff`) and teal (`#00e0a0`) accent palette
- **Glassmorphism login card** with backdrop blur and border glow
- **Split-screen login** — full-bleed hero carousel on the left, compact auth card on the right
- **Cormorant Garamond** display font for headings, **DM Sans** for body text
- **Role-coloured UI** — each role has a unique colour identity throughout the interface
- Smooth page transitions, modal animations, toast notifications and slideshow effects
- Fully **responsive** — adapts gracefully to tablet and mobile screens

---

## 👨‍💻 Team

Built with 💙 by **PRMSH TECH**

| Name | Role | Institution |
|---|---|---|
| **Prince Masunga Mshanaga** | CEO & Founder | PRMSH TECH |
| **Sepo Nicole Nalungwe** | Software Engineer | ZCAS University |
| **Nashiol Nyirongo** | Software Engineer | ZCAS University |
| **Tumbikani Thomas Kapandamake** | Software Engineer | ZCAS University |

> *We are a young, ambitious Zambian tech team building real solutions for real problems. This is just the beginning.*

---

## 🗺️ Roadmap

- [ ] Backend integration (Node.js / Python API)
- [ ] Real database (PostgreSQL / MongoDB)
- [ ] Multi-hospital / multi-branch support
- [ ] Patient portal (self-registration & appointment booking)
- [ ] PDF invoice and report export
- [ ] Mobile app (React Native)
- [ ] SMS & email notification integration
- [ ] Dark / light theme toggle

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Made with ❤️ in Zambia 🇿🇲**

*PRMSH TECH — Building the future of African healthcare technology*

⭐ **Star this repo if you found it useful!** ⭐

</div>
