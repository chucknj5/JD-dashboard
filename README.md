# JD Dashboard — Netlify Deploy

This folder is a complete, ready-to-deploy package for the JD Dashboard.

## What's in here
- `index.html` — the dashboard itself (calls the Netlify Function below instead of SmartSuite directly, so it works around browser CORS blocks)
- `netlify.toml` — tells Netlify where to find the serverless function
- `netlify/functions/smartsuite-proxy.mjs` — a small server-side proxy that forwards requests to SmartSuite's API (server-to-server calls aren't subject to CORS)

## Deploy via GitHub + Netlify (recommended)

1. **Create a GitHub repo**
   - Go to github.com → New repository (e.g. `jd-dashboard`)
   - Public or Private, either works

2. **Upload these files, preserving the folder structure**
   - Easiest: use `git` locally —
     ```bash
     cd jd_netlify_deploy
     git init
     git add .
     git commit -m "Initial JD dashboard"
     git branch -M main
     git remote add origin https://github.com/YOUR_USERNAME/jd-dashboard.git
     git push -u origin main
     ```
   - Or use GitHub's web uploader — but make sure `netlify/functions/smartsuite-proxy.mjs` ends up at exactly that path (create the file with that full path typed into GitHub's "Create new file" box so the folders get created correctly).

3. **Connect Netlify to the repo**
   - Go to app.netlify.com → **Add new site → Import an existing project**
   - Choose GitHub, authorize, select your repo
   - Leave build settings as default (Netlify auto-detects `netlify.toml`)
   - Click **Deploy site**

4. **Test it**
   - Open the live URL Netlify gives you
   - Click **Sync** — it should now pull data successfully through the proxy function instead of hitting a CORS wall

## Notes
- **Setup:** in Netlify > Project configuration > Environment variables, set `SMARTSUITE_TOKEN` (the SmartSuite key) and `SITE_PASSWORD` (the login password), then redeploy. Never put the key in these files.
- The site asks for a password before any page loads (`netlify/edge-functions/site-password.js`). Any username works.
- Only the SmartSuite tables listed in `smartsuite-proxy.mjs` can be read. Add a table ID there if a dashboard needs a new one.
- If you ever want to run this locally instead (double-click the HTML file, no Netlify), you'd need to swap `smartsuiteFetch()` back to calling `app.smartsuite.com` directly — the proxy URL only works once deployed on Netlify.
