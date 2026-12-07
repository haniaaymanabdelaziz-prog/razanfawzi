# Razan Fawzi Portfolio

A static website: plain HTML with no build step. Everything the page needs is in this folder.

```
index.html             the whole site (styles and scripts are inside)
a/                     brand illustrations (SVG)
w/                     project images (JPG)
favicon.svg            paw icon for browser tabs
favicon-32.png         paw icon fallback for older browsers
apple-touch-icon.png   paw icon for phone home screens
```

The page loads two things from the internet: the Archivo font (Google Fonts) and Lenis smooth scrolling (jsDelivr). Both load automatically on any host.

## Preview on your computer

Double-click `index.html`, or, for the most accurate preview, run a tiny local server from this folder:

```
npx serve .
```

## Option A: GitHub Pages (free)

1. Sign in at github.com and click **New repository**. Name it, for example, `razan-portfolio`, set it to **Public**, and click **Create repository**.
2. On the new repository page, click **uploading an existing file**.
3. Drag in the *contents* of this folder (`index.html`, the `a` and `w` folders, and the favicon files). Don't drag the folder itself: `index.html` must be at the top level of the repository.
4. Click **Commit changes**.
5. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the branch **main** and the folder **/ (root)**, then click **Save**.
6. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/razan-portfolio/`. The address also appears at the top of the Pages settings page.

To update the site later, upload the changed files to the repository again. GitHub Pages republishes automatically.

## Option B: Vercel (free, faster, easy custom domain)

1. Do steps 1–4 of Option A so the files are on GitHub.
2. Sign in at vercel.com using **Continue with GitHub**.
3. Click **Add New… → Project** and **Import** the `razan-portfolio` repository.
4. Set **Framework Preset** to **Other**. Leave the build command empty and the output directory as the root (`./`).
5. Click **Deploy**. The site is live at an address like `razan-portfolio.vercel.app`.

Every change you push to GitHub redeploys automatically.

Without GitHub, you can also run `npx vercel` inside this folder and follow the prompts.

## Using your own domain (optional)

- **Vercel:** Project → **Settings → Domains** → add `razanfawzi.com` (or your domain), then copy the DNS records Vercel shows into your domain registrar's DNS settings.
- **GitHub Pages:** Settings → Pages → **Custom domain**, then add the DNS records that GitHub's guide lists.

## Editing text

All text lives in `index.html`:

- **Project descriptions:** in the `const P=[ ... ]` list near the bottom of the file.
- **Intro, experience, awards and contact details:** in the HTML sections, which you can search for by their visible text.
