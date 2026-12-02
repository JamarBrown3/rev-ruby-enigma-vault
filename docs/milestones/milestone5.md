# Milestone 5 — Deployment and Release Review

Project: REV — The Ruby Enigma Vault  
Status: Deployed. REV is live at https://rubyenigmavault.com (since November 18, 2026). The December 2, 2026 review was a discussion, not a hands-on test; user testing with small-business owners comes next.  
Last updated: December 2, 2026. Items marked *(local)* were verified on Jah's computer; items marked *(live)* were checked on the deployed site.

## Release Checklist

- [x] Deploy the React frontend and Express backend, with MongoDB Atlas configured for the application. *(live, Nov 18: one Render service, Atlas open only to Render's outbound IPs)*
- [x] Deploy and connect the Python service if analytics are included in this release. *(Not included: Python analytics are deferred, so there is nothing to deploy.)*
- [x] Verify production configuration, allowed origins, HTTPS, session cookies, and restricted database access. *(live, Nov 30: HTTPS with `www` and `http://` redirecting; session cookie is `Secure`, `HttpOnly`, `SameSite=Strict`; security headers present; Atlas limited to Render's IP ranges)*
- [x] Keep credentials and environment files out of version control and demo recordings. *(`.env` and `node_modules` confirmed ignored by Git, Nov 3.)*
- [x] Add the working public URL and setup instructions to the [README](../../README.md). *(Nov 30)*
- [x] Verify direct navigation and refresh on frontend routes. *(live, Nov 30: `/games`, `/about`, `/privacy` load directly; unknown `/api` addresses still return a JSON 404)*
- [ ] Test the public experience, member workflows, and private administrator experience on the deployed app. *(Public pages: done in the [Nov 18 production QA](../../qa-reports/2026/11-november/week-of-2026-11-16/REV-production-QA-2026-11-18.md). Still to do on the live site: a member account (post, comment, vote) and the admin sign-in with the 6-digit code.)*
- [ ] Update issue statuses and document unresolved limitations.
- [ ] Mark only implemented and verified features as complete below.
- [ ] Record a complete demo and add its link to the README.
- [ ] Complete the reflection.

Hosting (deployed Nov 18): **one Render free web service** (Oregon) where Express serves the built React app from `client/dist`, with a fallback so routes like `/privacy` load on refresh. Data stays on MongoDB Atlas M0. One service means one site, so the `sameSite: strict` session cookie works without forwarding. This replaced the Nov 4 plan of Netlify plus Render. Every push to `main` redeploys automatically.

- Build command: `cd client && npm ci --include=dev && npm run build && cd ../server && npm ci`. `--include=dev` is needed because `NODE_ENV=production` would otherwise skip Vite.
- Start command: `cd server && npm start`. Health check: `/api/health`.
- Built files under `/assets/` are cached for a year (their names change on every build); `index.html` is never cached, so visitors always get the newest version.
- The security policy allows images from other `https:` sites, because game covers are linked from the publishers' sites.

Domain: `rubyenigmavault.com`, registered on Cloudflare on Nov 14, 2026 (renews Nov 14, 2027). DNS has two CNAME records, `@` and `www`, both pointing to the Render service with the proxy off (grey cloud). Render issued the HTTPS certificate and redirects `www` to the main address.

Production settings go only in Render's dashboard, never in Git: `NODE_ENV=production`, `MONGODB_URI`, `MONGODB_DB_NAME`, `SESSION_SECRET` (required), `ADMIN_MFA_KEY`, `CLIENT_ORIGIN=https://rubyenigmavault.com`, and `TRUST_PROXY_HOPS` (the server refuses to start in production without it). Use `1` on Render (current setting), or `2` if Cloudflare's proxy (orange cloud) is ever turned on (then also set Cloudflare SSL to Full (strict)). Never set it higher than the real number of proxies, or visitors could fake their IP address and get around rate limits.

Render's free server sleeps after about 15 minutes, so open the site a few minutes before any demo to wake it up.

## Changes from November 16–30

- **Nov 17, Rubies:** every ruby on the site (logo, ratings, post cards, About skills) now uses the faceted `ruby_gem.png` texture inside a gem- or diamond-shaped CSS mask, with a light glint on hover. The lettered gems are gone; only the browser-tab favicon keeps its letter. One shared component: `client/src/components/Ruby.jsx`.
- **Nov 17, Printing:** printing the dashboard no longer restarts the character reels. Print hides them with `visibility: hidden` instead of `display: none`, which would have restarted their animations.
- **Nov 18, Deploy:** Express serves the built React app (see Hosting above), with 7 new server tests (`server/test/client-site.test.js`).
- **Nov 18, Security update:** Mongoose 9.12.2; `npm audit` reports 0 vulnerabilities.
- **Nov 18, About photos:** the photo shine can no longer get stuck on iPhones. The shine layer stays still and only its gradient slides, so Safari has nothing to clip. *(Not yet checked on a real iPhone.)*
- **Nov 19 and 28, R forecast:** the 60-day sample history was exported for the separate R Shiny forecast dashboard, and `/dashboard` links to it.
- **Nov 30, Search engines:** `robots.txt` and `sitemap.xml` added. Making the public pages readable to crawlers that don't run JavaScript is planned for v2.
- **Nov 30, QA PROD-01:** chart cards use `overflow-x: clip`, so a chart tooltip can no longer make the dashboard page scroll sideways on phones.

## Feature Verification

Unchecked items are release targets to verify, not completed work.

### Core Application

- [x] React frontend, Express API, and MongoDB/Mongoose persistence work together. *(local)*
- [x] Public Home, About, and Services pages work. *(local)*
- [x] Post cards open dedicated detail views through React Router. *(local)*
- [x] Posts support GET, POST, PATCH, and DELETE operations. *(local)*
- [x] Authors alone can update or delete their posts. *(local; others get 404)*
- [x] Comments persist and their author permissions are enforced. *(local; server tests and Nov 11 QA with two accounts)*
- [ ] Deleting a post also removes associated comments and votes. *(Code written in `controllers/posts.js`; still needs a test.)*
- [x] Signed-in accounts can like or dislike posts, with at most one vote per account per post. *(local; unique post + user index, server tests, Nov 10 QA)*
- [ ] Game/category references and other model relationships are validated by application logic.
- [ ] Administrators can manage the intended catalog and portfolio records. *(Games: yes, local. Portfolio projects are still written in `client/src/data/site.js`, not managed in the app.)*
- [x] Search, filtering, and sorting work for the content included in the release. *(local: posts and games)*
- [ ] Development seed/test procedures are documented and isolated from live user data.

### Authentication and Security

- [x] Registration, login, logout, and session persistence work. *(local)*
- [x] Passwords are hashed and never returned in API responses. *(Argon2id; covered by tests)*
- [x] Administrator pages and APIs reject unauthorized accounts. *(local; admin login also needs the 6-digit code)*
- [x] Request validation, role assignment, and ownership checks are enforced server-side. *(local; covered by tests)*
- [ ] Password recovery uses expiring, single-use tokens and a configured delivery service; if delivery is unavailable, clearly document that recovery is not release-ready. *(Tokens and the reset route are built and tested. No email service yet, so recovery is **not release-ready**; the login page says so.)*
- [x] State-changing requests have appropriate CSRF protection and rate limits. *(local; covered by tests)*

### Dashboard and Reporting

- [x] The dashboard is accessible only to authorized administrators. *(`/admin/dashboard` is admin only. Scope change Nov 3: a separate sample dashboard at `/dashboard` is public on purpose, as a client demo with made-up data.)*
- [ ] Charts and summary metrics use real records rather than prototype sample values. *(Sample values for now, except the admin Newest posts table.)*
- [ ] Python analytics return verified results and handle missing or insufficient data. *(Deferred, not in this release. An R Shiny forecasting dashboard is a possible bonus after deployment.)*
- [ ] Downloadable PDF reports contain the intended data and readable charts. *(Print / Save as PDF works and was tested Nov 4, but with sample data.)*
- [ ] Loading, error, empty-data, and report-generation states are handled.

### Interface and Accessibility

- [x] Shared navigation, footer, and reusable components work across pages. *(local)*
- [x] Featured-content carousel controls work without relying on automatic motion. *(arrows, dots, arrow keys, Pause)*
- [x] Character reels can be paused, and reduced-motion preferences are respected.
- [x] Layouts remain usable on desktop, tablet, and phone screens. *(desktop and phone tested Nov 4; tablet checked by eye)*
- [x] Forms have labels, clear validation, and keyboard-accessible controls. *(axe, keyboard and WAVE)*
- [x] Colors, focus indicators, image alternatives, and chart summaries are readable and useful. *(alt text Nov 4; every chart has a Show table view; WAVE 0 errors Nov 10–13; VoiceOver Nov 14)*
- [x] Loading indicators and disabled submission controls prevent duplicate requests.
- [x] In-app feedback and confirmation UI replace unnecessary native alerts. *(Delete asks for confirmation in the page)*
- [x] Light/dark preferences persist locally without storing authentication secrets.

## Deferred Enhancements

These are not requirements for this release: newsletter subscriptions/unsubscribe, a TypeScript migration, Shopify integration, and additional analytics beyond the agreed dashboard. Revisit these after the core app is stable.

Added Nov 4: **REV v2 (2027)** moves to Next.js + TypeScript + Postgres, with sign-in with Google and GitHub for members (Better Auth), a cookie consent banner, a live AI summary via n8n, and SEO. Notes are kept outside this repository in `Documents/REV/REV v2/`.

## Final Demo

Not recorded yet. Add a video or GIF link only after the recording exists. macOS QuickTime Player can be used for the screen recording. Demonstrate actual application behavior without showing credentials.

## Reflection

### 1. What went well during release preparation?

To be completed.

### 2. What challenges did I face?

To be completed.

### 3. Which achievements am I most proud of?

To be completed.

### 4. How have my development skills grown since starting REV?

To be completed.

### 5. What are my next learning and development goals?

To be completed.
