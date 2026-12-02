# Audit and Snapshot Sources

These are the S3/S4 verification sources for `/design-intelligence-audit-snapshot`. Use them to run real checks, not to reason about what a check would probably find. Where a tool is not installed, say so plainly and fall back to the method noted for that case.

---

## How to Check (for any build)

For every build going through S4, run these in order:
1. **Placeholder copy**: grep for lorem ipsum, unreplaced brackets, test names, stand-in statistics
2. **SEO metadata**: fetch the rendered HTML, confirm title, description, OG tags, canonical are present and sane
3. **Performance**: measured LCP/CLS where Lighthouse is available, page weight and response time otherwise
4. **Viewport sweep**: screenshot at 375px, 768px, 1280px, 1920px, plus one `prefers-reduced-motion` pass

Convergence rule: if two or more of these independently flag the same section of the page, it is a real problem, not a false positive from one overly strict check. Fix it before jury scoring.

---

## Lighthouse (`npx lighthouse`)

**Best for:** Measured, not estimated, performance numbers. LCP, CLS, TBT, and a full accessibility/SEO/best-practices score, all from one run.

**Usage tips:**
- `npx --yes lighthouse <url> --output=json --output-path=/tmp/lh-report.json --quiet --chrome-flags="--headless"` runs headless with no prior install.
- Run against a live or locally-served URL, not a static file path, it needs an actual page load.
- Re-run after any fix. A single run is a snapshot, not a trend; if a score moves the wrong way after a change, that is the regression signal.

**What to check:**
- `largest-contentful-paint` numeric value, under 2.5s passes
- `cumulative-layout-shift` numeric value, under 0.1 passes
- `total-blocking-time`, flag anything over 200ms
- The accessibility category score as a cross-check against the manual checkpoint gates

**What to ignore:**
- A single outlier run on a cold cache, run twice if the first result looks unusually bad
- Lighthouse's own "best practices" category where it conflicts with a decision already justified in the ledger (an external font CDN flagged as a practice issue, for example, when the ledger already named the font choice as measured)

---

## axe (`axe-core` / browser extension)

**Best for:** Automated accessibility violations that the manual checkpoint gates (`acc_01` through `acc_06`) might miss on a fast read: ARIA misuse, missing form labels, duplicate IDs, landmark structure.

**Usage tips:**
- Browser extension or `npx @axe-core/cli <url>` for a scriptable pass.
- Run once per major template or page type, not once per page, once the pattern is clean on one instance it is clean everywhere that reuses it.

**What to check:**
- Critical and serious violations block ship
- Moderate violations get noted in the gate report with a reason if not fixed

**What to ignore:**
- Minor/best-practice flags that conflict with a deliberate, ledger-justified decision

---

## impeccable (optional, named not vendored)

**Best for:** AI-slop visual pattern detection (gradient text, generic cards, bounce easing), the fixed buzzword list, em-dash saturation, and broken-image regex. If you have it installed, run it for these, this skill's own checks do not duplicate them.

**Usage tips:**
- `npx impeccable detect` for the deterministic pass.
- `/impeccable audit` for its LLM-guided accessibility/performance/responsive judgment pass, complementary to, not a replacement for, the Lighthouse numbers above.

**What to check:**
- Its full rule catalog (buzzword phrases, visual anti-patterns, contrast, typography)

**What to ignore:**
- Treating its prose guidance on Core Web Vitals as a measurement, it is reasoning guidance for the agent, not an instrumented number. Use Lighthouse for the actual figures.

---

## Manual viewport sweep (your own browser tool)

**Best for:** Catching what no automated check can: does this actually look right, does the layout hold at an in-between width, does the reduced-motion pass feel broken or simply calm.

**Usage tips:**
- Fixed sequence every time: 375, 768, 1280, 1920, then a `prefers-reduced-motion: reduce` pass at 1280.
- Screenshot, don't just resize and glance, a saved frame is comparable across runs and across reviewers.
- Tab through the page at each width and confirm focus order still makes sense; a layout change can silently break tab order even when it looks fine visually.

**What to check:**
- Any component that reflows awkwardly between breakpoints, not just at the named widths
- Text that overflows its container at any width
- Whether the reduced-motion pass removes all motion or just slows it, slowing is not honouring the preference

**What to ignore:**
- Pixel-perfect alignment obsession at an in-between width nobody actually uses (319px, for example); the named widths are the ones that matter

---

## Cross-Source Convergence Signals (as of December 2026)

- **Performance:** A static landing page with no video background should clear LCP under 2s easily. If it does not, the ledger likely has an unaccounted-for asset (an unoptimized hero image, a blocking font load).
- **SEO:** Pages missing `og:image` are the single most common gap found across audits, because it has no visible effect until someone shares the link and sees a blank card.
- **Placeholder copy:** Almost always survives in a testimonial or case-study section, rarely in the hero, because the hero gets the most editing attention and supporting sections get the least.
- **Viewport breaks:** Pricing tables and navigation are the two component types most likely to break between 768px and 1280px, the range teams test least because it is neither clearly mobile nor clearly desktop.
