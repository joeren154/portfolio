# Joeren — Personal Portfolio

A responsive, accessible personal portfolio built with semantic HTML5, custom CSS, and vanilla JavaScript.

## Live Demo

Deploy this repository with GitHub Pages, then replace this section with the live URL.

## Features

- Responsive desktop, tablet, and mobile layouts
- Mobile navigation menu
- Light and dark themes with saved preference
- Smooth in-page navigation
- Filterable featured projects
- Semantic HTML5 structure
- Accessible labels and keyboard-friendly controls

## Project Structure

```text
.
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    ├── profile.svg
    └── project-*.svg
```

## Run Locally

No build tools or dependencies are required.

1. Clone the repository.
2. Open `index.html` in a browser, or start a local server:
   ```bash
   python -m http.server 8000
   ```
3. Visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a public repository named `portfolio` or `<username>.github.io`.
2. Initialize and push the project:
   ```bash
   git init
   git add .
   git commit -m "feat: initial portfolio build"
   git branch -M main
   git remote add origin <repository-url>
   git push -u origin main
   ```
3. In repository **Settings → Pages**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.

## Customization

Before publishing, replace the example social URLs, email address, project links, profile information, and project descriptions with your own details.

### Project card images

Put each screenshot in `assets/` and update that card's `<img>` in `index.html`. For example:

```html
<img class="project-screenshot" src="assets/my-project.png" alt="Screenshot of my project">
```

Use a descriptive `alt` value and keep the path relative to `index.html`. The screenshot is cropped to fill its card; use a landscape image for best results.
