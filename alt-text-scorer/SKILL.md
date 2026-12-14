---
name: alt-text-scorer
description: Rewrite product image alt text until it matches the photo, scored by a multimodal embedding, for a fraction of a cent per image.
---

# Alt text scorer

Use when a catalog has thousands of placeholder alts like "[product name] - Standard".

## Method
1. **One vision call per image:** describe the photo once. The photo never changes, so don't pay for vision again.
2. **Text-only rewrite rounds:** a cheap model rewrites the alt from that description.
3. **Score each candidate against the image** with a multimodal embedding (image vs text similarity). Stop when it reaches your target.
4. **Keep the human alt when it wins.** On products with real human-written alts, rewrites often don't beat them.

## What scores well
- Exact nouns: "sliced strawberries", "rosemary sprigs". Hedging ("strawberry-like") scores lower.
- Precision beats length.

## Calibrate before you set a target
Raw cosine similarity is not a percentage. Score a few images and texts you know (a blank, a wrong description, a great one) and set the target from that range.

Full tool: github.com/rodrig0055/alt-text-optimizer
