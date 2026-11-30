# Andrei Nicolae — Personal Portfolio

A responsive, multi-page personal portfolio website built with plain HTML, CSS and JavaScript.

## Run locally
1. Extract the ZIP archive.
2. Open `index.html` in a modern browser.

For a local development server (optional), open a terminal in this folder and run:
```bash
python -m http.server 8000
```
Then visit http://localhost:8000.

## Pages
- `index.html` — Home
- `about.html` — About and career journey
- `skills.html` — Technical skills
- `projects.html` — Cyna infrastructure study project and Assetto Corsa video series
- `cv.html` — CV summary and PDF download
- `contact.html` — Contact links

## Before publishing
- Replace `YOUR.EMAIL@example.com` in `contact.html`.
- Add your LinkedIn profile URL in `contact.html`.
- Add your real CV PDF at `assets/Andrei-Nicolae-CV.pdf` (use that exact filename, or update the link in `cv.html`).
- Complete employer names, dates, school details and any missing project information.
- Review the skills and project descriptions to ensure they accurately reflect your experience.
- Consider adding screenshots, diagrams and links to project repositories/videos.

The language toggle switches between English and French. The selected language is remembered in the browser's local storage.
The site uses Google Fonts when internet access is available; fallback fonts are included.


## Open and edit in Visual Studio Code

1. Extract the archive.
2. In VS Code, choose **File → Open Folder...** and select `andrei-portfolio`.
3. If prompted, install the recommended extensions:
   - **Prettier - Code formatter** — consistent HTML, CSS and JavaScript formatting.
   - **Live Server** — preview the website and automatically refresh the browser.
4. Open `index.html`, then right-click and choose **Open with Live Server**.
5. Edit files and save; formatting runs automatically.

### Project structure

```text
andrei-portfolio/
├── .vscode/
│   ├── extensions.json
│   └── settings.json
├── assets/
│   ├── app.js
│   ├── style.css
│   └── Andrei-Nicolae-CV.pdf   (add your own CV here)
├── about.html
├── contact.html
├── cv.html
├── index.html
├── projects.html
├── skills.html
├── .editorconfig
├── .prettierignore
├── .prettierrc.json
└── README.md
```

The project intentionally has no build step, package manager or framework requirement.


## Formatting the code

The existing HTML, CSS and JavaScript files have been laid out for easier reading.
For consistent formatting as you continue editing, install the recommended **Prettier**
extension in VS Code. Then use **Format Document** (`Shift+Alt+F` on Windows) or save
a file with format-on-save enabled. You can also run Prettier from the project folder:

```bash
npx prettier --write "**/*.{html,css,js,json,md}"
```
