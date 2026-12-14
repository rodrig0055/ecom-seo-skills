---
name: site-search-synonyms
description: Map what shoppers type into your site search to the right category, using real search terms from analytics, misspellings included.
---

# Site search synonyms

Use when your store's internal search redirects terms to categories, or should.

## Steps
1. **Get search terms from analytics, not your database.** In GA4, the `searchTerm` dimension, last 90 days. In-house tracking pipelines die quietly; check the event count by month before trusting it.
2. **Normalise:** lowercase, trim spaces. GA4 treats "Roses" and "roses " as different terms.
3. **Group by the category the shopper meant.** Include plurals, misspellings and short forms: if "lilies" maps to the lilies page, "lillies", "lilly" and "lily" must too. Matching is usually exact per listed term.
4. **Check each redirect is live on every brand or site** that shares the table. A redirect can be on for one site and off for another.
5. **Look at terms with no redirect and high volume:** they show categories shoppers expect and you don't have, or name differently.
6. **Re-run monthly.**
