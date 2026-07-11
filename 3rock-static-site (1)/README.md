# 3 Rock Oak Group Ltd — Static Website Package

## What's in this folder
```
site/
├── index.html          Home
├── approach.html       Approach
├── services.html       Services
├── join.html           Join Our Team
├── contact.html        Contact
├── values.html         Our Values
├── portal/index.html   Staff Portal (internal, blocked from Google)
├── robots.txt
├── sitemap.xml
└── assets/
    ├── css/style.css   ← all styling lives here (one file, shared by every page)
    ├── img/            ← all photos + logo
    └── video/          ← all background videos
```

---

# ⭐ MASTER GUIDE: Adding Every Video & Image (step by step)

This section is the complete, up-to-date list — ignore older/scattered mentions further down this file if they conflict with this.

## Step 1 — Get your files ready

**Videos:** Keep each one under ~8–10MB if possible. Large background videos are the #1 cause of a slow-loading site. Free tool **HandBrake** (handbrake.fr) compresses video with barely noticeable quality loss — export as MP4, H.264.

**Photos:** Any normal JPG/PNG works. You don't need to match my placeholder dimensions exactly (see note at the bottom) — just get reasonably close to the aspect ratio (landscape vs. portrait) shown in the placeholder.

## Step 2 — Rename your file to match exactly

Every slot below needs your file renamed to the **exact filename** listed (lowercase, matching spelling). This is the step people usually get wrong — `Hero Background.mp4` will not work; it must be `hero-background.mp4`.

## Step 3 — Drop it in the matching folder

- All videos go in: `assets/video/`
- All photos go in: `assets/img/`
- Just drag the renamed file in — it replaces nothing automatically, so make sure the filename matches exactly and overwrite if prompted.

## Step 4 — The complete slot list

### 🎥 Videos (10 total) — `assets/video/`
| Filename | Where it appears |
|---|---|
| `hero-background.mp4` | Homepage hero |
| `approach-background.mp4` | Approach page hero |
| `services-background.mp4` | Services page hero |
| `join-background.mp4` | Join Our Team hero |
| `contact-background.mp4` | Contact page hero |
| `values-background.mp4` | Our Values page hero |
| `precision-background.mp4` | Homepage "Precision At Every Stage" |
| `facilities-section.mp4` | Services page "Facilities Management" spotlight |
| `cta-background.mp4` | Services page "Get In Touch" banner |

### 🖼️ Photos — `assets/img/`
| Filename | Where it appears | Ideal size (portrait/landscape) |
|---|---|---|
| `mission-photo.jpg` | Homepage "From Every Challenge" section | Portrait, 844×1024 |
| `ethical-standards-photo.jpg` | Approach page, Ethical Standards | Landscape, 700×500 |
| `construction-main.jpg` | Services page, Construction spotlight (main photo) | Landscape, 700×460 |
| `construction-thumb1.jpg` | Services page, Construction spotlight (small photo 1) | 340×240 |
| `construction-thumb2.jpg` | Services page, Construction spotlight (small photo 2) | 340×240 |
| `procurement-main.jpg` | Services page, Procurement spotlight (main photo) | Landscape, 700×300 |
| `procurement-thumb.jpg` | Services page, Procurement spotlight (second photo) | Landscape, 700×300 |
| `facilities-thumb1.jpg` | Services page, Facilities spotlight (small photo 1) | 340×240 |
| `facilities-thumb2.jpg` | Services page, Facilities spotlight (small photo 2) | 340×240 |

**Don't touch these** (system files, not content photos): `logo.png`, `logo-white.png`, `hero-poster.jpg`, `og-image.jpg` — these are your logo and auto-generated fallback/share images, not slots for your own photos.

## Step 5 — Test before uploading anywhere

1. Double-click `index.html` (or any page) to open it in your browser
2. Confirm the video plays and photos show up correctly
3. Repeat for each page you edited

## Step 6 — Upload to Hostinger

1. **hPanel → File Manager** (or FTP)
2. Navigate to `public_html`
3. Upload the changed files into the **same folder structure** — e.g. a new `hero-background.mp4` goes into `public_html/assets/video/`, replacing/sitting alongside the others
4. You do **not** need to re-upload the whole site for a media swap — just the specific file(s) you changed, as long as the filename and folder match exactly

---


## 1. Add your real background videos

The site now has **video backgrounds on every page's hero**, matching your original site. Each page references its own file — right now these are empty placeholders that fall back to a navy poster image:

| Page | File to add |
|---|---|
| Home | `assets/video/hero-background.mp4` |
| Approach | `assets/video/approach-background.mp4` |
| Services | `assets/video/services-background.mp4` |
| Join Our Team | `assets/video/join-background.mp4` |
| Contact | `assets/video/contact-background.mp4` |

**Tip:** on your original site, Join Our Team and Contact appeared to use the *same* background photo/video (the two people in hardhats). If that's still the case, you can use the identical file for both `join-background.mp4` and `contact-background.mp4` — just upload it twice under each name (or ask me to make Join and Contact share a single file to save you a step).

**To get your existing videos off your live WordPress site:**
1. Log into your WordPress admin → **Media Library**
2. Find the background video/image for each page (search "video" or check each page's Elementor hero section settings)
3. Click it → copy the **file URL** → paste that URL into your browser to download it
4. Rename each downloaded file to match the table above
5. Drop them into `assets/video/` in this package

**One thing to check first:** if any of these pages actually use a **static image** on your live site rather than a looping video (some page builders use images for secondary pages and reserve video just for the homepage), a `.mp4` file won't work there. Let me know which pages are actually video vs. image and I'll adjust that page's code accordingly — it's a quick change.

**A few practical notes:**
- Keep the file under ~8–10MB if possible — background videos are a common cause of slow-loading homepages. If your current video is large, tools like **HandBrake** (free) can compress it without much visible quality loss.
- The video is set to autoplay, loop, and mute automatically (required by browsers for autoplay to work at all) — this matches how your current site behaves.
- If you ever remove the video file, the site won't break — it'll just show the navy poster image behind the text instead.

## 2. How to edit this site going forward (no Elementor)

This is the honest tradeoff of moving off WordPress: you lose the visual drag-and-drop editor. Here's how to handle common edits:

### Text changes (headlines, paragraphs, phone numbers, etc.)
Every page is a plain `.html` file you can open in **any text editor** (Notepad, TextEdit, or ideally a free code editor like **VS Code**). Text is human-readable — e.g., to change the homepage headline, open `index.html`, find:
```html
<h1 class="hero-h">Innovative Designs,<br>Exceptional Builds,<br><em>Unmatched Results.</em></h1>
```
...and edit the words directly, then save.

### Style changes (colors, spacing, fonts)
Everything visual lives in **one file**: `assets/css/style.css`. Colors are defined once at the top as variables (e.g., `--rust: #D62829;`) — change a color there and it updates everywhere on every page automatically.

### Workflow to preview changes before publishing
1. Edit the `.html` or `.css` file locally
2. Double-click the `.html` file to open it in your browser and preview the change
3. Once happy, upload the changed file(s) to Hostinger (see below)

### Realistic options for who does this
- **If you're comfortable with basic HTML**, this is very manageable — you're mostly just editing sentences inside tags.
- **If you're not**, you have three practical paths:
  1. Keep me (Claude) as your editor — describe the change you want in plain English in a new conversation, attach the current file, and I can make the edit and hand back the updated file for you to upload.
  2. Hire a freelancer for occasional updates — since it's plain HTML/CSS, this is cheap and fast for any web developer (no WordPress/Elementor expertise required).
  3. If frequent self-service editing by non-technical staff matters more than site speed/simplicity, staying on WordPress/Elementor may honestly suit you better long-term — worth weighing against the performance/simplicity benefits of static HTML.

## 3. Deploying to Hostinger

1. Log into **hPanel → File Manager** (or use FTP with FileZilla)
2. Navigate to `public_html` (or a subfolder if you want to test alongside the existing WordPress site first, e.g. `public_html/new-site`)
3. Upload everything **inside** the `site/` folder (not the `site` folder itself — its contents should sit directly in `public_html`)
4. Visit your domain to confirm it loads
5. **Important:** if you're replacing WordPress entirely, back up your current WordPress site first (Hostinger has a one-click backup/export in hPanel) in case you want to revert.

## 4. Before going live — checklist
- [ ] Add your real `hero-background.mp4`
- [ ] Replace the placeholder project images on the Featured Projects section (homepage) and Services page with real photos
- [ ] Double check all phone numbers/email/contact info are correct
- [ ] Test the site on mobile — this package is built for desktop-width screens; ask me if you'd like a responsive/mobile version added before launch
- [ ] Forms (Contact, Join Our Team) currently only show fields visually — they aren't wired to actually send data yet. Ask me about connecting them to Hostinger email or a form service (e.g., Formspree) before launch.

## One more image slot (not video)

The "From Every Challenge" section on the homepage has a photo placeholder too — `assets/img/mission-photo.jpg` (portrait orientation, 844×1024). Swap in your real project photo there the same way (rename + drop in the same-named slot, or update the `src` in `index.html` if you'd rather keep your own filename).

## Stat numbers on the homepage ("Precision At Every Stage")

The four stat numbers now **count up automatically** when scrolled into view (matching your original site) instead of sitting static. Current placeholder targets:
- Years of Experience: **9** (placeholder — your live site currently shows a broken "0+" here, so tell me the real number and I'll update it)
- Customer Satisfaction: **95%** (matches your live site)
- Certified Workforce: **90%** (matches your live site)
- Projects Completed: **3** (matches what's currently showing on your live site)

To change any of these, open `index.html`, search for `data-count="9"` (or the relevant number) and update it — the counter will automatically animate to whatever number you set.

## The "Our Values & Commitment" button

This now has the fill-sweep animation you asked for, and links to `values.html` — a page that doesn't exist yet. Right now clicking it will show a broken link after the animation finishes. Let me know when you're ready to build that page and I'll wire it up properly.

## Two more video slots (Approach page)

- `assets/video/sustainability-background.mp4` — the full green "Pioneering A More Sustainable Future" section background

Falls back to the placeholder image until you add the real file, same as every other video slot on the site.

Note: the Safety section uses a static photo (`assets/img/safety-photo.jpg`), not video — swap that image directly when you have the real photo.

## Services page — new media slots

**Videos** (fall back to poster/placeholder until added):
- `assets/video/services-background.mp4` — hero
- `assets/video/facilities-section.mp4` — the Facilities & Cleaning spotlight's main visual
- `assets/video/cta-background.mp4` — background behind "Get In Touch With Our Experts"

**Photos** (replace these placeholder JPGs directly):
- `assets/img/construction-main.jpg`, `construction-thumb1.jpg`, `construction-thumb2.jpg` — Construction spotlight
- `assets/img/procurement-main.jpg`, `procurement-thumb.jpg` — Procurement & Supply spotlight
- `assets/img/facilities-thumb1.jpg`, `facilities-thumb2.jpg` — Facilities spotlight (sit below the video)

## Portfolio filter buttons

Each project card in the "Our Portfolio" section has a `data-category` attribute (`construction`, `industrial`, or `facilities`). To add a new project, copy an existing `.proj-card` block and set its category to match one of the filter buttons — no JS changes needed.

## Our Values page (new)

Linked from the homepage's "Our Values & Commitment" button. Has its own hero video slot:
- `assets/video/values-background.mp4`

I cleaned up one thing from your original page: "Our Values" and "Our Action" each appeared **twice** on your live site (once as a paragraph, once as a bullet list) — looked like leftover duplicate content from editing. I merged each into a single section that keeps both the paragraph and the bullets, rather than repeating the heading twice.

## SEO — what's done and what you still need to do

**Already built into every page:**
- Unique title and meta description per page
- Open Graph + Twitter Card tags (controls how links look when shared on WhatsApp, Facebook, LinkedIn, X)
- Canonical URLs
- `robots.txt` and `sitemap.xml` (both at the root)
- Organization structured data (JSON-LD) on the homepage — helps Google show your logo/info in a knowledge panel

**Steps you still need to take once the site is live:**
1. Go to **Google Search Console** (search.google.com/search-console) — free, sign in with any Google account
2. Add your property (domain), verify ownership (Google gives you a TXT record to add in Hostinger's DNS, or an HTML file to upload)
3. Submit your sitemap: `https://3rockbuilderslimited.com/sitemap.xml`
4. Do the same on **Bing Webmaster Tools** (bing.com/webmasters) — covers Bing and Yahoo search too
5. Indexing isn't instant — expect anywhere from a few days to a few weeks before pages start appearing in search results

**One thing worth deciding:** all the SEO tags currently point to `3rockbuilderslimited.com`. If you register a domain matching your actual brand name (`3rockoakgroup.com` or similar — see our earlier conversation about this mismatch), update the `DOMAIN` variable in `build_site_package.py` and rebuild, rather than launching SEO on a domain you might change later.

## Staff Portal — now part of the site

Your internal management app now lives at `portal/index.html` inside this package — same folder structure as everything else. Once uploaded, it'll be reachable at:

`https://3rockbuilderslimited.com/portal/`

instead of a separate GitHub link. A small "Staff Portal" link now sits in the footer of every page (next to the copyright line) so your team has one place to find it — deliberately understated since it's internal, not a public feature.

**Nothing about how the app works changed** — it still talks to the same Supabase project, same data, same everything. This was purely a relocation, not a rebuild.

**Important — Search engines:** Even though the portal link is discreet, its URL is technically public once live (anyone with the link can reach the login screen, though they still need real credentials to get in). If you want to be extra safe, add this to `robots.txt` so search engines don't index or list it:
```
Disallow: /portal/
```
I can add this for you — just confirm you want it.

## Next step: real per-user logins

Right now the portal uses one shared password per role (Director/Manager/Supervisor), not individual accounts. Since you're keeping Supabase as the backend, this is very achievable — Supabase has built-in per-user authentication. When you're ready, I can:
1. Set up a real user account for each staff member (their own email + password)
2. Replace the current role+shared-password screen with real sign-in
3. Keep the role-based permissions you already have, just tied to real accounts instead of a shared password

Say the word whenever you want to tackle this.

## Featured Projects (Homepage) & Portfolio (Services page)

These used to be decorative placeholder graphics, not real image slots — now fixed. Real photos, and how to edit each:

### Featured Projects (homepage) — 4 cards, images + captions
| Filename | Card |
|---|---|
| `project-residential.jpg` | Ridgeview Residential Complex |
| `project-commercial.jpg` | Harbour View Office Tower |
| `project-industrial.jpg` | Tema Logistics Facility |
| `project-facilities.jpg` | Marina Towers Facade Care |

**To edit the project name or location:** open `index.html`, find the `<div class="proj-meta">` block for that card, and edit the text directly:
```html
<div class="proj-tag">Residential</div>          ← category label
<h4>Ridgeview Residential Complex</h4>            ← project name
<div class="loc">East Legon, Accra</div>          ← location — edit this
```

### Portfolio (Services page) — 4 cards, images only (no captions, by your request)
| Filename | Card |
|---|---|
| `portfolio-1.jpg` | Construction (filter: Construction) |
| `portfolio-2.jpg` | Construction (filter: Construction) |
| `portfolio-3.jpg` | Industrial (filter: Industrial) |
| `portfolio-4.jpg` | Facilities (filter: Facilities) |

**To add more portfolio images or change categories:** open `services.html`, find `id="portfolioGrid"`, copy an existing `.proj-card` block, give it a new image filename and set `data-category` to `construction`, `industrial`, or `facilities` to match the filter buttons.

Both sets use the same drop-in method as everything else: rename your photo to match the filename exactly, put it in `assets/img/`, done — recommended landscape aspect ratio, roughly 500×230 for Featured Projects and 500×320 for Portfolio.

## Domain updated

Everything now points to `3rockoakgroupltd.com` (was `3rockbuilderslimited.com`) — SEO tags, sitemap, robots.txt, JSON-LD schema, and your email (`info@3rockoakgroupltd.com`). All phone numbers and the email are also real clickable `tel:`/`mailto:` links now instead of placeholder `#` links.

URLs stay as `.html` (e.g. `3rockoakgroupltd.com/services.html`) — we tried clean URLs without the extension, but that requires server-side rewriting that only works once live on Hostinger, breaking local double-click testing. Kept the simpler `.html` structure so testing on your computer always works the same as testing live.
