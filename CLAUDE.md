# FinTech Association of Uzbekistan — website

Static website of the FinTech Association of Uzbekistan (FAU): the home page and the FIBA 2027 page.
Plain HTML + CSS + a little JavaScript. No build step, no framework. Every push to `main` goes live automatically.

## Structure

```
index.html              Home page (the association)
fiba-2027/index.html    FIBA 2027 forum page
css/site.css            Shared design system (both pages)
css/fiba.css            Styles used only on the FIBA page
assets/brand/           FAU logo (white, for dark backgrounds)
assets/images/          Photos: team portraits, programme photos, network map (SVG)
assets/logos/members/   Member logos (marquee on the home page)
assets/logos/partners/  Partner logos (marquee on the home page)
assets/fonts/           Self-hosted fonts (do not replace with Google Fonts links)
assets/video/           Hero background loop (muted, ~7 s) and its poster frame
```

Home page sections, in order: hero (video background) → members & partners (two swipeable logo rows) → about + chairwoman's message + Asia FinTech Alliance map → FIBA 2027 band → research (market report) → programmes → membership → team → footer.

FIBA page sections: hero (audience photo + "Watch FIBA 2025" YouTube button) → about (The Crossroads, forum and startup track, photos, timeline 2024–2027) → preliminary topics → programme (one day, two tracks) → last year's speakers → FIBA Awards 2027 nominations → sponsorship (packages without prices) → partners of past editions → contact → footer.

## Design rules (keep them)

- **Language:** English only for now. Short, plain sentences. No em dashes (—). No marketing clichés.
- **Colours:** near-black `#0A070B`, light `#F7F5F6`, plum accent `#8E3A9E` / `#5B1F66`, light orchid `#D7A0E6`. Accent gradient `--grad` in `css/site.css`. Never use bright violet/blue: it looks like Uzum, a market player.
- **Rhythm:** sections alternate dark and light. Do not put two dark or two light sections next to each other without a reason.
- **Typography:** `Instrument Sans` for everything. `Instrument Serif` italic only for the two highlighted words in the home hero. `Archivo` wide caps only for the word "FIBA" and programme names (WEFINTECH, WERISE, FINTECH 360).
- **Buttons:** primary = plum (`btn btn-v`) or white on dark (`btn fcta-1`); secondary = outline.
- **Mobile first:** check every change at 390 px width. The hero must fit one phone screen.

## Common edits

| Task | Where |
|---|---|
| FIBA dates | Search `30 March` and `March 30, 2027` in both HTML files |
| FIBA registration | Free for all participants; buttons say "Attend FIBA". Open on Luma: https://luma.com/1g1a4pvl. Linked from the hero, about and contact sections of the FIBA page and the FIBA band on the home page. Approved guests get a Luma QR ticket |
| FIBA programme | `fiba-2027/index.html`, section `id="programme"`, one `<li>` per session |
| FIBA speakers | `fiba-2027/index.html`, section `id="speakers"`; photo 240×240 JPG in `assets/images/speakers/` |
| Sponsorship packages | `fiba-2027/index.html`, section `id="sponsorship"`. Do not publish prices |
| Team member | `index.html`, `<div class="team">`; portrait goes to `assets/images/`, portrait crop 300×388, greyscale is applied by CSS |
| LinkedIn links | `index.html`, `<a class="li" ...>` under each team member |
| Add a member logo | PNG with transparent background into `assets/logos/members/`, then add an `<img>` to BOTH halves of the members marquee (the row is duplicated for the infinite loop) |
| Key numbers | Hero metrics and research findings in `index.html` (source: FAU Uzbekistan Fintech Market Report 2026) |
| Social links | Search `t.me/`, `youtube.com/@FAUzbekistan`, `instagram.com/` — present in the header and footer of both pages |

## Images and video

- Compress before adding: photos max 1600 px wide, JPG quality ~80, ideally under 300 KB.
- Never embed images as base64 inside HTML. Always save a file in `assets/` and link to it.
- The hero video must stay muted, short (under 15 s) and under ~1 MB. No on-screen captions in the footage.

## Do not

- Do not change DNS or email (MX) settings of the domain. The site is hosting only.
- Do not add analytics, cookie banners or third-party scripts without the team's approval.
- Do not invent facts, numbers, partners or speakers. Use only what the association has confirmed.

## Before you commit

1. Open both pages locally (`python3 -m http.server` in this folder) at desktop and 390 px width.
2. Check there are no broken images or links.
3. If you changed a CSS file, bump the `?v=` number on its `<link>` tag in both pages, so visitors' browsers load the new styles.
4. Write a clear commit message, e.g. `FIBA: update speakers`.

## Forms (report download and membership)

- The two forms on the home page (`#m-report`, `#m-member` in `index.html`, logic in `js/forms.js`) send submissions to the association's **WordPress**, which still runs on the same hosting behind this static site.
- Submissions are in **wp-admin → Forminator → Submissions**: report form = "PDF" (id 847), membership = "Контактная форма" (id 829).
- `js/forms.js` first loads the WordPress page `/fau-forms/` (it contains both Forminator forms) to get a fresh security token, then posts to `/wp-admin/admin-ajax.php`. Do not delete that WordPress page or those two forms.
- If sending fails, the report is still shown (never block the download) and the membership form shows the contact email.
- Forms only work on the real domain. On GitHub Pages previews they fall back as described above.
- Never add or change field names without also changing the Forminator form in WordPress.

## Hosting setup (for reference, do not change)

- Repository: `github.com/Nargis1985/fau-website`, branch `main`. Hostinger deploys every push automatically (hPanel → Websites → fintech-association.com → Advanced → GIT).
- Hostinger puts the files into `public_html/site/`. WordPress stays installed in `public_html/` and keeps working (wp-admin, Forminator, old pages such as `/fiba-2026/`, files in `/wp-content/uploads/`).
- `public_html/.htaccess` belongs to WordPress and is **not** in this repo. At its top there is a block `# BEGIN FAU static site … # END FAU static site` that serves files from `/site` at the root, so `fintech-association.com/` shows this site. Deleting that block brings the old WordPress home page back. Never commit an `.htaccess` file.
