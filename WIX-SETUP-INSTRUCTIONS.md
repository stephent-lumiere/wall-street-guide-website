# Wall Street Guide — Wix Embed Setup Instructions

## What This Is

The file `wix-embed-homepage.html` is a self-contained, single-file version of the Wall Street Guide landing page. It includes all HTML, CSS, and JavaScript inline — no external files needed. You paste it into a Wix HTML embed block, and it renders the full page inside your Wix site.

## How to Add It to Wix

### Step 1: Copy the Code
1. Open `wix-embed-homepage.html` in VS Code (or any text editor)
2. Select all the code: `Cmd+A`
3. Copy it: `Cmd+C`

### Step 2: Add an HTML Embed Block in Wix
1. Log into your Wix site editor
2. Click the **+** (Add Elements) button on the left toolbar
3. Scroll down and click **Embed Code**
4. Select **Embed HTML**
5. A gray embed block will appear on your page — drag it to where you want the landing page

### Step 3: Paste the Code
1. Click the embed block to select it
2. Click **Enter Code**
3. Make sure the **Code** tab is selected (not URL)
4. Delete any placeholder text in the code box
5. Paste your code: `Cmd+V`
6. Click **Update**

### Step 4: Resize the Embed
1. Drag the embed block to be **full-width** on the page
2. Set the height tall enough to fit the full landing page (start with ~5000px and adjust)
3. Use **Preview** to scroll through and confirm everything looks right
4. Adjust height as needed — the embed won't auto-resize, so you need enough height to show all sections

## How to Make Updates

1. Edit `wix-embed-homepage.html` locally (in VS Code or via Claude Code)
2. Use Live Server in VS Code to preview changes in your browser
3. Once happy, repeat the copy-paste process above (Steps 1-3) — paste the updated code into the same Wix embed block
4. Click **Update** and preview your site

## Important Notes

- **Images** are hosted on Wix's CDN (static.wixstatic.com). If you need to swap an image, upload the new one to Wix Media Manager, copy its URL, and replace the corresponding `src` attribute in the HTML.
- **Calendly links** point to `https://calendly.com/luke-taylor-youngfounderslab/wsg-career-strategy-call`. Update this URL in the HTML if the booking link changes (it appears in multiple places: nav, hero, guarantee section, CTA, and footer).
- **No external files needed** — all CSS and JS are inline in the single HTML file.
- **Mobile**: The page is responsive, but the Wix embed height is fixed. You may need to adjust the embed height separately for mobile in the Wix editor.

## File Overview

| File | Purpose |
|------|---------|
| `wix-embed-homepage.html` | **Homepage** — paste into Wix homepage embed |
| `wix-embed-scholarship.html` | **Scholarship page** — paste into Wix scholarship page embed |
| `index.html` | Original standalone website (reference only) |
| `styles.css` | Original external stylesheet (reference only) |
| `script.js` | Original external JS (reference only) |
