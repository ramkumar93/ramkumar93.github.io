# ramkumar93.github.io

GitHub Pages user site backing the custom domain **`ram.is-a.dev`**.

Because `ram.is-a.dev` is attached to this user site repo, project repositories with GitHub Pages enabled are automatically served under subpaths:

- `https://ram.is-a.dev/` → this repo (redirects to `/portfolio/`)
- `https://ram.is-a.dev/portfolio/` → `ramkumar93/portfolio`

## Setup Checklist

1. Create a new **public** GitHub repository named `ramkumar93/ramkumar93.github.io`.
2. Push this directory to its `main` branch:
   ```bash
   git init -b main
   git add .
   git commit -m "Initialize user Pages site for ram.is-a.dev"
   git remote add origin https://github.com/ramkumar93/ramkumar93.github.io.git
   git push -u origin main
   ```
3. In **`ramkumar93/portfolio`**:
   - Go to **Settings → Pages**, remove the custom domain (`ram.is-a.dev`), and save.
   - Delete `CNAME` from the `gh-pages` branch (or trigger a re-run of `Deploy to GitHub Pages`, since `public/CNAME` does not exist on `main`).
4. In **`ramkumar93/ramkumar93.github.io`**:
   - Go to **Settings → Pages**, set **Source** to **Deploy from a branch** → `main` / `/ (root)`.
   - Set **Custom domain** to `ram.is-a.dev` (Wait for DNS check and enable **Enforce HTTPS**).
5. `is-a-dev/register/domains/ram.json` already points `CNAME` to `ramkumar93.github.io` — no change needed.
