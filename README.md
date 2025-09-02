<div align="center">

# Web Project — Static Website

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](#)
[![Status](https://img.shields.io/badge/Project-Active-success)](#)

</div>

---

### Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Option A: Open directly](#option-a-open-directly)
  - [Option B: Run with a local server](#option-b-run-with-a-local-server)
- [Development Tips](#development-tips)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

---

### Overview
This repository contains a static website built with plain HTML, CSS, and JavaScript. The entry point is `index.html`, which links to additional pages for About, Contact, Login, Signup, Homepage, and an Admin panel. Styles are organized under `css/`, scripts under `js/`, and assets under `images/`.

Use this README to quickly run the site locally, understand the structure, and deploy it (e.g., to GitHub Pages).


### Features
- **Welcome page** with logo and primary navigation
- **Multi-page layout**: About, Contact, Login, Signup, Home, Admin
- **Modular styles** under `css/` per page/section
- **Client-side interactions** in `js/homepage.js`
- **Ready for static hosting** (no backend required)


### Screenshots
If your browser supports images in markdown, examples are shown below:

![Welcome](images/welcome.png)


### Project Structure
```text
.
├── index.html
├── html/
│   ├── about_us.html
│   ├── contacts.html
│   ├── login.html
│   ├── signup.html
│   ├── homepage.html
│   └── admin.html
├── css/
│   ├── style_welcome.css
│   ├── style_homepage.css
│   ├── style_admin.css
│   ├── style.css
│   ├── about_us.css
│   └── contact_us.css
├── js/
│   └── homepage.js
├── images/
└── README.md
```

<details>
<summary>Quick links to pages</summary>

- `index.html` — Welcome page
- `html/about_us.html` — About Us
- `html/contacts.html` — Contact Us
- `html/login.html` — Sign in
- `html/signup.html` — Sign up
- `html/homepage.html` — Homepage
- `html/admin.html` — Admin panel

</details>


### Getting Started

#### Option A: Open directly
1) Clone or download this repository.
2) Double-click `index.html` to open it in your browser.

Note: Some browser security policies restrict certain features when opening files via `file://`. If you see missing assets or console warnings, use a local HTTP server (Option B).

#### Option B: Run with a local server
Pick one of the following methods and open the printed URL in your browser.

- Python 3 (built-in):
  ```bash
  python3 -m http.server 5173
  # Then open http://localhost:5173/
  ```

- Node.js (no install, via npx):
  ```bash
  npx http-server -p 5173 .
  # Then open http://localhost:5173/
  ```

- VS Code Live Server extension:
  - Install the "Live Server" extension
  - Right-click `index.html` → "Open with Live Server"


### Development Tips
- Keep images in `images/` and reference them with relative paths (e.g., `images/welcome.png`).
- Page-specific styles are under `css/`. Update or add new files as the UI grows.
- Client-side interactions can go into `js/homepage.js` or new files under `js/`.
- Navigation links live in `index.html` header; mirror changes across other pages if needed.
- Test responsiveness and basic accessibility (headings hierarchy, alt text on images, color contrast).


### Deployment
This site is static and can be hosted on any static hosting service (GitHub Pages, Netlify, Vercel, etc.).

<details>
<summary>Deploy to GitHub Pages (simple)</summary>

1) Commit and push your code to the `main` branch
2) In your repository settings → Pages → Source: select `Deploy from a branch`
3) Choose `main` and `/ (root)` (or `/docs` if you place files there)
4) Save; Pages will publish a URL after a minute or two

</details>

<details>
<summary>Deploy to Netlify (drag-and-drop)</summary>

1) Create a Netlify account
2) Click "Add new site" → "Deploy manually"
3) Drag-and-drop the repository folder or connect the Git repo

</details>


### Contributing
Contributions are welcome! If you plan significant changes:
- Open an issue describing the proposal
- Fork the repo and create a feature branch
- Submit a PR with a clear description and screenshots if UI changes


### License
No license file has been provided yet. To enable open-source contributions and reuse, consider adding a `LICENSE` file (e.g., MIT, Apache-2.0). Until then, all rights are reserved by the authors.
