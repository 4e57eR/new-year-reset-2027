# New Year Reset Kit 2027 — GitHub Pages Deployment

One-time setup (once):

1. Open browser and go to https://github.com
2. Sign in with your GitHub account
3. Click the **+** top-right → **New repository**
4. Repository name: `new-year-reset-kit-2027` (or any name you prefer)
5. **Public** (required for GitHub Pages)
6. Click **Create repository**

---

Deploy the site:

1. In your new repo, click **Add file** → **Upload files**
2. Drag & drop the entire `site/` folder contents:
   - `index.html`
   - `assets/favicon.svg`
3. Commit directly to **main** branch
4. Go to **Settings** → **Pages** (or **Code and automation** → **Pages** in the new UI)
5. Under **Deploy from a branch**, select:
   - Source: **main**
   - Folder: **/** (root)
6. Click **Save**
7. Wait ~60 seconds, then click the link shown: "Your site is published at https://YOUR_USERNAME.github.io/REPO_NAME/"

---

Post-deployment checklist:

- [ ] Replace `example.com` everywhere with your live GitHub Pages URL in `index.html`
- [ ] Add your actual payment link to the "Get the Kit" button (currently `#buy`)
- [ ] Replace `hello@example.com` with your contact email in the footer
- [ ] Add your real logo to `assets/cover.png` (recommended dimensions: 800×1200px)
- [ ] Verify mobile layout at https://[your-url]/ 

---

No build tools required. The site is pure static HTML/CSS/JS that works directly from GitHub Pages.