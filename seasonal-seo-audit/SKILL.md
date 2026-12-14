---
name: seasonal-seo-audit
description: Audit every page for a big season (Christmas, Valentine's, Mother's Day) weeks before it starts: metas, redirects, orphan pages, unpublished best-sellers and blogs with no product links.
---

# Seasonal SEO audit

Use 6 to 8 weeks before a big season.

## Steps
1. **List every seasonal URL** from all sitemaps plus Search Console (pages that got seasonal impressions last year).
2. **Fetch each one** and record: status code, redirect target, rendered title and description, canonical, product count.
3. **Flag:**
   - Hub and category pages with no meta of their own (sitewide default description).
   - Redirects that answer 301 or 302 with **no Location header**: they render "Page Not Found" and act as soft 404s.
   - Live seasonal hubs that are in no sitemap and get no internal links (orphans).
   - Near-identical copy on two of your own domains.
   - Broken links inside blog posts (admin URLs pasted into content are common).
4. **Check last year's best-sellers are published.** Many are switched off after the season and nobody switches them back on in time.
5. **Check the biggest seasonal blog posts link to products.** Read the raw HTML: relative links ("../../product/x") are easy for a regex to miss.
6. **Write the fix list by impact,** apply it, keep backups, and re-audit 3 weeks later.

## Rules
- Verify every finding in the live page before reporting it. Audit tools and regexes get things wrong.
- Unpublished product pages that still return 200 with "In stock" schema and an Add to Cart button are a platform bug worth raising: people can still order them.
