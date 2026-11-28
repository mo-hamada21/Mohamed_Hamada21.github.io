# Mohamed Hamada | Portfolio

Personal portfolio website (English + Arabic) for a Data & BI Analyst.
Single-file static site: no build step, no dependencies.

Live site: https://mo-hamada21.github.io/

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole portfolio (styles, scripts and project screenshots are embedded) |
| `og-image.png` | Preview image shown when the link is shared on LinkedIn, WhatsApp, X, etc. |
| `Mohamed_Hamada_CV.pdf` | Used by the "Download CV" button |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages (about 2 minutes)

1. On GitHub, create a **public** repository named exactly `mo-hamada21.github.io`.
2. Upload all files in this folder to the repository root (Add file > Upload files > Commit).
3. Open **Settings > Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then Save.
4. After a minute the site is live at https://mo-hamada21.github.io/

Or with git:

```bash
git clone https://github.com/mo-hamada21/mo-hamada21.github.io.git
cd mo-hamada21.github.io
# copy the files from this folder here, then:
git add . && git commit -m "Add portfolio" && git push
```

## Look and motion

- Animated hero (moving gradient glow, drawing chart line, floating skill chips, tilt-on-hover photo, rotating role title, counting numbers).
- Smooth scroll reveals, a growing timeline line, 3D hover tilt on cards, and a scrolling skills ticker.
- Real logos for Arabian Oud, Cenomi, ShAi, Makan, Google, LinkedIn, GitHub and Kaggle (embedded in `index.html`).
- All motion switches off automatically for visitors who enable "reduce motion" on their device.

## Sharing features

- **Share button** in the header and on every project: copy link, LinkedIn, WhatsApp, X, email, and the phone's native share sheet.
- **QR code** for the portfolio, so it can go on a CV, business card or slide.
- **Direct links to projects**, e.g. `https://mo-hamada21.github.io/#project-makan` (ids: `makan`, `cohort`, `platform`, `journey`, `loyalty`, `majed`).
- **Link previews** with a title, description and image (`og-image.png`) through Open Graph and Twitter card tags.
- **Download CV** and **Save contact** (.vcf) buttons.
- **Live GitHub section** that lists your latest public repositories and appears automatically once the site is online.

## Using a different address

The site assumes the address `https://mo-hamada21.github.io/`. If you use another repository name or a custom domain,
search `index.html` for `mo-hamada21.github.io` and replace it with your address (it appears in the meta tags and in the `SITE` constant).

## Editing content

All text is in the script at the bottom of `index.html` (objects `UI`, `JOBS`, `ORGS`, `SVCS`, `PROJECTS`), each with `en` and `ar` versions.
