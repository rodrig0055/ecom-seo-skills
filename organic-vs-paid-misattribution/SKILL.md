---
name: organic-vs-paid-misattribution
description: Check whether a jump in GA4 organic sales is real SEO growth or paid traffic losing its click ID and getting counted as organic.
---

# Organic vs paid misattribution

Use when GA4 organic transactions suddenly jump and paid search drops by about the same amount.

## Steps
1. **Chart organic and paid search transactions per day.** If one steps up on the same day the other steps down, and their sum stays flat, suspect attribution, not growth.
2. **Find the day.** Match it to a site release.
3. **Compare GA4 organic sessions with Search Console clicks** for the same months. They should roughly match. If GA4 organic is far above GSC clicks, GA4 is counting visits Google search didn't send.
4. **Reproduce it.** Open a landing page with `?gclid=test` on a slow, throttled mobile profile, with google.com as the referrer. Check the first GA4 page_view: if the gclid is gone from the URL, the visit is counted as organic. Fast desktops often keep it (a race), so test slow.
5. **Look for code that rewrites the URL** on load (history.replaceState, redirects that drop query strings).
6. **Until it's fixed, estimate organic** as its share of organic + paid before the break, times the combined total now.

## In our case
GA4 showed organic sales up almost 3x year on year. The real figure was about a third of that. A homepage change rewrote the URL on load and dropped the ad click ID on slow phones, so paid looked about 50% worse than it was.
