# Subhajit Chakraborty — Portfolio (static site)

Plain **HTML + CSS + Bootstrap 5**. No build step, no backend, no jQuery.
A small `js/main.js` (vanilla JavaScript) handles the theme toggle, filters, FAQ labels and the contact form.

## Preview locally
Open `index.html` in a browser (or run `npx serve .` / `python -m http.server`).

## Publish on GitHub Pages
1. Create a GitHub repository and push this folder's contents to the `main` branch (files at the repository root).
2. Repository → **Settings → Pages** → *Build and deployment* → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
3. After a minute the site is live at `https://<username>.github.io/<repository>/`.

All links are relative, so it works both on a user site and on a project site. `404.html` is shown automatically for unknown addresses.

## Edit content
Edit the `.html` files directly (text, links, images). Images live in `assets/images/`; styles in `css/style.css`.
The contact and newsletter forms open the visitor's e-mail app (address set in the `notify-email` meta tag and the footer).

## Files
```
index.html about.html projects.html research.html writing.html article.html
teaching.html training.html contact.html resume.html 404.html
project-*.html     case studies
css/style.css      styles          js/main.js, js/theme.js   behaviour
assets/            Bootstrap, images, favicon
```
