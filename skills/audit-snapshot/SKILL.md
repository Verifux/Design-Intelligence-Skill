---
name: design-intelligence-audit-snapshot
description: "Crawling audit and multi-viewport snapshot gate (S3/S4). Deterministic checks for placeholder copy, missing SEO metadata, and page weight, plus a measured performance pass and a repeatable screenshot sweep across real viewports. Covers the gaps the manual checkpoint gates and visual-pattern tools don't catch. Use after structure is built, before the jury score."
allowed-tools: Bash, Read, Glob, Grep
---

# Design Intelligence: Audit and Snapshot Gate

## What this does

Four deterministic checks plus one repeatable procedure, run against a built page before it reaches jury scoring. These are the gaps that neither the manual checkpoint gates in `evidence-led-frontend` nor a visual-pattern tool like `impeccable` cover: placeholder copy, SEO metadata, measured performance, and a documented multi-viewport sweep. All four are commands you can actually run, not prose to reason about.

**What this is not for**: AI-slop visual patterns (gradient text, generic cards, buzzword copy), broken-image regex, or contrast/typography rules. If you have `impeccable` installed, run `npx impeccable detect` for those; it already covers them well, and this skill does not duplicate it. This skill is standalone either way, these four checks work with nothing else installed.

---

## 1. Placeholder-copy detection

Fetch to a file first, then grep it. Piping `curl` straight into `grep` is unreliable in some sandboxed shells, fetching to a file is the robust pattern:

```bash
curl -s <url> -o /tmp/audit-snapshot.html
grep -riE "lorem ipsum|your headline here|insert (text|copy) here|placeholder (text|copy)|jane doe|john doe|test user|lorem\b" /tmp/audit-snapshot.html
```

For a pre-render check against source files instead of a live URL, grep the file paths directly in place of `/tmp/audit-snapshot.html`.

Also check for unreplaced example data in testimonial, customer-logo, or case-study sections specifically: `example.com`, `Company Name`, `[Name]`, `XX%` or `XXX` as a stand-in statistic. A hit here is always a hard fail. There is no acceptable reason for lorem ipsum or an unreplaced bracket to ship.

## 2. SEO metadata check

Reuse the same fetched file and grep for the required tags:

```bash
grep -oE "<title>.*</title>|<meta name=\"description\"[^>]*>|<meta property=\"og:title\"[^>]*>|<meta property=\"og:description\"[^>]*>|<meta property=\"og:image\"[^>]*>|<link rel=\"canonical\"[^>]*>" /tmp/audit-snapshot.html
```

Flag anything missing. A `<title>` under 10 characters or over 70, or a missing `og:image`, is a soft fail, note it in the gate report. A fully missing `<title>` or description is a hard fail.

## 3. Performance measurement

If Lighthouse is available, run it headless and read the real numbers rather than reasoning about them:

```bash
npx --yes lighthouse <url> --output=json --output-path=/tmp/lh-report.json --quiet --chrome-flags="--headless" 2>/dev/null
cat /tmp/lh-report.json | grep -oE '"largest-contentful-paint":\{[^}]*"numericValue":[0-9.]+|"cumulative-layout-shift":\{[^}]*"numericValue":[0-9.]+'
```

Thresholds: LCP under 2.5s passes, 2.5 to 4s is a soft fail, over 4s is a hard fail. CLS under 0.1 passes, over 0.25 is a hard fail.

If Lighthouse isn't available, fall back to a page-weight and response-time check, and say plainly in the gate report that full metrics need Lighthouse:

```bash
curl -s -o /dev/null -w "HTTP %{http_code} | %{size_download} bytes | %{time_total}s total\n" <url>
```

A page over 3MB transferred, or a response over 2 seconds, is worth flagging even without the full Lighthouse numbers.

## 4. Multi-viewport screenshot sweep

A named, repeatable sequence using the agent's own browser tool (preview_resize/preview_screenshot or equivalent). Run it in this order every time, so results are comparable run to run:

1. **375px** (mobile), screenshot the first viewport and any section with a layout-sensitive component (nav, pricing table, form).
2. **768px** (tablet), same sections.
3. **1280px** (laptop), same sections.
4. **1920px** (wide desktop), same sections, check nothing stretches unbounded.
5. **`prefers-reduced-motion: reduce`** pass at 1280px, confirm entrances and transitions respect it (no motion plays, content is simply present).

Look at the actual screenshots at each step, don't just confirm the resize call succeeded. This is the "snapshot" half of this skill's name: a reproducible visual record at each step, not a one-off glance at whatever viewport the editor happens to be open at.

---

## Output contract

Same shape as evidence-led-frontend's gate report, appended as its own section:

```
## Audit & Snapshot Gate

| Check | Result | Detail |
|---|---|---|
| Placeholder copy | PASS/FAIL | what was found, if anything |
| SEO metadata | PASS/FAIL/PARTIAL | which tags present/missing |
| Performance | PASS/FAIL/PARTIAL | LCP/CLS values, or page weight if Lighthouse unavailable |
| Viewport sweep | DONE/INCOMPLETE | which viewports checked, any layout breaks found |
```

Report what you could not check and why (no Lighthouse installed, no live URL yet, etc). An unchecked row reported honestly is better than a row marked PASS on an assumption.

---

## When to use this

Run after S2 build (or at the start of S3 for an existing site), before `/design-intelligence-jury`. The sequence is: checkpoint gates (binary) → this audit/snapshot gate (deterministic) → jury score (quantitative). All three catching the same issue is the strongest possible signal to act on it.
