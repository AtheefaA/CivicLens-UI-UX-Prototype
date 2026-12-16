<div align="center">

<img src="./civiclens-banner.svg" alt="CivicLens – Smart Civic Issue Reporting Platform" width="100%"/>

<br/>

![Status](https://img.shields.io/badge/Status-UI%2FUX%20%26%20Prototyping-6366F1?style=for-the-badge)
![Design](https://img.shields.io/badge/Designed%20in-Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Screens](https://img.shields.io/badge/Screens-20-34D399?style=for-the-badge)
![Prototype](https://img.shields.io/badge/Prototype-Interactive-38BDF8?style=for-the-badge)

**Report it. Track it. See it fixed.**

[View Prototype](#-live-prototype) · [Screenshots](#-screenshots) · [Features](#-key-features) · [Design System](#-design-system) · [Roadmap](#-roadmap)

</div>

---

## 📖 Overview

**CivicLens** is a UI/UX design and interactive prototyping project, created in **Figma**, that tackles a real-world problem: citizens often have no simple, transparent way to report public issues or find out what happened afterwards.

The platform lets people report problems such as **potholes, overflowing garbage, damaged streetlights, drainage blockages and water leakage** in a few taps, and gives local authorities a dashboard to manage and analyse those complaints.

The project's goal is a **realistic, visually polished and fully navigable prototype** that shows how technology can improve communication between citizens and local authorities, increase transparency and encourage community participation.

---

## 🎯 Problem & Solution

| ❌ The Problem | ✅ The CivicLens Approach |
|---|---|
| Complaint channels are scattered and hard to find | One app for every civic issue type |
| Citizens never learn what happened to a report | Live complaint tracking and notifications |
| Authorities lack structured, location-tagged data | Photo and map-pin based reports with categories |
| Little visibility of neighbourhood issues | Community feed and interactive issue map |
| Manual triage and no analytics | Admin dashboard with status management and insights |

---

## ✨ Key Features

### 👤 Citizen App (18 screens)

| Module | Description |
|---|---|
| **Splash & Onboarding** | Branded launch screen and a short introduction explaining how reporting works |
| **Log in & Registration** | Simple, accessible sign-in and account creation flows |
| **Home Dashboard** | Quick report actions, nearby issues and recent activity |
| **Explore Issues** | Browse issues reported in your area |
| **Issue Map** | See reported issues as pins on an interactive map |
| **Report Flow** | Choose a category → upload a photograph → confirm the location → get a submission confirmation |
| **My Complaints** | A list of every report you have filed, with its current status |
| **Complaint Details** | Full report information with a step-by-step progress timeline |
| **Community Feed** | See and follow what is being reported around you |
| **Community Issue Details** | Open any neighbourhood issue to view its details and status |
| **Notifications** | Status updates and authority responses |
| **Profile & Settings** | Personal details, preferences and account controls |

### 🛠️ Admin Dashboard (2 screens)

| Module | Description |
|---|---|
| **Admin Analytics** | Insights on complaint volumes, categories and resolution progress |
| **Admin Complaint Management** | Filter, review, assign and update the status of complaints |

---

## 📱 Screenshots

### 🔐 Onboarding & Authentication

<div align="center">

| 1. Splash | 2. Onboarding | 3. Log in | 4. Registration |
|:---:|:---:|:---:|:---:|
| <img src="./screenshots/01-splash.png" width="200"/> | <img src="./screenshots/02-onboarding.png" width="200"/> | <img src="./screenshots/03-login.png" width="200"/> | <img src="./screenshots/04-registration.png" width="200"/> |

</div>

### 🏠 Discover Issues

<div align="center">

| 5. Home Dashboard | 6. Explore Issues | 7. Issue Map |
|:---:|:---:|:---:|
| <img src="./screenshots/05-home-dashboard.png" width="220"/> | <img src="./screenshots/06-explore-issues.png" width="220"/> | <img src="./screenshots/07-issue-map.png" width="220"/> |

</div>

### 📝 Report an Issue

<div align="center">

| 8. Report Category | 9. Upload Photograph | 10. Confirm Location | 11. Report Submitted |
|:---:|:---:|:---:|:---:|
| <img src="./screenshots/08-report-category.png" width="200"/> | <img src="./screenshots/09-upload-photograph.png" width="200"/> | <img src="./screenshots/10-confirm-location.png" width="200"/> | <img src="./screenshots/11-report-submitted.png" width="200"/> |

</div>

### 📊 Track & Engage

<div align="center">

| 12. My Complaints | 13. Complaint Details | 14. Community Feed | 15. Community Issue Details | 16. Notifications |
|:---:|:---:|:---:|:---:|:---:|
| <img src="./screenshots/12-my-complaints.png" width="170"/> | <img src="./screenshots/13-complaint-details.png" width="170"/> | <img src="./screenshots/14-community-feed.png" width="170"/> | <img src="./screenshots/15-community-issue-details.png" width="170"/> | <img src="./screenshots/16-notifications.png" width="170"/> |

</div>

### 👤 Account

<div align="center">

| 17. Profile | 18. Settings |
|:---:|:---:|
| <img src="./screenshots/17-profile.png" width="220"/> | <img src="./screenshots/18-settings.png" width="220"/> |

</div>

### 🛠️ Admin Dashboard

<div align="center">

| 19. Admin Analytics | 20. Admin Complaint Management |
|:---:|:---:|
| <img src="./screenshots/19-admin-analytics.png" width="420"/> | <img src="./screenshots/20-admin-complaint-management.png" width="420"/> |

</div>

---

## 🔄 Complaint Lifecycle

<div align="center">
<img src="./civiclens-flow.svg" alt="Animated complaint lifecycle: Report, Locate, Triage, Resolve, Notify" width="100%"/>
</div>

---

## 📊 Project Progress

<div align="center">
<img src="./civiclens-progress.svg" alt="Animated bar chart of design progress by phase" width="85%"/>
</div>

> Progress values reflect the current design status and are updated as phases complete.

---

## 🗂️ Issue Categories

<div align="center">
<img src="./civiclens-issues.svg" alt="Animated donut chart of the five issue categories" width="85%"/>
</div>

> The percentages above are **illustrative sample data** used to populate the analytics screens in the prototype.

---

## 🧭 App Structure

```mermaid
flowchart TD
    S([Splash]) --> O[Onboarding]
    O --> L[Log in]
    L <--> R[Registration]
    L --> H[Home Dashboard]
    R --> H

    H --> EX[Explore Issues]
    H --> MAP[Issue Map]
    EX --> CID[Community Issue Details]
    MAP --> CID

    H --> RC[Report Category]
    RC --> UP[Upload Photograph]
    UP --> CL[Confirm Location]
    CL --> RS[Report Submitted]

    RS --> MC[My Complaints]
    H --> MC
    MC --> CD[Complaint Details]

    H --> CF[Community Feed]
    CF --> CID
    H --> N[Notifications]
    N --> CD
    H --> P[Profile]
    P --> ST[Settings]

    AA([Admin Analytics]) <--> AM[Admin Complaint Management]
    AM -. updates status .-> CD
```

---

## 🎨 Design System

A consistent, reusable component library keeps the prototype cohesive and easy to extend.

| Token | Value / Guidance |
|---|---|
| **Primary** | Sky `#38BDF8` → Indigo `#6366F1` gradient |
| **Success** | Green `#34D399` (resolved) |
| **Warning** | Amber `#FBBF24` (in progress) |
| **Alert** | Rose `#FB7185` (urgent / rejected) |
| **Surface** | Slate `#0F172A` and `#1E293B` |
| **Components** | Buttons, inputs, category cards, status chips, map pins, list items, bottom navigation, modals, toasts |
| **Principles** | Clear hierarchy, generous spacing, touch-friendly targets, consistent iconography |

> Update the colour tokens above if your Figma file uses different values.

---

## ♿ Accessibility & UX Principles

- **User-centred design**: flows shaped around what citizens need to do, not around internal processes
- **Intuitive navigation**: a few primary destinations reachable from anywhere
- **Readable contrast**: colour choices checked against WCAG contrast guidance
- **Large touch targets** and clear, plain-language labels
- **Status shown with text and icons**, not colour alone
- **Reusable components and variants** to keep behaviour predictable across screens

---

## 🚀 Live Prototype

| Resource | Link |
|---|---|
| 🎨 Figma Design File | `ADD_YOUR_FIGMA_FILE_LINK` |
| ▶️ Interactive Prototype | `ADD_YOUR_PROTOTYPE_LINK` |

**To explore the prototype:**

1. Open the prototype link in your browser.
2. Press **Present** to enter presentation mode.
3. Click through the screens: splash → onboarding → log in → home → report an issue → track complaints.
4. Visit the profile and settings screens, then the admin analytics and complaint management screens.

---

## 🧰 Tools & Technologies

| Purpose | Tool |
|---|---|
| UI design and prototyping | **Figma** (Auto Layout, Components, Variants, Prototyping) |
| Flow and sitemap diagrams | Mermaid |
| Documentation visuals | Animated SVG |

---

## 📁 Repository Structure

```text
CivicLens/
├── README.md
├── civiclens-banner.svg        # Animated header banner
├── civiclens-flow.svg          # Complaint lifecycle animation
├── civiclens-progress.svg      # Design progress chart
├── civiclens-issues.svg        # Issue category donut chart
└── screenshots/
    ├── 01-splash.png
    ├── 02-onboarding.png
    ├── 03-login.png
    ├── 04-registration.png
    ├── 05-home-dashboard.png
    ├── 06-explore-issues.png
    ├── 07-issue-map.png
    ├── 08-report-category.png
    ├── 09-upload-photograph.png
    ├── 10-confirm-location.png
    ├── 11-report-submitted.png
    ├── 12-my-complaints.png
    ├── 13-complaint-details.png
    ├── 14-community-feed.png
    ├── 15-community-issue-details.png
    ├── 16-notifications.png
    ├── 17-profile.png
    ├── 18-settings.png
    ├── 19-admin-analytics.png
    └── 20-admin-complaint-management.png
```

---

## 🗺️ Roadmap

- [x] Research and user personas
- [x] Information architecture and user flows
- [x] Low-fidelity wireframes
- [x] Design system and reusable components
- [x] High-fidelity screens for the citizen app (18 screens)
- [x] Admin screens: analytics and complaint management
- [x] Complete interactive prototype with all transitions
- [ ] Usability testing and iteration
- [ ] Developer handoff (specs, assets, tokens)
- [ ] Future: working front-end build and backend integration

---

## 🔮 Future Scope

- Forgot password and account recovery flow
- Multilingual interface for wider community reach
- Upvoting and verification of community-reported issues
- Automatic duplicate detection of nearby reports
- Resolution time estimates and service-level tracking
- Integration with municipal systems and ward-level reporting

---

## 🤝 Contributing

Feedback on the design is very welcome. Please open an issue with:

1. The screen or flow you are commenting on
2. What felt confusing or could be improved
3. A suggested alternative, if you have one

---

## 👨‍💻 Author

**Sajarath Atheefa A**

---

## 📄 License

This project is shared for portfolio and educational purposes. Replace this section with your preferred license (for example, MIT or CC BY-NC 4.0).

<div align="center">

**Made with 💙 to make cities more responsive.**

</div>
