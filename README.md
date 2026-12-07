# Landing page

A static site for GitHub Pages: `index.html` + `style.css` + `network.js`. No build step.

## Deploy

1. On GitHub, click **New repository**.
   - For a personal site at `https://<username>.github.io`, name it exactly `<username>.github.io`.
   - Any other name works too; the site will live at `https://<username>.github.io/<repo-name>/`.
   - Set it to **Public**.
2. Click **uploading an existing file**, drag in `index.html`, `style.css` and `network.js`, then **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.
4. Wait a minute or two. The URL appears at the top of the Pages settings.

## Customize

- Replace "Your Name", the tagline, the About text, and the three project cards in `index.html`.
- Update the email, GitHub, and LinkedIn links in the Contact section.
- Change colors in the `:root` block at the top of `style.css`. Node count, link distance and dot colors are at the top of `network.js`.
- The page switches to dark mode automatically based on the visitor's system setting.

## Optional: custom domain

Settings → Pages → Custom domain, then add a CNAME record at your DNS provider pointing to `<username>.github.io`.
