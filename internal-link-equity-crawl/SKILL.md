---
name: internal-link-equity-crawl
description: Crawl a storefront and score how link equity flows between its pages, to find sitewide links leaking off-site and pages nothing links to.
---

# Internal link equity crawl

Use when you want to know which pages your own site pushes, and where it leaks.

## Steps
1. **Crawl with rendering on and a wait.** Product grids on many storefronts are loaded by JavaScript after the page arrives. Without a ~6 second wait the crawl sees empty grids and decides categories link to no products.
2. **Record every internal link with its position** (header, footer, body, grid, related products).
3. **Score pages** with an internal PageRank over that graph, counting links that leave the site as lost equity.
4. **Flag:**
   - Sitewide header or footer links pointing to another domain (often an old domain that redirects). In our case one footer block sent 13.5% of the site's internal equity off-site.
   - Pagination links that are malformed on page 1 only.
   - 301/302 responses with no Location header.
   - Important pages with almost no internal links.
5. **Check backlinks on top pages.** A page with thousands of referring domains from one spam network has no real equity.
6. **Re-run with a compare after fixes ship,** and again 2 to 4 weeks later.

## Rule
Compare absolute values between runs, not shares. A fix that stops a leak makes every other page's share look smaller.
