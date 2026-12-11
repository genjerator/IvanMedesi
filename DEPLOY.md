# Publishing the Ivan Medeši website (ivanmedesi.com)

A plain static site — just the files in **`public/`** (HTML + images, no build step).
Hosted on **Cloudflare Pages**: Cloudflare serves the folder globally over HTTPS.
No VPS, no tunnel, no server to run.

Pick one of the three ways below. All end at the same place; **A is the quickest.**

## A. Drag & drop (no tooling, ~2 minutes)
1. Go to the Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** →
   **Upload assets**.
2. Project name: `ivanmedesi`.
3. Drag the **`public/`** folder's contents into the upload box → **Deploy**.
4. You get a `*.pages.dev` URL immediately. Add the real domain in step **"Custom
   domain"** below.

To update later: same screen → **Create new deployment** → drop the folder again.

## B. Command line (Wrangler)
Needs Node and a one-time `npx wrangler login` (opens the browser to authorise).
```bash
cd /Users/genjerator/Projects/IvanMedesi
npx wrangler pages deploy public --project-name=ivanmedesi
```
Re-run the same command to publish updates.

## C. Git auto-deploy (push to publish)
1. Push this repo to GitHub:
   ```bash
   cd /Users/genjerator/Projects/IvanMedesi
   git init && git add -A && git commit -m "Ivan Medeši website"
   git branch -M main
   git remote add origin https://github.com/genjerator/IvanMedesi.git
   git push -u origin main
   ```
2. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect
   to Git** → pick `genjerator/IvanMedesi`.
3. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave empty)*
   - **Build output directory:** `public`
4. **Save and Deploy.** Every push to `main` now redeploys automatically — no
   Actions workflow or secrets needed (Cloudflare builds it).

## Custom domain → ivanmedesi.com
After the project exists (any method above):
1. In the Pages project → **Custom domains** → **Set up a custom domain** →
   enter `ivanmedesi.com` (and add `www.ivanmedesi.com` too if you want www).
2. Because the domain is already in your Cloudflare account, Cloudflare adds the
   DNS record and TLS certificate for you. It goes live in a minute or two.

## Notes
- The page loads fonts from Google Fonts, so it needs internet to look exactly
  right (it falls back to system fonts otherwise).
- `README.txt` from the author's original folder is intentionally **not** in
  `public/`, so it isn't served.
- Still-to-do from the author's notes: real Ko-fi link (currently
  `https://ko-fi.com/`), a couple of missing book covers, and the Russian
  translation shop link for *Jedenie*.
