# Class Manager 365 – Public Site

Static HTML site (Tailwind via CDN). You can host it anywhere that serves static files.

## Quick publish options

### Netlify (fastest)
1. Unzip the folder.
2. Go to https://app.netlify.com/drop and drag the **unzipped folder** into the page.
3. Netlify gives you a public URL immediately. You can later connect a custom domain.

### GitHub Pages
1. Create a new repo (e.g., `class-manager-365-site`).
2. Upload the files from this folder to the repo root and commit.
3. In **Settings → Pages**, set:
   - *Source*: Deploy from a branch
   - *Branch*: `main` (root)
4. Wait for the green check; your site appears at `https://<username>.github.io/class-manager-365-site/`.

### Vercel
1. Import your GitHub repo in Vercel.
2. Framework preset: **Other**.
3. Output directory: `/` (root). No build command needed.
4. Deploy to get a public URL.

## Custom domain
- Add your domain in your host (Netlify/Vercel) and create the DNS records they provide (`CNAME`).
