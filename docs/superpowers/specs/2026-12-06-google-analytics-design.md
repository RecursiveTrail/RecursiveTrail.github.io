# Google Analytics (GA4) — Design Spec

Date: 2026-12-06  
Status: Approved  
Product: Recursive Trail marketing site (`recursivetrail.com`)

## 1. Goal

Add GA4 page views and key click/submit events so we can see which CTAs and projects get traction. No consent banner.

## 2. Non-goals

- Cookie / consent UI
- Partytown or third-party analytics wrappers
- Cross-domain tracking for project subpaths beyond this site’s own pages
- Server-side / Measurement Protocol events

## 3. Measurement

- Property stream Measurement ID: `G-70KQ857ZNR`
- Store the ID in `src/content/site.json` under `seo.gaMeasurementId` (or equivalent) so layout can read it from content.

## 4. Approach

**GA4 gtag + delegated click tracking**

1. Inject the official gtag.js snippet and `gtag('config', MEASUREMENT_ID)` in `BaseLayout.astro` `<head>`.
2. Mark interactive elements with data attributes:
   - `data-analytics-event` — event name
   - `data-analytics-label` — human-readable label (optional)
   - Extra params as needed via `data-analytics-project` (project name) for project links
3. One client script (inline in layout or a small `src/scripts/analytics.ts` loaded once) listens for `click` (and contact form `submit`) via event delegation on `document`, reads closest `[data-analytics-event]`, and calls `gtag('event', name, params)`.

## 5. Events

| Event name | Where | Params |
|---|---|---|
| `page_view` | Automatic via gtag config | (default) |
| `hero_cta` | Hero primary CTA | `link_text`, `link_url` |
| `project_cta` | Project primary link | `project_name`, `link_text`, `link_url` |
| `project_secondary` | Project secondary link | `project_name`, `link_text`, `link_url` |
| `nav_click` | Header nav / logo home | `link_text`, `link_url` |
| `contact_submit` | Enquiry form submit (after client validation passes) | — |

## 6. Files to touch

- `src/content/site.json` — add measurement ID
- `src/layouts/BaseLayout.astro` — gtag snippet + analytics listener
- `src/components/sections/Hero.astro` — data attributes
- `src/components/sections/Projects.astro` — data attributes
- `src/components/Header.astro` — data attributes
- `src/components/sections/Contact.astro` — fire `contact_submit` on successful validated submit (or data attribute on form + submit listener)

## 7. Privacy / loading

- Load GA for all visitors (no banner).
- Scripts remain async/deferred as in Google’s standard snippet so they do not block first paint.
- Note: UK/EU visitors are tracked without prior consent; owner accepts PECR/GDPR risk vs a consent banner.

## 8. Verification

- Local or production: open DevTools Network, confirm requests to `google-analytics.com` / `googletagmanager.com`.
- Click each instrumented control; confirm events in GA4 DebugView (or Realtime) when the ID is live.
