# VFCD 2026 — Conference Website

Temporary public website for the **Vietnam Festival of Creativity & Design 2026 (VFCD2026)**, built to satisfy the Microsoft CMT (Conference Management Toolkit) site request requirements.

## What This Site Provides

- Conference identity (VFCD 2026 — Living Festival)
- Festival dates (21–27 September 2026, Ho Chi Minh City)
- Four tracks overview
- Call for Expressions of Interest (EOI)
- Submission requirements (with NTRO research statement format)
- Selection criteria
- Important dates (EOI deadline: 30 June 2026)
- Committee placeholder
- Contact information
- **Microsoft CMT acknowledgment text** (plain text, no styling — required for CMT site approval)

## Deploy to GitHub Pages (5 minutes)

### 1. Create a new GitHub repository

Go to https://github.com/new

- Repository name: `vfcd2026` (or any name you prefer)
- Visibility: **Public** (required for free GitHub Pages)
- Do NOT initialise with README/license (we already have one)
- Click **Create repository**

### 2. Push this folder to the repository

In your terminal, from this `vfcd2026-website/` folder:

```bash
git init
git add .
git commit -m "Initial VFCD 2026 conference site for CMT submission"
git branch -M main
git remote add origin https://github.com/<YOUR-USERNAME>/vfcd2026.git
git push -u origin main
```

Replace `<YOUR-USERNAME>` with your actual GitHub username.

### 3. Enable GitHub Pages

In your repository on github.com:

1. Go to **Settings → Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Branch: **main**, folder: **/ (root)**
4. Click **Save**
5. Wait 1–5 minutes for the first deployment

Your site will be live at:
```
https://<YOUR-USERNAME>.github.io/vfcd2026/
```

### 4. Verify before submitting to CMT

Before submitting the CMT site request, open the live URL and verify:

- The page loads correctly
- The CMT acknowledgment text in the footer is visible
- Right-click → **View Page Source** → search for "Microsoft CMT service was used"
- The text appears as a normal paragraph (no bold, italic, or JavaScript-injected content)

### 5. Submit to CMT

In the CMT New Site Request form:

- **URL of conference website**: `https://<YOUR-USERNAME>.github.io/vfcd2026/`
- **URL of page containing acknowledgment**: same URL (acknowledgment is in the footer of the homepage)

## Customisation

To edit content, open `index.html` and modify directly. All styling is inline in the `<style>` tag at the top.

To replace the logo, save your new logo as `assets/vfcd-logo.png` at exactly 200 × 64 pixels.

## Important: Do Not Modify the CMT Acknowledgment

The CMT acknowledgment paragraph in the footer must remain:

- Plain text (no bold, italic, or other styling)
- Static (not injected via JavaScript)
- Visible (not hidden via CSS)
- Verbatim — exact wording specified by Microsoft

If you modify or remove this paragraph, CMT will not approve the conference site.

## Migration Path

This is a temporary site to unblock CMT approval. Once the final conference website (e.g. on `vfcd.events`) is ready, the CMT site can be updated to point to the new URL — as long as the new site also includes the same acknowledgment text.

## Contact

- Patrick Hartono — patrick.hartono@rmit.edu.vn (CMT site administrator)
- Rachel Jahja — rachel.jahja@rmit.edu.vn (Curation enquiries)
