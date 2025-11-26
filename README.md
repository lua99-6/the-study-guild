Gilded — Student Command Center

This is a small static student dashboard (index.html) with Pomodoro, Flashcards, Notes, Tasks, Dates, and Schedule. Below are quick instructions to test locally and publish online.

Quick Local Test

- Open directly in your browser (double-click `index.html`), or from PowerShell run:

```powershell
start 'c:\Users\zweda\Documents\studyhub\index.html'
```

- Serve with Python (recommended for a simple local server):

```powershell
# from the `studyhub` folder
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

Deploy Options

1) GitHub Pages (recommended, free)
- Create a GitHub repository and push this folder (make sure your default branch is `main`).
- I included a GitHub Actions workflow `.github/workflows/pages.yml` that will automatically deploy the repository root to GitHub Pages when you push to `main`.
- After pushing, go to the repository Settings → Pages or the Actions tab to watch the deploy run. Pages site URL will be shown in Settings → Pages.

2) Vercel / Netlify (drag & drop or connect repo)
- Both support static sites. For a quick test you can drag & drop the project root (containing `index.html`) into Netlify's drop zone.
- Or connect your GitHub repo and select the root as the project.

3) Any static host
- Upload the contents of this folder to any static hosting (S3 + CloudFront, DigitalOcean App Platform, Firebase Hosting, etc.).

Automated GitHub Pages Workflow

- File: `.github/workflows/pages.yml` (created in this repo)
- It uploads the repository root as the artifact and uses the official Pages deploy action.

Other improvements you may want next
- Add export/import (JSON) for notes / flashcards
- Add keyboard shortcuts for faster navigation
- Add optional theme toggle (light/dark)
- Add analytics or user auth (requires a backend)

If you want, I can:
- Initialize a git repo here, commit the files, and show the exact commands to push to GitHub.
- Create the GitHub repo for you (I cannot do that without your credentials) — I can provide the commands to run locally.

Commands to initialize and push (PowerShell)

```powershell
cd 'c:\Users\zweda\Documents\studyhub'
# initialize repo and push to your GitHub (replace <your-repo-url>)
git init
git add .
git commit -m "Add Gilded student command center"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

Once pushed, the workflow will deploy to GitHub Pages automatically.

Shortcuts & Import/Export

- Keyboard shortcuts included in the UI:
	- `Ctrl+Shift+P`: Start / Pause Pomodoro
	- `Ctrl+Shift+F`: Focus Flashcard question input
	- `Ctrl+Shift+N`: Focus Notes area
	- `Ctrl+Enter` (when `task-input` focused): Add task

- Export: Use the `Export` buttons in the Flashcards and Notes panels to download JSON files.
- Import: Use the `Import` buttons to load a JSON file containing any of these keys: `notes`, `flashcards`, `tasks`, `dates`, `schedule`, `pomState`. The importer will prompt whether to replace or append where applicable.

- You can now export Tasks and Dates individually from the Resources panel, or export all site data (`tasks`, `dates`, `flashcards`, `notes`, `schedule`, `pomState`) using `Export All`.
- The UI includes a Shortcuts panel (Resources → Shortcuts) and keyboard shortcuts listed there.

Accessibility & ARIA

- Important interactive elements have `aria-label` attributes and visible focus styles for keyboard navigation.

Contact me which publish option you prefer and I will add the small remaining steps (e.g., initialize git and prepare commands).