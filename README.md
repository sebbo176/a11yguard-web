# a11yguard-web

Marketing site for **A11yGuard** — automated accessibility auditing for iOS &amp; macOS apps.

> The product source is private. This public repo is only the landing page.

## Deploy

The site is a single, self-contained `index.html` (no build step, no dependencies). It deploys
to **GitHub Pages** on every push to `main` via `.github/workflows/deploy.yml`.

**One-time setup:** repo **Settings → Pages → Build and deployment → Source → GitHub Actions**.

Live at <https://sebbo176.github.io/a11yguard-web/>.

### Custom domain (e.g. a11yguard.dev)
Add a `CNAME` file with the domain and point DNS at GitHub Pages, then update `og:url` /
`twitter` meta and the canonical URL in `index.html`.

## Develop

Open `index.html` in any browser — that's it. The page is light/dark themed, keyboard
navigable, and reduced-motion aware (it's an accessibility tool; it passes its own audit).

## TODO before launch
- Replace the **Download for Mac** links (`href="#"`) with the real notarized build URL.
- Confirm the `brew install a11yguard` line once the tap is published.
- Add an `og:image` (a PNG screenshot of the page) for rich social cards.
- Revisit the indicative pricing.
