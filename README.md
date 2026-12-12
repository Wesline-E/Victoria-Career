# Victoria Moore: Career Intelligence Portfolio

A single-file, GitHub Pages-ready dashboard. All styles, scripts and data live in `index.html`.

## What's in this folder

- `index.html`: the complete dashboard, with nine working tabs, job filters, a 30-day plan and an application tracker with CSV export.
- `README.md`: this file.

The resume Word and PDF files are **not** in this folder on purpose. They contain Victoria's phone, email and address. Send them to her privately by email or a private shared drive, and never commit them to a repository.

## Deploy to GitHub Pages

1. Create a new repository on GitHub, for example `Victoria-Career`.
2. Upload `index.html` (and optionally this README) to the root of the repository.
3. Go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. After a minute or two the site will be live at `https://<your-username>.github.io/Victoria-Career/`.

Note: on a free GitHub plan, a Pages site is public to anyone who has the link. The dashboard contains no contact details, address or license number, but it does name Victoria and her employers. If that's not acceptable, keep the repository private and share the hosted Claude artifact link instead, or use a paid GitHub plan with access-controlled Pages.

## How progress is saved

Checked tasks, application statuses, notes and cover-letter fields are saved in the browser's `localStorage` under the key `vm-career-dashboard-v1`. They stay on the device and browser where they were entered. Clearing browser data erases them, so use **Export CSV** in the tracker as a backup.

## Updating job listings

Job data sits in the `JOBS` array near the bottom of `index.html`. Each entry has the title, employer, published pay, remote eligibility, link, posting date, license, experience, InterQual/MCG notes, fit, gaps, priority and recommended resume. Listings were verified on employer career sites on December 11, 2026. Recheck the links before each application.
