# Moe by Modern

**What should I buy that I can wear tomorrow with clothes I already own?**

Imagine laying your trousers and shoes on the bed. You hold up two sweaters. You usually pick navy, but the burgundy one pulls the outfit together. Moe does that comparison with your wardrobe before recommending a purchase. If you already have what you need, Style Studio can build the outfit from your clothes.

[Ranking and architecture](ALGORITHM.en.md) · [На русском](ALGORITHM.md) · [One-page PDF](Moe-Vienna-Ranking.pdf) · [Example data](worked-example.json)

![Two sweaters beside the shopper’s trousers and loafers. Burgundy wins 70 to 64.](ranking-preview.jpg)

## Why the second sweater wins

In this fictional example, four sweaters match the request. One is over €120 and one is sold out. Of the two left, navy matches the shopper’s taste more closely. Burgundy gains ten points from the outfit and gives up four on taste.

| What Moe compares | Navy | Burgundy |
|---|---:|---:|
| Personal taste | **37** | 33 |
| Whole outfit | 19 | **25** |
| Pairings with trousers and loafers | 8 | **12** |
| **Total** | **64** | **70** |

**Try changing one thing.** Download the [English demo](Moe-ranking-lab.en.html) or [русскую версию](Moe-ranking-lab.html) with GitHub’s **Download raw file** button and open it in a browser. It works offline. Give navy six extra points for a tie, seven for a win, or select **Blue only** to remove burgundy before scoring.

## From the shopper’s history to one hint

A save or a confirmed wear contributes evidence about features of that garment. The personal affinity score for an eligible item combines five groups of signals with stated preferences and price fit.

$$
A = \alpha_S S + \alpha_F F + \alpha_C C + \alpha_K K + \alpha_B B + E + P_{\mathrm{price}}
$$

Here **S** is style, **F** shape, **C** colour, **K** category, **B** brand and **E** explicit preferences. The coefficients control how much each group contributes. In the example we keep just style and colour. Navy earns 40 × (0.95 + 0.90) / 2 = **37** taste points. Add 19 for the outfit and 8 for pairings to get **64**. For a different pair of trousers, Moe would reassess the outfit and pairings.

## How the product uses the result

- **Chat** finds products that meet the request, then orders the shortlist using personal preferences and variety.
- **Catalogue** checks visible products against the wardrobe. Moe can highlight one card and explain what goes with it. The grid keeps its order.
- **Style Studio** uses the shopper’s clothes, preferences, plans and weather to suggest an outfit or a swap.

The [walkthrough](ALGORITHM.en.md) follows the data from search vectors through personal affinity to an outfit score. It also shows how to count “both” and “neither” when evaluating two recommendations.

This public Grok Build Vienna repository contains documentation and a self-contained teaching example. Its products, scores and weights are fictional. Production code, parameters and customer data stay private.
