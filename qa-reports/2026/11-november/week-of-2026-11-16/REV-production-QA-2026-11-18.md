# REV production QA | November 18, 2026

Tested [rubyenigmavault.com](https://rubyenigmavault.com/) in the ChatGPT in-app browser, signed out. The public app, six posts, six games, saved demo comments, contact destinations, and sample dashboard loaded over HTTPS. 28 checks passed. One intermittent dashboard resize finding was captured. It cleared on reload and did not recur in two subsequent attempts. This is a public browser QA pass of the deployed site.

Observed client script asset was ["/assets/index-CzFwpiku.js"]. No source files, environment files, hosting settings, accounts, comments, or votes were changed. Theme, filters, slideshow state, and viewport were exercised as test controls. The original dark theme was restored and the temporary viewport override was cleared. The live homepage tab is retained.

## Test results

| Test # | What I did | Expected | What happened | Pass/Fail |
| --- | --- | --- | --- | --- |
| 1.1 | Open HTTPS homepage | App and live posts load | HTTPS homepage displayed six posts and the original mascot reels. | Pass |
| 1.2 | Advance/pause all three slides | Correct title and call-to-action on each | Pause changes to Play slideshow. Next cycles to library and services with Browse the games and See services links. | Pass |
| 1.3 | Search home posts for Dust | One matching review | Showing 1 of 6 loaded posts, with A tale as old as time. | Pass |
| 1.4 | Filter Discussions | Two discussion posts | Both demo discussions appear, and the loaded result count is 2 of 6. | Pass |
| 1.5 | Check all slide CTAs at 900, 760 and 390px | Controls below content, CTAs unobstructed | All nine slide/width combinations had 44px-high CTAs and navigation controls below the CTA. No horizontal page overflow. | Pass |
| 2.1 | Open and reload a review URL | Full review and saved comments load | Dust review loaded after a direct reload, with 9/10 rating, demo_game_reader comment, and guest sign-in prompts. | Pass |
| 2.2 | Follow Sign in to vote | Member login page | Navigated to https://rubyenigmavault.com/login, with member login and register tabs. | Pass |
| 2.3 | Open /posts/new signed out | Login required | Redirected to member login without a post editor. | Pass |
| 2.4 | Read saved comments signed out | Saved comments visible, editing controls hidden | Yo-kai Watch shows demo_rpg_reader comment. No comment textbox or Edit/Delete buttons. Dust previously showed demo_game_reader comment. | Pass |
| 2.5 | Submit empty login form and inspect registration form | Required fields prevent empty submission | Email and password are required, empty submission stayed on /login. Registration offers username/email/password and confirmation with password guidance. No credentials submitted. | Pass |
| 3.1 | Load game library | Game cards and covers display | Six game cards loaded. All visible image elements had decoded images. | Pass |
| 3.2 | Filter games to 3DS | Two matching games | Shin Megami Tensei Soul Hackers and Yokai Watch 1 remain, 2 of 6 games. | Pass |
| 3.3 | Search and open game details, then refresh | Matching game and review relation work | Yokai search returned one card. The game detail route survives reload and links its review. | Pass |
| 4.1 | Inspect contact link destinations and new-tab attributes | Google booking and inquiry, LinkedIn, GitHub use safe new-tab links | All four links have target=_blank and rel=noreferrer. No spreadsheet URL or Prototype feedback text in the rendered contact DOM. | Pass |
| 4.2 | Open Book a call | New tab displays the REV 30-minute booking page | Google Calendar displayed REV Project call – 30 min and the free project-call description. REV stayed on /contact. | Pass |
| 4.3 | Open Describe your project | New tab opens the project inquiry form | Google Form heading is REV Website & Project Inquiry, with project questions visible. | Pass |
| 4.4 | Reload /privacy and inspect structure | Privacy page survives direct reload with named sections | Privacy \| REV title, one h1, four h2 sections and four named regions. | Pass |
| 4.5 | Inspect About project links | Five Code links with new-tab accessible names | Five projects have Code links, target=_blank, rel=noreferrer and accessible new-tab wording. Three now point to the renamed web-projects repository. | Pass |
| 4.6 | Open all five About Code destinations signed out | Public GitHub pages load | GitHub page titles matched all five repository/directory destinations. No GitHub 404 was observed. | Pass |
| 4.7 | Contact/Privacy mobile layout and saved theme | Content fits and choices persist | Contact fits at 900, 760, 390 and 320px. CTAs side by side at 900/760 and stacked at 390/320, each 44px high. Privacy fits at 320px. Theme remained dark after reload. | Pass |
| 5.1 | Change business/date range and show all tables | Three charts and matching tables update | All three charts rendered. Online game store / Last 7 days updates to Oct 19–25 and $26,181 sales. Daily table sums to $26,181. All three table toggles open. | Pass |
| 5.2 | Inspect SVG names and keyboard controls | Chart descriptions, focus outline and arrow-key tooltips | All three SVGs have title/desc and tabindex=0. Focus outline measured 3px solid. Arrow-key interaction produced chart tooltip content. | Pass |
| 5.3 | Fresh dashboard layout at 900, 760 and 390px | Charts fit without page overflow | Fresh-load dark layouts measured document width equal to viewport at 900, 760 and 390px. Light 390px also fit. Labels and values visible in captured charts. | Pass |
| 5.4 | Resize dashboard after interacting with charts/tables | Layout remains bounded after resizing | One initial resize sequence produced a 965px document at a 390px viewport, from a hidden tooltip positioned outside the viewport. Fresh reload cleared it. Two repeat attempts did not reproduce. | Fail (intermittent) |
| 6.1 | Sample Contact/Privacy text and link contrast in both themes | Sampled text reaches 4.5:1 | Computed foreground/background samples all reached 4.5:1 or higher. This was a sample, not a full WAVE audit. | Pass |
| 6.2 | Use keyboard on carousel/chart controls and phone menu | Visible focus and Escape closes navigation | Carousel and chart controls showed 3px solid outlines. Tab moved through phone links and Escape closed the menu, returning focus to Menu. | Pass |
| 7.1 | Open an unknown production route | Friendly app 404 with recovery links | 404 / This part of the vault is empty, with community and game links. | Pass |
| 7.2 | Open admin dashboard signed out | Admin content inaccessible | Frontend showed the app 404; no admin charts or controls exposed. API authorization and signed-in access were outside this pass. | Pass |
| 7.3 | Read Services via homepage CTA and reload | Services content renders and survives deep-link refresh | See services opened the services page and its website, storefront and dashboard sections. Direct reload retained the page. | Pass |

## Bugs and reproduction steps

### PROD-01 | Intermittent dashboard horizontal overflow after resizing

**Observed impact.** A 390px viewport produced a 965px-wide document, leaving a large empty area to the right of the content. The original check also recorded 1100px document width at 900px. Normal fresh phone loads fit their viewport.

**Original sequence to investigate again**

1. Open /dashboard at a desktop width around 1440px.
2. Choose Online game store and Last 7 days.
3. Open all three table views, then switch all three cards back to charts.
4. Explore Daily sales using arrow keys, then the category chart.
5. Reduce the viewport through 900/760px to 390px.
6. Check horizontal page width. In the captured occurrence, the document was 965px wide at a 390px viewport.

**DOM evidence.** A hidden Recharts tooltip wrapper retained transform matrix(1, 0, 0, 1, 902, 150), with x=943px, width=22px and right edge=965px. Main/chart ancestors propagated that overflow. This identifies the element involved in the observed state, while the precise trigger remains uncertain.

**Retest.** Reloading /dashboard at 390px restored a 390px document width. Two later repeat attempts, including the original table/business/range sequence, stayed within the viewport. Treat this as an intermittent finding requiring reproduction before a fix is selected. Phone rotation on actual hardware remains untested.

[Captured overflow](REV-live-dashboard-overflow-390.jpg) and [fresh phone load](REV-live-dashboard-390-light.jpg).

## Evidence

Screenshots are JPG. Desktop screenshots are reduced to approximately 1280px wide when larger. Phone screenshots retain their native viewport width. Full-page captures can show the fixed bottom navigation partway down the image because it stays fixed to the capture viewport.

- [Desktop homepage](REV-live-home-final.jpg)
- [Phone homepage](REV-live-home-390-dark.jpg)
- [Phone carousel controls](REV-live-slider-390.jpg)
- [Saved review and comment](REV-live-post.jpg)
- [Phone signed-out comments](REV-live-comments-390-dark.jpg)
- [Desktop sample dashboard](REV-live-dashboard-desktop.jpg)
- [Phone dashboard, light theme](REV-live-dashboard-390-light.jpg)
- [Intermittent dashboard overflow](REV-live-dashboard-overflow-390.jpg)
- [Phone contact, light theme](REV-live-contact-390-light.jpg)
- [320px contact, dark theme](REV-live-contact-320-dark.jpg)
- [760px contact, dark theme](REV-live-contact-760-dark.jpg)
- [320px Privacy, dark theme](REV-live-privacy-320-dark.jpg)

### Contrast sampling

Computed text colors were compared with the nearest nontransparent ancestor background for rendered Contact/Privacy paragraphs and links, including their footer links. All sampled combinations met a 4.5:1 threshold. Backgrounds in these samples were opaque. This sampling does not cover every element, hover state, image, or focus indicator.

| Page | Theme | Lowest sampled ratio |
| --- | --- | --- |
| contact | dark | 5.26:1 |
| contact | light | 4.61:1 |
| privacy | light | 4.61:1 |
| privacy | dark | 6.59:1 |

### Accessibility observations

- Three dashboard SVGs expose a chart title, an arrow-key description and tabindex=0.
- The chart and carousel keyboard controls had visible 3px solid focus outlines.
- The phone menu supported Tab navigation and Escape to close, returning focus to Menu.
- Privacy has one h1, four h2 sections, four h3 account subheadings, and four named region landmarks.
- Contact and About external links include accessible new-tab wording. Contact links use target=_blank and rel=noreferrer.
- Table amounts expose words such as “three thousand ninety-two dollars” in the accessibility snapshot. Actual VoiceOver audio was not tested in this session.
- No warning/error entries were returned by the browser console log capture at the end of this pass. Network status coverage was not comprehensive.

## Limits

- Successful production registration/login, session persistence after authenticated refresh, posting/editing/deleting, voting, account ownership checks, and authenticated admin operations were not tested. This pass stayed signed out and left production data intact.
- WAVE, axe, Lighthouse, and a complete accessibility audit were not run in this selected browser. The contrast results above are computed samples. No WCAG conformance claim is made.
- Real VoiceOver speech was not heard. Jah previously reported his own VoiceOver testing and fixes on November 14.
- No Google form was filled or submitted and no appointment was booked. LinkedIn's destination and new-tab attributes were inspected, but the LinkedIn destination page was not opened.
- Print/PDF, 200% zoom, reduced-motion device settings, physical phones, cross-browser coverage, slow-network performance, hosting cold starts, and HTTP/www redirect behavior were not tested.
- The responsive matrix was sampled. All three home slides were measured at 900/760/390px. Fresh dark dashboard loads were measured at 900/760/390px and light at 390px. Contact was measured at 900/760/390/320px across the captured themes, Privacy at 320px dark, review comments at 390px dark. This does not mean every page/theme/width combination was tested.
- GitHub links were checked in a normal signed-out browser after an external fetch tool returned cache misses. Repository/directory page titles matched the five intended destinations and no GitHub 404 was observed. The fetch-tool cache misses were not counted as site defects.
