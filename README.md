# Personal Card & Portfolio Site (Static HTML + CSS)

A beginner-friendly, mobile-first static website designed for **Cloudflare Pages** and shared via anime convention business cards and QR codes.

- **No frameworks**
- **No Node.js / npm / build tools**
- **No JavaScript required** for layout, navigation, or links
- Uses device system fonts so it loads quickly even on crowded convention cell networks

---

## Folder Guide

```text
.
├── index.html      # Mobile "fan business card" & link hub (QR code landing page)
├── portfolio.html  # Work showcase: photography grid + optional music & video placeholders
├── process.html    # AI workflow & "How I Built This" page for employers
├── styles.css      # Shared mobile-first stylesheet (CSS variables, Flexbox, Grid)
├── README.md       # This guide, placeholder list, and privacy checklist
└── assets/         # Put your resized, EXIF-stripped images here
```

---

## How to Preview & Deploy

### Preview Locally
Open `index.html` directly in any web browser (double-click the file). No local server or install step is needed.

### Deploy on Cloudflare Pages
1. Push this folder to a GitHub or GitLab repository (or use Cloudflare Pages Direct Upload).
2. In Cloudflare Pages, leave the **Build command** blank (none needed).
3. Set the **Build output directory** to `/` (the root folder where `index.html` lives).
4. Deploy and test the live URL on your phone before printing QR codes!

---

## Placeholders to Replace

Search for `Your Alias`, `example.com`, and `Placeholder` to find everything quickly.

### `index.html`
- Page `<title>` and `<meta name="description">`
- `Your Alias` (header brand, `<h1>`, and footer copyright)
- `@your-handle`
- One-sentence bio
- Optional avatar `<div class="avatar-placeholder">` (swap for an `<img>` if desired)
- All `https://example.com/...` button URLs and button labels
- Optional: remove or edit the mobile reminder note once finalized

### `portfolio.html`
- Page `<title>`, `Your Alias` header brand, and footer copyright
- Photography cards:
  - `assets/sample-photo.jpg`
  - `assets/sample-photo-2.jpg`
  - `assets/sample-photo-3.jpg`
  - Replace placeholder `alt` descriptions, titles, categories, years, and captions
- Optional **Music** section: replace `assets/sample-track-cover.jpg` and `https://example.com/music/track-1` — or delete the entire `<section>` if unused
- Optional **Video** section: replace `assets/sample-video-thumb.jpg` and `https://example.com/video/clip-1` — or delete the entire `<section>` if unused

### `process.html`
- Page `<title>`, `Your Alias` header brand, and footer copyright
- "What I Decided vs. What AI Drafted" bullet points (replace bracketed notes)
- "Prompts & Iterations Log" dates, goals, and summaries
- "Bugs & Mistakes I Caught" entries
- "Accessibility & Mobile Checks" checkboxes (`[ ]` -> `[x]` after you actually verify each one)

### `styles.css` (Optional)
- Color, spacing, and corner-radius variables inside `:root` at the top of the file

---

## Privacy & Safety Checklist

Run through this list **before** making your repository public, deploying, or printing QR codes:

- [ ] **No home address** anywhere in the site copy, footer, metadata, or PDFs.
- [ ] **No legal name** unless you intentionally want it public (use your handle/alias instead).
- [ ] **No personal phone number** (use a public social link, contact form, or dedicated alias email instead).
- [ ] **No API keys, tokens, passwords, or private links** in any file or commit history.
- [ ] **Strip EXIF / GPS metadata** from every photo before adding it to `assets/` (camera/phone photos often embed exact GPS coordinates, dates, and device IDs).
  - Windows: *Right-click -> Properties -> Details -> Remove Properties and Personal Information*
  - macOS: *ImageOptim* or export without location data
  - CLI: `exiftool -all= your-photo.jpg`
- [ ] **Check photo backgrounds** for private badges, license plates, receipts, QR codes, or home details.
- [ ] **Verify every external link** (`rel="noopener noreferrer"` is already included on external placeholder links).
- [ ] **Test the final QR code** with a real phone before printing business cards.
