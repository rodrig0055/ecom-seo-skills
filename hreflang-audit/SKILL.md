---
name: hreflang-audit
description: Audit hreflang across a store that sells in several countries or languages, checking the rendered page and the raw HTML.
---

# Hreflang audit

Use for stores with more than one country site or language version.

## First, decide the target
- Which sites are true equivalents (same products, another country or language)? Only those belong in one hreflang cluster.
- A brand that sells different products elsewhere is not an equivalent. Give it self-canonicals and no hreflang.
- Shared product slugs across countries are often a coincidence, not a translation.

## Steps
1. **Fetch each site's homepage, a category, a product and a blog post** in a real browser and as raw HTML. Some platforms change canonical and lang by session cookie, so test without cookies too.
2. **For each page check:** a self-reference, return tags on every alternate, one x-default, consistent codes (don't mix `th` with `en-ph`).
3. **Check the sitemaps** robots.txt declares. `/sitemap.xml` returning the app's HTML shell with status 200 is a soft 404.
4. **Check sitemap URLs don't redirect.** Listing redirecting URLs is not a duplicate problem, but it wastes crawl and confuses the cluster.
5. **Write the fix as a target table:** site, language code, x-default, where tags live (HTML head or sitemap).

## Common bugs
A country site missing from every cluster, including its own. A language version whose tags all point at itself. Two pages on one domain disagreeing about which domain is x-default.
