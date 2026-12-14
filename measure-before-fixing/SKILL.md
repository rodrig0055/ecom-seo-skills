---
name: measure-before-fixing
description: Measure an app or site's speed baseline before changing any code, so every fix is judged against a number.
---

# Measure before fixing

Use before any performance work on an app or storefront.

## Steps
1. **Pick the moments that matter to a shopper:** time until products show on the home screen, product page name and price, product photo, cold and warm start.
2. **Run each 10+ times on a slow device or emulator,** not your own fast phone. Record median and p90.
3. **Count failures, not only times:** how many launches got stuck on the splash screen, how many frames stuttered while scrolling.
4. **Write the baseline down with the build number.**
5. **After the fix, run the same test on the new build.** If the number doesn't move, the fix didn't work, however it feels.

## In our case
Home screen products took 7.2 seconds (median) on a slow test phone, and 3 of 30 launches never got past the splash screen. That's the number every fix now has to beat.
