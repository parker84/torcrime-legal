# torcrime-legal

Public legal pages for the TorCrime mobile app, served via GitHub Pages on
[torcrime.ca](https://torcrime.ca).

- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Service
- `index.html` — landing page linking both
- `CNAME` — custom domain (`torcrime.ca`)

These are referenced from the app's paywall (`torcrime-mobile`, `src/constants/legal.ts`)
and are required for App Store submission (Apple guideline 3.1.2). This repo is public
only so GitHub Pages can serve it for free; it contains no application source.

To update a policy, edit the HTML here and push to `main` — Pages redeploys automatically.
