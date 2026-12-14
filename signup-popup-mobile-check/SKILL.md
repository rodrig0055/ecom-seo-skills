---
name: signup-popup-mobile-check
description: Check whether your newsletter signup popup actually opens and submits on phones, the silent leak behind a sudden drop in signups.
---

# Signup popup mobile check

Use when newsletter signups drop and nobody changed the campaign.

## Steps
1. **Chart signups by month and by device.** A drop that hits mobile only is a bug, not a trend.
2. **Open the site on a real phone and a small emulated screen** (iPhone SE size and a cheap Android). Try to see, scroll, type in and submit the popup.
3. **Look for:** a popup taller than the screen with the button off-view, a close button covering the input, the keyboard pushing the form away, a script that never loads on mobile, a cookie banner stacked on top.
4. **Check the form actually posts:** watch the network request and confirm the address lands in the list.
5. **Write the fix as a patch with before and after screenshots** so the web team can ship it without a meeting.

## In our case
Signups fell about 88% from one month to the next. Phones couldn't open the popup properly. Nobody had looked, because desktop worked fine.
