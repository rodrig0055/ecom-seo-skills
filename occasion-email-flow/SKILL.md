---
name: occasion-email-flow
description: Build a birthday and anniversary reminder email flow from past delivery dates, the flow that out-converts a normal send several times over.
---

# Occasion email flow

Use when a store delivers gifts (flowers, cakes, hampers) and keeps delivery dates and occasions on orders.

## Why it works
A normal newsletter goes to everyone on the same day. This one goes to one person on the one week they are about to need a gift. In our case it converts about 4.5 to 5x the same people's normal rate.

## Build it
1. **Audience:** past orders tagged birthday or anniversary, 1 to 4 years back. The occasion date D is the yearly return of that delivery date.
2. **Sequence:**
   - Email 1 at D-7: the reminder.
   - Email 2 at D-2: the nudge.
   - Email 3 at D-1: only to people who did not open email 2. Put the discount code here and nowhere else.
   - A click on any email ends the sequence for that person.
3. **Copy:** say "you celebrated this day with us before", never "last year". You don't know which year.
4. **Products:** check what converters actually buy, not what the email features. Feature that.
5. **Links:** test every product link before launch and monthly after. Dead product links in live automations are common and silent.

## Check before you call it done
- The audience is mostly lapsed customers: this is a win-back flow too. Don't exclude them.
- Most buyers never click: they remember and order directly. Measure orders in the window, not clicks.
- Every node has a body. An empty email in the middle of a flow sends nothing and errors nowhere.
