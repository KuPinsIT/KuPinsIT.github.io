# Nguyen Thanh Cuong — CV

Online CV: a single static page (`index.html`) with no build step and no external requests.

- Works on desktop and mobile. Default style: dark "terminal" theme.
- Other styles for preview: `?theme=classic`, `?theme=sidebar`, `?theme=editorial`.
- **Download PDF** button (or Ctrl/Cmd+P) prints a clean A4 version.

## Publish with GitHub Pages

1. Create a new public repository on GitHub, e.g. `cv`.
   For the URL `https://<username>.github.io`, name it `<username>.github.io` instead.
2. Push this folder:
   ```bash
   cd cv-site
   git init -b main
   git add .
   git commit -m "Add online CV"
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute the page is live at `https://<username>.github.io/<repo>/`.
