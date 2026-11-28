# dahasolutions.github.io

The site moved to **https://bmitstudio.com** (source: `dahasolutions/bmitstudio.com`).

Every page here is now a redirect to its bmitstudio.com counterpart, kept because app versions already installed open these
URLs from their About screens and store listings. `privacy-page/` maps the old `#app` anchors to each app's own privacy page.

Keep:
- `sideledger-config/` — Side Ledger reads its tax config from `https://dahasolutions.github.io/sideledger-config/v2/`. Keep it here
  (and its CI check in `.github/workflows/`) until no installed version reads this URL.
- `app-ads.txt` — until the developer website in Play Console and AdMob points at bmitstudio.com.
- `googleb916a8cb5cb766c0.html` — Search Console verification for this domain.

Do not run `_build/build.py`: it regenerates the old pages and would overwrite the redirects.
