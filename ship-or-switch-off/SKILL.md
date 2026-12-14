---
name: ship-or-switch-off
description: Decide whether an AI feature is ready for the team using it, by testing it on all their real files, not the demo.
---

# Ship or switch off

Use before you give an AI feature to the people who will rely on it.

## Steps
1. **Collect the real inputs your users send,** not the test set you built it on. For a design tool, the actual files designers made.
2. **Run the feature on all of them, side by side with the original.** Run it 2 or 3 times: AI output varies run to run.
3. **Judge every change on the whole set,** not the case you were fixing. Fixes for one case often break another.
4. **Ask: can the user trust the output without checking it?** If they must check every piece, a half-right result is worse than doing it by hand.
5. **If not, switch it off and keep the code.** Turn it back on when it passes on the real set.

## In our case
A tool that split flat banners into editable layers split 20 of 20 test banners. On real designer files, 9 of 11 came out right. We switched it off: for a designer, 2 of 11 means checking every file.
