# DayOneJourneys — dayonejourneys.com (launch prep, not published)

Prepared 2026-12-02. Local files only: no repo, no push, no upload yet.
The domain was restored from redemption through Durable support and is
being brought into Brock's HostGator account; this folder is ready to
review before any of that lands.

## What was cloned

The fpv.brockbrown.org site (source: `~/workspace/site-redesign/fpv/`),
same page set and same substantive content:

- `index.html` — home: hero, channel stats, three ways to fly, the
  Midwest FPV playlist player, 12 recent flight cards, flying areas,
  gear list, follow band
- `cinematic.html` — cinematic FPV flying prose (planned lines, golden
  hour, cameras, Gyroflow)
- `maintenance.html` — drone maintenance and LiPo care prose
- `rules.html` — recreational drone rules in plain language (TRUST,
  registration, Remote ID, LAANC, line of sight)
- `videos.html` — full playlist player plus 24 more flight cards

Hobby showcase only, as on the source site: no services, booking, or
sales language anywhere. Supporting files were carried over and
re-pointed at the new domain: `sitemap.xml`, `robots.txt`, `llms.txt`.

## What was restyled

Rebuilt in the getdaylink.com (DayLink) visual system, since DayLink is
a DayOneJourneys product and the brand family is the same:

- One shared stylesheet, `assets/site.css`: the DayLink base (paper
  background, navy #00345C, blue #2C5FA3, gold #E8A33D, system
  typography, sticky header, gold button) plus the FPV page components
  (navy hero, stat band, video cards, gear chips, prose, navy CTA band)
  translated into those tokens. No inline styles and no per page
  `<style>` blocks anywhere.
- Shared header and footer on every page, adapted from the DayLink
  partials: DayOneJourneys wordmark and logo, nav for the five pages,
  gold YouTube button, mobile menu via shared `assets/site.js`.
- DayOneJourneys logo (`assets/DayOneJourneysLogo.png`, copied from the
  DayLink site assets) in the header, footer, and as the favicon.
- Titles, meta descriptions, Open Graph, and canonicals now say
  DayOneJourneys and use `https://dayonejourneys.com/` URLs. Internal
  links are relative between the five pages.
- Small wording changes for the move: the "Service Areas" kicker on the
  home page is now "Flying Areas", the old `services` card classes were
  renamed, and the footer states plainly that the site is a hobby
  showcase with no services offered.

## What remains for launch

1. Domain finishes landing in Brock's HostGator account.
2. Hosting choice: a GitHub Pages repo (the pattern his other sites
   use) or HostGator hosting. No repo has been created yet.
3. DNS at HostGator pointed at the chosen host; add a `CNAME` file with
   `dayonejourneys.com` if GitHub Pages is chosen.
4. HTTPS: enable it and verify the certificate is actually issued and
   the site loads over `https://` before calling it live.
5. After it is live and verified at the destination: submit
   `sitemap.xml` to Google Search Console.
6. Separate call, not part of this prep: what happens to
   fpv.brockbrown.org (leave it running, or redirect it here).
