# Responsive Admin Dashboard

> Admin dashboard template in plain HTML, CSS and JavaScript, with a responsive layout and a light/dark theme switch. No frameworks and no build step.

**Live demo:** [a1exsandro.github.io/template_html_css_js](https://a1exsandro.github.io/template_html_css_js/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

| Light theme | Dark theme |
|---|---|
| ![Dashboard in the light theme](./img/dashboard.png) | ![Dashboard in the dark theme](./img/dashboard_dark.png) |

---

## Features

- **Dashboard layout** with a sidebar menu, summary cards (sales, expenses, income), a recent orders table, recent updates and sales analytics.
- **Light and dark themes** switched at runtime by toggling a class on `<body>`; every color comes from CSS custom properties.
- **Responsive design** with CSS Grid and media queries at 1200 px and 768 px; on small screens the sidebar becomes a menu opened by a button.
- **Vanilla JavaScript** for the theme toggle and the mobile menu.

## Running Locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # http://localhost:8000
```

## Project Structure

```text
index.html, style.css, index.js   # Dashboard (published on GitHub Pages)
img/                              # Screenshots, logo and profile pictures
refactor/                         # Refactored version of the dashboard
responsive/css_grid/              # CSS Grid layout exercise
student/, presence/               # Student list and attendance pages (work in progress)
```
