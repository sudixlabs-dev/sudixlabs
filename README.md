# SudixLabs Website

A responsive, static multi-page website for SudixLabs.

## Pages
- `index.html` — Home
- `services.html` — Services overview
- `catalogue-management.html` — Product Catalogue Management / CatalogueDesk
- `website-development.html` — Website Development
- `website-maintenance.html` — Website Maintenance
- `video-editing.html` — Video Editing
- `creative-design.html` — Creative Design
- `document-services.html` — Digital Document Services
- `portfolio.html` — Illustrative sample concepts
- `about.html` — About SudixLabs
- `contact.html` — Enquiry form
- `faq.html` — FAQs

## Before publishing
1. Open `assets/site.js` and replace `YOUR_BUSINESS_EMAIL_HERE` with the email address where you want enquiries to go.
2. In `contact.html`, replace the visible placeholder email text/link with your actual business email.
3. Review all service descriptions and pricing before publishing. No prices are hard-coded because quotes should depend on scope.
4. Replace illustrative portfolio concepts with verified work when available. Do not present sample concepts as client work.

## Contact form behaviour
The form uses `mailto:` and opens the visitor's configured email app. It does not store submissions or send data to a server. For reliable lead capture later, connect a form provider or backend and publish a privacy notice.

## Deploy on GitHub Pages
1. Create or open a GitHub repository.
2. Upload the contents of this folder (the HTML files and `assets` folder) to the repository root.
3. Go to **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish and test the site on mobile and desktop.

No build step or framework is required. Google Fonts loads from the internet; system fonts are used as fallback.
