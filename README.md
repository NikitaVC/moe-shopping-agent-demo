# Moe Shopping Agent

Moe helps you decide whether a piece is worth buying based on the clothes you already own. Instead of starting with a search box, start with a question: **“Will this actually work with my wardrobe?”**

## Grok Build Vienna · Best Overall AI Agent

This repository contains the documentation and walkthrough for the live demo. The existing Modern product and its backend are not distributed here.

### Demo: buy, wait, or skip

1. Start with a synthetic wardrobe and one candidate item.
2. Ask Moe whether the candidate adds something useful. Moe checks whether it overlaps with an item already owned and what outfits it would make possible.
3. Show a recommendation, the reason, and one outfit using existing pieces where possible.

**Example prompt:** “I already own a navy blazer. Would this nearly identical one give me any outfits I can't make today?”

**What to look for:** Moe should be willing to say **skip** if the new blazer adds no useful option, explain why, and suggest an outfit with the one already owned. This is the intended demo scenario, not a benchmark result.

### What stays private

No Modern source code, production credentials, real wardrobe photos, or customer data are included. The team will demonstrate the experience live.
