# Wheelhouser.com Website & SEO Guidelines (`wheelhouser-website`)

This public repository hosts the static GitHub Pages site for **https://wheelhouser.com**. Follow these rules on every website update so deployments remain clean, canonical, and indexed properly by Google Search Console.

---

## 1. Deployment & Security Rules
- Always deploy updates using `../wheelhouser-website-scripts/deploy_website.sh "<commit message>"` instead of ad-hoc pushes.
- Run `../wheelhouser-website-scripts/deploy_website.sh --dry-run` first whenever adding new top-level files or directories to confirm `deploy_website.sh` stages them.
- **Public repository rule:** Never place keys, tokens, `.env*` files, `DNS_Records`, `epics/`, or `scripts/` in `wheelhouser-website` (they belong in `wheelhouser-website-scripts`).

---

## 2. Mandatory Pre-Deploy SEO & Canonical Hygiene Checklist
1. **Canonical internal links only:**
   - Never link to `index.html`, `../index.html`, or `products/index.html` in any HTML file, `service-worker.js`, or `updates/*/version.json`.
   - Always link to `/` (or `/#section`) for the homepage and `/products/` (or `/products/#section`) for the products catalog.
2. **Canonical & `sitemap.xml` 1:1 parity:**
   - Every public HTML page must declare `<link rel="canonical" href="https://wheelhouser.com/...">` matching its `<loc>` entry in `sitemap.xml`.
   - Update `<lastmod>YYYY-MM-DD</lastmod>` in `sitemap.xml` whenever pages are added, removed, or materially updated.
   - Keep `llms.txt` / `llms-full.txt` aligned when product pages or URLs change.
3. **Service Worker (`service-worker.js`):**
   - Never include `/index.html` in `PRE_CACHE_RESOURCES` (cache `/` instead).
   - Bump `CACHE_NAME` (for example, `wheelhouser-minimal-v11` → `v12`) whenever cached pages or `?v=` static asset versions change.
4. **Redirects & 404 prevention:**
   - Never delete or rename a public URL without leaving a static redirect page at the old path containing `<link rel="canonical" href="...">`, `<meta http-equiv="refresh" content="0; url=...">`, `<script>window.location.replace("...");</script>`, and a visible fallback link.
   - **Do not** put `noindex` on redirect pages so Google consolidates link equity to the canonical URL.
   - Preserve the branded `404.html` (`<meta name="robots" content="noindex, follow">`).
5. **Utility pages & `robots.txt`:**
   - Keep `<meta name="robots" content="noindex, nofollow">` on non-public utility pages (`diagnostics.html`, `icons.html`, `offline.html`).
   - Keep `AGENTS.md` and utility pages disallowed in `robots.txt`.
6. **Subdomain parity (`repo.wheelhouser.com`):**
   - Google Search Console tracks the entire domain under `sc-domain:wheelhouser.com`.
   - Whenever adding a new APT/RPM distribution channel directory referenced in install instructions on `repo.wheelhouser.com` (for example, `ubuntu/26.04/` or `debian/13/`), add an `index.html` canonical redirect to `https://repo.wheelhouser.com/` (no `noindex`), ensure `repo.wheelhouser.com/robots.txt` allows crawling, and keep `repo.wheelhouser.com/sitemap.xml` up to date.

---

## 3. Mandatory Local Pre-Deploy Verification
Before deploying, confirm all of the following pass:
1. **Zero non-canonical `index.html` references** in HTML links (`href="index.html"`, `href="../index.html"`, `href="products/index.html"`), `service-worker.js`, and `updates/*/version.json`:
   ```bash
   grep -rnE 'href=["'\''](\.\./|products/)?index\.html' *.html products/*.html
   ```
2. **Valid `sitemap.xml` & target parity:** Parse `sitemap.xml` as XML and verify every `<loc>` resolves to a file on disk.
3. **Staging audit:** Run `../wheelhouser-website-scripts/deploy_website.sh --dry-run` and inspect every modified/untracked file.

---

## 4. Mandatory Post-Deploy Live & Google Search Console Verification
After `deploy_website.sh` pushes to `main` and GitHub Pages finishes building (~30–60s):
1. **Live HTTP check:** Verify `HTTP 200` on newly added/edited pages, redirect pages (for example, `https://wheelhouser.com/home/`), `sitemap.xml`, and `robots.txt`, and verify custom `404.html` renders on an invalid path.
2. **Google Search Console (`sc-domain:wheelhouser.com`) follow-up:**
   - **Indexing → Sitemaps:** Confirm `https://wheelhouser.com/sitemap.xml` (and `https://repo.wheelhouser.com/sitemap.xml` when `wheelhouserllc-repo` changes) shows **Success** and matches the updated **Discovered pages** count; resubmit whenever pages are added or removed.
   - **Indexing → Pages → Why pages aren't indexed:** Check for any new **Not found (404)** or **Alternate page with proper canonical tag** entries caused by site changes, deploy fixes, and click **Validate Fix**. *(Leave expected `http://` and `www.` protocol/host redirects under **Page with redirect** and external UTM referral URLs untouched.)*
   - For major new landing/product pages, optionally use **URL Inspection → Request Indexing** to speed up crawling.
