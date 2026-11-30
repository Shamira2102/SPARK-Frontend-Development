<div align="center">

# ✨ SPARK 2026

### Event Registration Website

A responsive frontend web application for a college-level technical and non-technical event.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

**[🚀 View Live Website](https://shamira2102.github.io/SPARK-Frontend-Development/)**

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Objectives](#-objectives)
- [Features](#-features)
- [Tech Stack](#️-tech-stack)
- [Event Schedule](#-event-schedule)
- [Events](#-events)
- [Registration Workflow](#-registration-workflow)
- [Form Validation](#-form-validation)
- [Design](#-design)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Screenshots](#️-screenshots)
- [Deployment](#-deployment)
- [Current Limitations](#️-current-limitations)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 📌 Overview

**SPARK 2026** gives participants event information, the day's schedule, and an interactive registration form where they can choose their department, role, and preferred events. It is built with plain HTML, CSS, and JavaScript, with a focus on a clean and engaging registration experience.

> [!NOTE]
> This is a **frontend-only** project. Registration details are not stored or sent to any server.

---

## 🎯 Objectives

- Present the SPARK 2026 event schedule clearly.
- Let participants register by entering their personal details.
- Offer multiple department and participant-role options.
- Allow selection of multiple events using checkboxes.
- Validate registration details before submission.
- Show a separate registration success page.
- Create an engaging interface with an animated background.

---

## 🌟 Features

### 🏠 Event Landing Page
- Event title and a description highlighting talent, creativity, and innovation.
- Dark theme with golden/orange accents.
- Centered, organized layout.

### 🎇 Animated Particle Background
- Built with the HTML Canvas API.
- 60 floating particles with JavaScript-controlled position, movement, size, and opacity.
- Smooth, continuous animation using `requestAnimationFrame()`.
- Canvas resizes with the browser window.
- Subtle effect that does not interfere with user interaction.

### 📝 Registration Form

| Field | Input Type | Details |
|---|---|---|
| Full Name | Text | Required |
| Email ID | Email | Required, validated by the browser |
| Department | Dropdown | CSE, CSD, AIML, IT, ADS, ECE, EEE |
| Role | Dropdown | Student, Teacher, Guest |
| Events | Checkboxes | 8 events, at least one required |

### ✅ Registration Success Page
- Dedicated `success.html` page.
- Success checkmark, thank-you message, and completion confirmation.
- Same dark visual style as the main page.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **HTML5** | Page structure and content |
| **CSS3** | Styling, layout, responsiveness, and visual effects |
| **JavaScript** | Form validation, canvas animation, and page navigation |
| **HTML Canvas API** | Animated particle background |
| **GitHub** | Source code repository and version control |
| **GitHub Pages** | Hosting and deployment |

---

## 🗓 Event Schedule

| Time | Activity |
|---|---|
| 09:00 AM | Event Starts |
| 10:00 AM – 12:00 PM | Technical Events |
| 12:30 PM – 01:30 PM | Lunch Break |
| 02:00 PM – 04:00 PM | Non-Technical Events |

---

## 🏆 Events

| 💻 Technical Events | 🎉 Non-Technical Events |
|---|---|
| Debugging | Connections |
| Front-end Development | Find the Logo |
| Poster Making | Just a Minute |
| Design a Webpage (UI/UX) | Stack the Cup |

---

## 🔄 Registration Workflow

```mermaid
flowchart TD
    A[Open the website] --> B[View description and schedule]
    B --> C[Scroll to the registration form]
    C --> D[Enter name and email]
    D --> E[Select department and role]
    E --> F[Choose events]
    F --> G[Click Submit Registration]
    G --> H{Required fields and email valid?}
    H -- No --> I[Browser shows a validation message]
    I --> C
    H -- Yes --> J{At least one event selected?}
    J -- No --> K[Alert: Please select at least one event.]
    K --> F
    J -- Yes --> L[Redirect to success.html]
    L --> M[Success message displayed]
```

---

## 🔍 Form Validation

| Check | Handled By | Behaviour |
|---|---|---|
| Mandatory fields | HTML `required` attribute | Submission is blocked until filled |
| Email format | Built-in browser validation | Invalid addresses are rejected |
| Event selection | JavaScript | Shows the alert `Please select at least one event.` |
| Successful validation | JavaScript | Redirects to `success.html` |

---

## 🎨 Design

| Element | Implementation |
|---|---|
| Background | Dark, `#0b0b16` |
| Accent color | Golden/orange, `#ffb86b` |
| Container | Semi-transparent `rgba()` with `backdrop-filter: blur()` |
| Typography | Light-colored text for readability |
| Inputs and buttons | Rounded corners |
| Event checklist | Responsive CSS Grid with `auto-fit` |
| Background effect | Floating particle animation |

---

## 📂 Project Structure

```text
SPARK-Frontend-Development/
├── index.html      # Landing page, schedule, registration form, styles, and scripts
├── success.html    # Registration confirmation page
└── README.md       # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- [Git](https://git-scm.com/) (to clone the repository)
- Python 3 (optional, for running a local server)

### Installation

```bash
git clone https://github.com/shamira2102/SPARK-Frontend-Development.git
cd SPARK-Frontend-Development
```

No dependencies or build steps are required.

### Run Locally

**Option 1: Open directly**

Double-click `index.html` to open it in your browser.

**Option 2: Use a local server**

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## 🖼️ Screenshots

> 📷 Screenshots will be added soon.

| Page | Preview |
|---|---|
| Landing Page | _Coming soon_ |
| Registration Form | _Coming soon_ |
| Success Page | _Coming soon_ |

---

## 🌐 Deployment

The website is hosted on **GitHub Pages**.

🔗 **Live URL:** https://shamira2102.github.io/SPARK-Frontend-Development/

---

## ⚠️ Current Limitations

- Frontend-only, with no backend.
- No database connection.
- Registration details are not stored or transmitted.
- No email confirmation is sent.
- The success page is reached through a client-side redirect after frontend validation.
- No persistent registration records.

---

## 🔮 Future Enhancements

These are possible improvements and are **not yet implemented**.

- [ ] Backend service to receive registrations
- [ ] Database to store participant records
- [ ] Email confirmation after registration
- [ ] Duplicate registration checks
- [ ] Admin dashboard to view and export registrations
- [ ] Inline error messages in place of browser alerts
- [ ] Accessibility improvements, including a reduced-motion option

---

## 👩‍💻 Author

**Shamira Shaheen S**<br>
Computer Science and Design, Sona College of Technology

[![GitHub](https://img.shields.io/badge/GitHub-shamira2102-181717?style=flat-square&logo=github)](https://github.com/shamira2102)

---

<div align="center">

⭐ **If you like this project, consider giving it a star!**

</div>
