# AveFold Profile Card

Built a responsive profile card with a light/dark theme showcasing my social links, a 3D flip showing my latest GitHub repos and a vCard download, with proper SEO and GEO measures. Deployed the file on vercel and tested on mobile and desktop.

Live site: https://avefoldprofilecard-nine.vercel.app

## Features

- Mobile, tablet, and desktop layouts.
- Light and dark themes with system-theme fallback and manual preference storage.
- 3D front/back card flip with a responsive back-face layout.
- Profile image from `profile.jpg` with a centered circular crop.
- Stats, technical-skill documentation links, social links, and portfolio CTA.
- GitHub API integration for three recently updated public repositories.
- One-hour `localStorage` cache for GitHub repository data.
- Loading skeletons and an unavailable state for GitHub API failures or rate limits.
- Browser-generated vCard download containing profile and contact links.
- SEO metadata, Open Graph/Twitter metadata, Schema.org Person data, GEO metadata, and prioritized profile image loading.

## Files

```text
.
├── index.html     # Markup, CSS, JavaScript, metadata, and structured data
├── profile.jpg    # Profile image
└── README.md
```

## Run locally

Open `index.html` directly in a browser.

## External services

- Google Fonts: Urbanist
- GitHub REST API: public repositories for `Muskan-Tarafder`

## Profile links

- Portfolio: https://muski357.xyz
- GitHub: https://github.com/Muskan-Tarafder
- LinkedIn: https://linkedin.com/in/muskan-tarafder
- Email: muskantarafder357@gmail.com
