---
name: low-ctr-titles
description: Fix e-commerce pages that rank on page 1 but get almost no clicks, starting with missing metas and titles cut off in the search result.
---

# Low CTR titles

Use when Search Console shows a page with lots of impressions, a decent position and a tiny click rate.

## Steps
1. **Find the pages.** In Search Console, last 90 days: pages with high impressions, average position under ~10, and a click rate far below the others at that position.
2. **Look at what Google actually shows,** not what the CMS stores. Fetch the page and read the rendered `<title>` and meta description.
3. **Check for a missing meta first.** Category and subcategory pages often have no meta of their own and fall back to "Name | Brand" plus the sitewide default description. That alone kills clicks.
4. **Check for truncation.** If the platform appends " | Brand" or cuts titles at a fixed length, a stored title like "Roses | Brand | Same-Day Delivery" renders as a broken half sentence. Write titles that fit with no brand in them.
5. **Rewrite for the searcher:** the product + what they care about (delivery area, same-day, payment options) in the title; specifics in the description.
6. **Back up the old metas before you change anything,** then note the date.
7. **Re-check the click rate 3 to 4 weeks later** against the same window before. Don't touch the same metas again in between.

## In our case
Rose searches had about 200,000 impressions in 90 days at a 0.25% click rate. Google's main roses page was a subcategory with no meta of its own, and the homepage title was cut off mid-word.
