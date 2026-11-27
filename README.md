# RoshiLabX — GitHub Pages website

A responsive, dark-themed personal portfolio and technical knowledge hub for Roshan Wankhede.

## Files

- `index.html` — page content and sections
- `styles.css` — responsive dark theme and layout
- `script.js` — mobile navigation and current year
- `assets/favicon.svg` — site icon

## Publish with GitHub Pages

### 1. Create the repository

Sign in to GitHub as `roshilabx` and create a **public** repository named exactly:

`roshilabx.github.io`

This is a user/organization site repository. The published address will be:

`https://roshilabx.github.io/`

### 2. Upload the website

Upload the contents of this folder to the **root** of that repository. Make sure `index.html` is at the repository root, not inside another nested folder.

You can upload using GitHub's web interface, or use Git:

```bash
cd RoshiLabX-Website
git init
git branch -M main
git add .
git commit -m "Create RoshiLabX portfolio website"
git remote add origin https://github.com/roshilabx/roshilabx.github.io.git
git push -u origin main
```

If GitHub says the remote already contains files, clone that repository first or pull its existing content before pushing.

### 3. Enable GitHub Pages

1. Open `https://github.com/roshilabx/roshilabx.github.io`
2. Go to **Settings → Pages**
3. Under **Build and deployment**, select **Deploy from a branch**
4. Choose branch **main** and folder **/(root)**
5. Save

GitHub Pages will publish the site. The first deployment can take a few minutes. Check the Pages section for the published URL and deployment status.

### 4. Update your content

Edit `index.html` to update your bio, experience, skills, projects and links. Add real project repository URLs as you publish them. Do not list a project as publicly available until its repository or write-up is ready.

Update the LinkedIn and GitHub links in `index.html` if your profile URLs change.

## Before sharing with recruiters

- Verify all experience details and project descriptions.
- Add a professional email address if you want recruiters to contact you directly.
- Link the project cards to real public repositories or technical articles when ready.
- Add a PDF CV link only after placing your final CV PDF in this repository (for example `assets/Roshan-Wankhede-CV.pdf`) and adding a link in the page.
- Test the site on mobile and desktop.

## Custom domain (optional)

You can connect a domain you own later from **Settings → Pages → Custom domain**. Follow GitHub's DNS instructions for your domain registrar. Domain registration is separate from GitHub Pages hosting.

## Notes

This is a static site: no server, database, build system or paid hosting is required. Google Fonts are loaded from Google Fonts; if the visitor cannot reach that service, the site falls back to system fonts.
