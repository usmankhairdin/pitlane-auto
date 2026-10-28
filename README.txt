PITLANE AUTO — FREE HTML TEMPLATE
Version 1.0.0 | 26 October 2026
Original template by Usman Khair Din

WHAT YOU RECEIVE
A complete single-page independent auto-workshop website in plain HTML,
CSS and vanilla JavaScript. No React, Vite, package manager, build process,
paid API, database, account or runtime network dependency is required.

The demo is a fictional workshop. Its service descriptions are examples.
It does not claim qualifications, reviews, brand affiliation, a fixed price,
diagnosis, availability or a successful appointment. Replace the business
copy with your own accurate information before use.

START LOCALLY
Keep the folder structure intact. Open index.html to read the page, or use
any ordinary static web server for the closest deployment behaviour.
If Python is installed, from this folder run:
  python -m http.server 8080
Then visit http://localhost:8080 in your browser. Stop with Ctrl+C.
This is only a local preview suggestion; no Python dependency ships with
the website. Clipboard access generally works on localhost or HTTPS;
when unavailable, the draft is selected for manual copying.

FILES
index.html                    Sections, copy, native form and inline icons
assets/css/pitlane.css         Brand tokens, layout and responsive styles
assets/css/lenis.css           Pinned library companion styles
assets/js/pitlane.js           Menu, scrollbars, FAQ, filters and local draft
assets/js/lenis-1.3.27.min.js   Local MIT smooth-scroll library
assets/fonts/                 Local Barlow and Barlow Condensed TTFs
assets/img/                   Vehicle photo and original SVG artwork
docs/DESIGN.md                Design decisions and independence rationale
docs/QA.md                    Verification evidence and remaining limits
docs/check_source.py          Dependency-free source/reference checker
LICENSE                       MIT terms for original code/artwork
THIRD_PARTY_NOTICES.txt        Bundled dependencies and exact origins
licenses/                     Retained third-party licence grants

EDITING
1. Edit the business name, service rows, FAQ answers and footer directly in
   index.html. Keep IDs used by links, labels and JavaScript consistent.
2. Change the six brand variables at the start of pitlane.css. The heading
   font is Barlow Condensed; body copy is Barlow. Update every local font
   source and licence if replacing these families.
3. Service rows have data-category="care" or "concern". The native filter
   radio values must match these. data-service on a row action must exactly
   match its enquiry radio value. Add both when adding a service.
4. The draft text is composed near the end of pitlane.js. Keep the unsent
   wording unless you deliberately integrate a real, verified endpoint.
5. Replace vehicle.jpg with a licensed vehicle/workshop photograph and
   update its HTML alt text, dimensions and THIRD_PARTY_NOTICES.txt. No
   people imagery is included. Keep SVGs local; the vehicle plan and slash
   mark are original and editable.
6. Preserve useful 24px paragraph/action gaps, readable heading breaks,
   native radio labels, visible focus and reduced-motion support when
   changing copy. This design has one light theme and blue sections, not
   a theme toggle or dark-mode implementation.
7. The visible footer credit is: Designed & developed by Usman Khair Din.
   Only the bold author name links to https://www.usmankhairdin.com/.

INTERACTIONS
Services filter instantly by routine care or a specific concern. Choose
service preselects the matching enquiry radio. It never submits anything.
The form requires make/model and a four-digit model year, accepts an
optional concern, and creates a visible unsent text draft. Copy draft uses
the Clipboard API with a manual-selection fallback. Edit details returns
focus to the form. Changing a field invalidates an earlier draft so stale
details cannot be copied accidentally. Nothing is stored in localStorage,
cookies or on a server; reloading clears entered details and the draft.

The mobile navigation is a full-viewport panel entering from the right.
Its same slash control morphs to close. Escape, focus containment/return,
background lock and responsive close are included. FAQs use real details
elements with measured reversible height animation. Fine-pointer desktop
wheel scrolling uses local Lenis. Page, menu and draft instances share one
animation clock and active-region wheel routing. Touch and reduced motion
use native scrolling. Slim page/local thumbs support pointer drag and
Arrow/Page/Home/End keys. Text input grows with its content to avoid an
unnecessary nested edit scroller. No custom selects/date/time controls are
needed: the simple choices are labelled native radios.

WITHOUT JAVASCRIPT / WITHOUT LENIS
Service content and anchor navigation remain visible, the compact header
shows its native links, and FAQs use native details. The filter and draft
button are intentionally hidden when JavaScript is unavailable; a written
fallback explains how to use the enquiry prompts manually. Native scrolling
remains available if Lenis cannot load. There is no fake submission fallback.

UPLOAD / ROOT / SUBFOLDER / CUSTOM DOMAIN
Upload the CONTENTS of this folder to your static host's public directory.
index.html must be the entry document. Upload assets and licences together.
For https://example.com/ place index.html at the web root. For
https://example.com/pitlane/ place all the same files in /pitlane/ and visit
that directory with a trailing slash. All runtime references are relative;
there is no router, rewrite rule, absolute asset base or build setting.
Connect a custom domain using your host's own DNS instructions. Enable
HTTPS. Do not paste credentials or payment keys into this frontend.

No backend, email recipient, mail provider, calendar, payment processing,
analytics or server persistence is included. To accept real enquiries,
choose an endpoint, implement validation/rate limiting/privacy controls,
and test actual success and failure. Only then replace the draft wording.
Publish your actual business identity, policies, location and service terms.

LICENCES AND RELEASE NOTES
Original code/content/SVG identity: MIT, see LICENSE. Barlow fonts: OFL 1.1.
Lenis and the adapted Nookwell/Taskline mechanics: MIT; all full upstream
grants are in licenses/. The photo uses the Unsplash License and is not
relicensed by MIT. Visible vehicle badges remain their owners' trademarks;
no manufacturer endorsement or workshop affiliation is implied. Do not
sell the image separately or treat the template as a stock-image library.
See THIRD_PARTY_NOTICES.txt for exact filenames and original URLs.

Static source checks are recorded in docs/QA.md. Browser QA is a separate
release task; do not infer browser coverage from a source check. No ZIP,
compiled copy, provider configuration or account credentials are included.

NO-JAVASCRIPT SUBMIT GUARD
The default draft submit button is disabled in source, as well as hidden.
JavaScript enables it only after installing its preventing submit handler.
Without JavaScript, pressing Enter cannot activate that disabled default
submit button. Keep this guard when editing the form.
