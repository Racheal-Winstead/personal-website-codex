# Racheal Winstead — Personal Portfolio (Static)

This repository contains a single-page static portfolio site scaffolded for Racheal Winstead. The design follows an invitation-style layout with a thick black outer frame, a floral sub-header, a menu area, a brick-framed profile photo, and sections for About, Resume, Projects, and Contact.

Files
- `index.html` — main page
- `styles/main.css` — styles
- `projects/sample-project.html` — example project page
- `assets/` — add `profile.jpg`, `resume.pdf`, `floral.jpg`, and `brick-tile.png` here

Preview locally
Open `index.html` in a browser. For a local server (recommended):

```bash
# From repository root
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

Deployment (Vercel)
1. Push this repo to GitHub.
2. Sign in to Vercel and import the GitHub repo. Vercel will detect a static site and deploy it.

Notes & Next steps
- Fonts: Elephant and Bookman Pro are used as preferred fonts; provide WOFF/WOFF2 files in `assets/fonts/` if you need exact matches. Otherwise the site falls back to Georgia/Bookman system fonts.
- Replace `you@example.com` and the Formspree form action in `index.html` with your actual email and Formspree endpoint.
- The resume file is now available as `assets/resume.pdf`.
- If you want, add `assets/profile.jpg` to show your profile photo; otherwise the page will show a placeholder image frame until you upload one.
- I can refine spacing, colors, and typography once you confirm your exact font choices and any additional content for the Projects section.
