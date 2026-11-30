# ✨ SPARK 2026 – Event Registration Website

A responsive, frontend-only event registration website for **SPARK 2026**, a college-level technical and non-technical event. Built with HTML, CSS and JavaScript, it presents the event schedule and offers an interactive registration form over an animated particle background.

## 🔗 Links

**🌐 Live Website:**  
https://shamira2102.github.io/SPARK-Frontend-Development/

**🎥 Demo Video:**  
https://drive.google.com/file/d/1RboVDcicAmJBJkkKF5xpvf346DEZT2gy/view?usp=sharing

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Objectives](#-objectives)
- [Features](#-features)
- [Technologies Used](#️-technologies-used)
- [Event Schedule](#️-event-schedule)
- [Events](#-events)
- [Registration Workflow](#-registration-workflow)
- [Form Validation](#-form-validation)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Deployment](#-deployment)
- [Current Limitations](#️-current-limitations)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 📖 Overview

SPARK 2026 gives participants a single place to view event information, check the schedule and fill in a registration form with their department, role and preferred events. The focus is a visually appealing and user-friendly registration experience that celebrates talent, creativity and innovation.

## 🎯 Objectives

- Present the SPARK 2026 event schedule clearly
- Let participants register with their personal details
- Offer multiple department and participant-role options
- Allow selection of multiple events
- Validate registration details before submission
- Show a separate registration success page
- Create an engaging interface with an animated background

## 🚀 Features

### 🏠 Event Landing Page
- Event title and description
- Dark theme with golden/orange accents
- Centered, organized layout

### 🌌 Animated Background
- HTML Canvas with 60 floating particles
- JavaScript control of particle position, movement, size and opacity
- Continuous animation using `requestAnimationFrame()`
- Canvas resizes with the browser window
- Subtle effect that does not interfere with user interaction

### 📝 Registration Form

| Field | Input Type | Details |
|---|---|---|
| Full Name | Text | Required |
| Email ID | Email | Required, with HTML email validation |
| Department | Dropdown | CSE, CSD, AIML, IT, ADS, ECE, EEE |
| Role | Dropdown | Student, Teacher, Guest |
| Event Selection | Checkboxes | 8 events, at least one required |

### ✅ Registration Success Page
A separate `success.html` page displays a success checkmark, a thank-you message and a registration confirmation, in the same dark theme as the main page.

### 🎨 UI Design

| Element | Implementation |
|---|---|
| Background | Dark `#0b0b16` |
| Accent color | Golden/orange `#ffb86b` |
| Container | Semi-transparent `rgba()` with `backdrop-filter: blur()` glass effect |
| Typography | Light-colored text for readability |
| Controls | Rounded input fields and buttons |
| Event checklist | Responsive CSS Grid with `auto-fit` |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Styling, layout, responsiveness and visual effects |
| JavaScript | Form validation, canvas animation and page navigation |
| HTML Canvas API | Animated particle background |
| GitHub | Source code repository and version control |
| GitHub Pages | Hosting and deployment |

## 🗓️ Event Schedule

| Time | Activity |
|---|---|
| 09:00 AM | Event Starts |
| 10:00 AM – 12:00 PM | Technical Events |
| 12:30 PM – 01:30 PM | Lunch Break |
| 02:00 PM – 04:00 PM | Non-Technical Events |

## 🏆 Events

| 💻 Technical Events | 🎲 Non-Technical Events |
|---|---|
| Debugging | Connections |
| Front-end Development | Find the Logo |
| Poster Making | Just a Minute |
| Design a Webpage (UI/UX) | Stack the Cup |

## 🔄 Registration Workflow

1. Open the SPARK 2026 website.
2. View the event description and schedule.
3. Scroll to the registration section.
4. Enter your full name and email address.
5. Select your department and role.
6. Choose one or more events.
7. Click the **Submit Registration** button.
8. The browser and JavaScript validate the form.
9. On success, you are redirected to `success.html`, which shows the confirmation message.

## 🔍 Form Validation

| Check | Method |
|---|---|
| Mandatory fields are filled | HTML `required` attribute |
| Email format is valid | Built-in browser email validation |
| At least one event is selected | JavaScript |

If no event is selected, the following alert appears:

```text
Please select at least one event.
```

The redirect to the success page happens only after validation succeeds.

## 📁 Project Structure

```text
SPARK-Frontend-Development/
├── index.html     # Landing page, schedule, registration form, styles and scripts
├── success.html   # Registration confirmation page
└── README.md      # Project documentation
```

## 💻 Getting Started

### Prerequisites
- A modern web browser
- [Git](https://git-scm.com/) (optional, for cloning)

No build step or package installation is required.

### Installation

```bash
git clone https://github.com/shamira2102/SPARK-Frontend-Development.git
cd SPARK-Frontend-Development
```

Alternatively, download the repository as a ZIP file from GitHub and extract it.

### Run Locally

Open `index.html` directly in your browser.

To serve it through a local server instead (requires Python 3):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## 🌍 Deployment

The website is hosted on **GitHub Pages** and is publicly accessible through the [live website link](https://shamira2102.github.io/SPARK-Frontend-Development/).

## ⚠️ Current Limitations

- Frontend-only project with no backend
- No database connection
- Registration details are not stored or sent to a server
- No email confirmation is sent
- The success page is reached through client-side redirection after frontend validation
- No persistent registration records

## 🔮 Future Enhancements

- Backend service to receive registrations
- Database to store participant records
- Email confirmation after registration
- Admin dashboard to view and manage registrations
- Duplicate registration checks
- Downloadable registration pass
- Further accessibility and mobile layout improvements

## 👩‍💻 Author

**Shamira Shaheen S**  
Computer Science and Design, Sona College of Technology  
GitHub: [@shamira2102](https://github.com/shamira2102)

---

⭐ If you like this project, consider giving the repository a star!
