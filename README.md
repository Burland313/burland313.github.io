# midnightsignalsoftware.com

The site at https://midnightsignalsoftware.com (`CNAME`; DNS at Cloudflare, DNS only). This folder
is its source; the public `Burland313/burland313.github.io` repo is a copy of it, published from the
repo root with:

    git subtree push --prefix Site https://github.com/Burland313/burland313.github.io.git main

- `index.html` is Midnight Signal Software's home page, with Macrowave's marketing in the
  middle. That part (between the `Macrowave` and `end Macrowave` comments in the CSS, and
  `<main id="macrowave">` in the page) is kept in one piece so it can move to Macrowave's own
  domain later. It's also the App Store Support and Marketing URL, so keep the contact email on it.
- The coming-soon teaser and its waitlist form came off the home page at launch. `waitlist.js`
  and `img/coming-soon.webp` stay for now: the server still holds the list until the launch email
  goes out, and the privacy page still describes it.
- `app-store.js` holds Macrowave's App Store ID (6828048308). Every "Get Macrowave" button on the
  site reads it, and each page carries Safari's Smart App Banner with the same ID.
- `fonts/` and `img/` are built from the app's fonts and the App Store screenshots by
  `python3 Design/Site/make.py` (needs fonttools, brotli and Pillow). Fonts are served from here,
  not Google, so a visit doesn't touch anyone else's servers.
- `r/index.html` shows a shared recipe and `w/index.html` a shared workout template. What was
  shared is in the link's fragment (compressed, URL-safe base64 JSON), so the server never
  receives it. Below the recipe is an ad for the app: anyone who lands here doesn't have Macrowave, since the app opens these links itself.
- `.well-known/apple-app-site-association` makes `/r/*` and `/w/*` links open Macrowave when it's
  installed. Apple's CDN caches it, so a change can take a day to reach phones.
- `.nojekyll` stops GitHub Pages from hiding `.well-known`.
