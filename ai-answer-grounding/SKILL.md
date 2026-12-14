---
name: ai-answer-grounding
description: Check whether an AI assistant's answer was actually built from your page, by matching runs of words between the answer and the page text.
---

# AI answer grounding

Use after you track AI answers for your buying questions and want to know if assistants read your pages or only name you.

## Steps
1. **Save the full answer text and the cited URLs** for each question, for each assistant.
2. **Fetch every cited page** and extract its main text.
3. **Match 4-word runs** between the answer and each page. Assistants paraphrase, so 6-word runs find almost nothing; 4 words catches real reuse without matching common phrases.
4. **Split results three ways:** cited and grounded (your words in the answer), cited but not grounded (linked, not used), grounded but not cited.
5. **Check facts the answer states about you** (prices, delivery areas, payment methods) against a saved list of verified brand facts. Wrong facts point to the page the assistant trusted.
6. **Decide only with enough data.** Wait for ~30 answers with the read and cited split before building optimizers on top.
