# CrowRules Dreamscapes

Official Dreamscapes website prototype for CrowRules Entertainment.

## Pages
- `index.html` — cinematic homepage
- `submit.html` — guided, four-step submission form prototype
- `how-it-works.html` — Dream-to-Screen process
- `dreamworld.html` — genre and world exploration
- `productions.html` — production divisions and slate placeholder
- `creators.html` — Dreamer Partnership concept
- `about.html` — mission and vision
- `contact.html` — contact details

## Run locally
Open `index.html` in a browser, or serve the repository with any static web server.

## GitHub Pages
In repository Settings → Pages, select the `dreamscapes-2027` branch and root folder. The site will publish from the branch once Pages is enabled.

## Important launch status
This is a static frontend prototype. The submission wizard stores a demo record in the visitor's browser localStorage only. It does **not** send submissions to CrowRules. No live account system, database, email delivery, file upload, review workflow, or admin portal is connected.

Before accepting real submissions:
1. Connect a secure backend and authenticated reviewer workflow.
2. Add private file storage with access controls.
3. Define retention, privacy, security, and deletion procedures.
4. Have counsel review submission terms and project-specific IP / development agreements.
5. Add a clear confirmation and follow-up process.
6. Test accessibility, mobile behavior, and all page links.

Never put Supabase service-role credentials or other secrets in this static repository.