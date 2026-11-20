# RYNZO | Rezowan Hamim — Personal Portfolio

A static personal portfolio website (plain HTML, CSS and JavaScript).
No build step, no dependencies, no `package.json` needed.

## Project structure

```
rynzo-portfolio/
├── index.html        The whole website (HTML, CSS, JS)
├── assets/
│   └── rynzo-logo.png   Your RYNZO logo (used in the hero and footer)
├── vercel.json       Vercel settings (caching + security headers)
├── robots.txt        Search engine rules
├── .gitignore
└── README.md
```

Fonts (Space Grotesk and Inter) load from Google Fonts, so the site needs
an internet connection to show them. If a visitor is offline, the site falls
back to the system font.

## Preview locally

Just double-click `index.html`, or run a tiny local server:

```
npx serve .
```

## Deploy: GitHub + Vercel

### 1. Put the project on GitHub
1. Go to https://github.com/new and create a repository (e.g. `rynzo-portfolio`). Leave it empty.
2. Unzip this download. On the new repo page click **uploading an existing file**.
3. Drag in the **contents** of the unzipped folder (`index.html`, `assets`, `vercel.json`, `robots.txt`, `.gitignore`, `README.md`) so `index.html` sits at the top level of the repo.
4. Click **Commit changes**.

(Prefer the terminal? Inside the unzipped folder run:)
```
git init
git add .
git commit -m "Initial commit: RYNZO portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/rynzo-portfolio.git
git push -u origin main
```

### 2. Deploy on Vercel
1. Sign in at https://vercel.com with your GitHub account.
2. Click **Add New → Project** and import your `rynzo-portfolio` repository.
3. Settings:
   - **Framework Preset:** Other
   - **Build Command:** leave empty
   - **Output Directory:** leave empty (the repo root)
   - **Install Command:** leave empty
4. Click **Deploy**. You get a live link like `rynzo-portfolio.vercel.app` in about a minute.

### 3. Custom domain (optional)
Vercel project → **Settings → Domains** → add your domain and follow the DNS steps.

### Updating the site
Edit `index.html` (or replace files in `assets/`), commit to GitHub, and Vercel redeploys automatically.

## Things to update later
- **Projects:** the six gallery tiles and their detail pages hold placeholder text. Search `index.html` for `This is a placeholder overview`, `tools=[` and the `.bento` block to add your real images and descriptions.
- **Contact form:** it opens the visitor's email app (mailto) addressed to the email in the code. There is no server involved.
- **Logo:** the current logo image reads "REZ". Replace `assets/rynzo-logo.png` with an updated file (keep the same name) to change it everywhere.
