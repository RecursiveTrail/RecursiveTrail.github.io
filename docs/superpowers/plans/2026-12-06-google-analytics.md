# Google Analytics Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Load GA4 (`G-70KQ857ZNR`) on every page and fire key click/submit events with no consent banner.

**Architecture:** gtag snippet in `BaseLayout`; measurement ID in `site.json`; delegated click listener for `data-analytics-*` attributes; contact submit event fired from the existing form script after validation passes.

**Tech Stack:** Astro, GA4 gtag.js, TypeScript in client scripts

## Global Constraints

- Measurement ID: `G-70KQ857ZNR` (verbatim)
- No cookie/consent UI
- Events: `hero_cta`, `project_cta`, `project_secondary`, `nav_click`, `contact_submit` (+ default `page_view`)

---

### Task 1: Config + gtag + click delegation

**Files:**
- Modify: `src/content/site.json`
- Modify: `src/layouts/BaseLayout.astro`
- Modify: `src/components/sections/Hero.astro`
- Modify: `src/components/Header.astro`
- Modify: `src/components/sections/Projects.astro`
- Modify: `src/components/sections/Contact.astro`

- [x] **Step 1:** Add `seo.gaMeasurementId`: `"G-70KQ857ZNR"` to `site.json`
- [x] **Step 2:** In `BaseLayout.astro`, inject async gtag.js + `gtag('config', id)` when ID is set; add delegated click listener for `[data-analytics-event]`
- [x] **Step 3:** Annotate Hero CTA, Header logo/nav, Projects primary/secondary links with data attributes
- [x] **Step 4:** On Contact form submit after validation passes, call `gtag('event', 'contact_submit')`
- [x] **Step 5:** Smoke-check locally that gtag requests fire and attributes are present in HTML

---
