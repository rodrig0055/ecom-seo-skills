---
name: ad-connections-audit
description: List every ad and analytics account a brand has, what is connected where, and what points at the wrong account.
---

# Ad connections audit

Use before trusting any AI agent or dashboard that reads ad data.

## Steps
1. **List every account that exists:** Meta ad accounts, pages, Instagram accounts, Google Ads accounts and managers, analytics properties. Pull them from each platform, not from memory.
2. **List every connection your tools use:** which ID each integration reads.
3. **Join the two lists.** Mark each account: connected, not connected, or connected to the wrong ID.
4. **For each gap, write the exact fix:** who needs to grant access, in which screen, with which role.

## What you find
Usually nothing has errored. Every sync ran fine last night. The gaps are accounts that were never connected, and one connection that quietly points at the wrong ad account. Clean data, wrong source.
