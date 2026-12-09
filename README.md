# Developer Website (`adam-mateen.github.io`)

A zero-build, minimalist Swiss editorial developer landing page and privacy policy tailored for a **Google Play Developer** profile.

## Ready to Deploy

All profile links and your support email (`adam.air.support@gmail.com`) are configured in `index.html` and `privacy.html`.

## Deploy to GitHub Pages (Free)

1. Create a **public** repository on GitHub named **`adam-mateen.github.io`** (must match your GitHub username).
2. Push the contents of this `developer-site/` folder to the `main` branch:
   ```powershell
   cd developer-site
   git init
   git add .
   git commit -m "Initial developer site"
   git branch -M main
   git remote add origin https://github.com/adam-mateen/adam-mateen.github.io.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages** and confirm **Source** is set to **Deploy from a branch** (`main` / `/ (root)`).
4. Within 1–2 minutes, your site will be live at:
   - **Developer Website:** `https://adam-mateen.github.io/`
   - **Privacy Policy URL (for Google Play):** `https://adam-mateen.github.io/privacy.html`
