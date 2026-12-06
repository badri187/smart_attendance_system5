# Smart AI Attendance System — Campus SaaS

Static, zero-build web application ready for GitHub + Netlify deployment.

## Deploy via GitHub to Netlify

1. Create a new repository on GitHub (or open an existing one).
2. Upload `index.html`, `netlify.toml`, and `README.md` to the root of the repository and commit.
3. Log in to **Netlify** → **Add new site** → **Import an existing project** → **Deploy with GitHub**.
4. Select your repository:
   - **Branch to deploy:** `main`
   - **Build command:** *(leave blank)*
   - **Publish directory:** `.`
5. Click **Deploy site**. Netlify will serve `index.html` over HTTPS so GPS geolocation and camera scanning work on mobile and desktop browsers.
