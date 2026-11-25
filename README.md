<h1 align="center">+MediCore</h1>
<h2 align="center">Hospital Management System</h2>
 

> A connected workspace for the people and processes behind exceptional care.
<div align="center">

[![HTML](https://img.shields.io/badge/HTML-5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Storage](https://img.shields.io/badge/Storage-Browser%20localStorage-0E9F91?style=for-the-badge)](#-how-it-works)

**Explore:** [Features](#-features) · [Get started](#-get-started) · [Demo accounts](#-demo-accounts) · [Project structure](#-project-structure)

</div>


---
## 🏥 About

MediCore is a responsive, browser-based hospital management **prototype**. It brings patient and operational information into a single interface, with dashboards and tools tailored to four demo roles: administrator, doctor, patient, and staff.

>  This project runs entirely in the browser. It has no backend or database server; records are stored in the browser and the included credentials are for demonstration only. 

## ✨ Features

- **Role-specific workspaces** with dashboards for administrators, doctors, patients, and staff.
- **Hospital operations** for patients, doctors, departments, staff, rooms, admissions, and ambulances.
- **Care records** for medical records, diagnoses, and surgery operations.
- **Billing and resources** for bills, payments, insurance, medicines, and suppliers.
- **Patient support** with emergency contacts and feedback.
- **Record management** with searchable, filterable tables and create, edit, and delete actions.
- **Responsive interface** designed for desktop and mobile screens.
- **Browser persistence** for demo records using `localStorage`.

## 👥 Demo accounts

Choose a role on the sign-in screen and use the matching credentials:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@medicore.com` | `admin123` |
| Doctor | `doctor@medicore.com` | `doctor123` |
| Patient | `patient@medicore.com` | `patient123` |
| Staff | `staff@medicore.com` | `staff123` |

These are public demo credentials, **not secure authentication**. Role selection and visibility in this prototype are for demonstration—not production access control.

## 🚀 Get started

No package installation or build step is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/DB-Term-Project/Hospital-Management-System.git
   cd Hospital-Management-System
   ```

2. Start a local web server:

   ```bash
   python -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000) and sign in with one of the demo accounts.

You can also open `index.html` directly in a browser.

## 🧭 Workspaces

| Workspace | Example capabilities |
|---|---|
| **Administrator** | Hospital-wide overview and management of operational records |
| **Doctor** | Assigned patient information, clinical records, diagnoses, admissions, and surgeries |
| **Patient** | Personal care information, records, admissions, billing, insurance, and feedback |
| **Staff** | Patient services, room and admission operations, billing, suppliers, and medicine inventory |

Available sections and displayed records vary by role. This is demo behavior and should not be treated as a security boundary.

## 🛠️ Built with

- **HTML** for the application structure
- **CSS** for the responsive interface and visual system
- **Vanilla JavaScript** for rendering, interactions, and demo data
- **Browser storage** (`localStorage` and `sessionStorage`) for local prototype state

## 📁 Project structure

```text
Hospital-Management-System/
├── index.html   # Application shell and sign-in screen
├── styles.css   # Layout, components, and responsive styles
└── app.js       # Demo data, role workspaces, and interactions
```

## 💾 How it works

The app loads sample records in the browser and saves changes to `localStorage`. The selected demo role is kept in `sessionStorage` for the current browser session. Data is local to the browser profile and is not shared with other users or devices.

To reset the demo data, open the browser’s developer console on the app and run:

```js
localStorage.removeItem("medicore-prototype-v1");
sessionStorage.removeItem("medicore-role");
location.reload();
```

## 🔒 Security and privacy

MediCore is a front-end demonstration, not a production hospital information system. It does not provide server-side authentication, authorization, encrypted data storage, or a backend database. 

---

**MediCore** · Clearer operations. More connected care.
