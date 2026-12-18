# How Moe picks a piece for an outfit

[Русская версия](ALGORITHM.md) · [One-page summary (PDF)](Moe-Vienna-Ranking.pdf) · [Moe by Modern](README.md)

> “Which sweater should I buy to go with my charcoal trousers and black loafers?”

This shopper often chooses blue. Two sweaters match the request. Why might Moe suggest burgundy?

This guide uses a teaching model for Grok Build Vienna. All garments, points and votes below are fictional. The equations illustrate the decision. Production weights and thresholds are omitted.

## From request to recommendation

Moe starts with an outfit from the shopper’s wardrobe. If the shopper asks what to buy, the outfit becomes the reference for comparing products.

1. **Search** finds available products that meet the shopper’s category, market and explicit constraints. A query vector helps find listings that use different words. When someone is already browsing a category, a hint can start from the products on screen.
2. **Wardrobe context** keeps the trousers and loafers fixed while comparing the two sweaters. Catalogue and wardrobe items share a vocabulary. When a listing shows a full look, the colour of the model’s trousers belongs to the trousers.
3. **Outfit scoring** considers how the pieces work together and what the shopper tends to like. Style Studio uses outfit compatibility to plan a day from available clothes. Weather and what can be worn that day also matter there.
4. **A hint** needs a clear reason, such as “Goes with your trousers.” If the evidence is weak or no compatible outfit emerges, Moe can stay quiet and leave the catalogue order intact.

**How feedback helps.** Shared garment features let Moe compare items for a new shopper. Saves, confirmed wears and explicit choices can refine that shopper’s personal order over time. One view provides limited evidence. Choosing A for one outfit gives little reason to rule out B forever.

## Three calculations

### 1. How close is a listing to the request?

For nonzero query and product vectors $q$ and $x$ in the same embedding space, cosine similarity is

$$
\operatorname{sim}(q,x)=\frac{q\cdot x}{\lVert q\rVert_2\,\lVert x\rVert_2}
$$

For $q=(1,0)$ and $x=(3,4)$ the result is $3/5=0.6$. This measures semantic similarity. Deciding whether the sweater works with the trousers requires outfit context.

### 2. How does an earlier preference change over time?

$$
w(s)=w_0\,2^{-s/H}
$$

$w_0$ is the initial weight of an event. $s$ counts subsequent relevant sessions. $H>0$ is the number of such sessions it takes to halve the weight. After $2H$ a quarter remains. Browsing only shoes does not age a knitwear preference. Time away from the app has no effect on its own.

### 3. Which addition works best with the wardrobe?

Hold the wardrobe pieces $W$ fixed. For each eligible product $i$ in the nonempty candidate set $C$, add the contributions from personal taste $T$, overall composition $O$ and pairwise compatibility $P$. The points already include their weights. The highest-scoring product is a winner $i^*$.

$$
S(i,W)=T(i)+O(i,W)+P(i,W),\qquad i^*\in\arg\max_{i\in C} S(i,W)
$$

| Sweater | Taste $T$ | Outfit $O$ | Pairs $P$ | Total $S$ |
|---|---:|---:|---:|---:|
| Navy | 37 | 19 | 8 | 64 |
| Burgundy | 33 | 25 | 12 | **70** |

**Burgundy wins by six points.** It trails by four on personal taste and gains ten on compatibility with the trousers and loafers. Points express relative order. They do not predict the probability of purchase.

Layering can also change the result. In an experimental comfort check, a bulky knit can lower the score of a fitted blazer. With a fine knit the same blazer deserves a fresh assessment. A photo alone cannot confirm comfort.

## How to evaluate the order

Freeze each prediction before showing the pair. Keep evaluation products out of training. Assume one prediction per pair. Let $A$ and $B$ count single choices, $D$ count “both”, $N$ count “neither” and $K$ count correct predictions among single choices.

| Question | Formula | Example with 10 pairs |
|---|---|---|
| Did Moe pick the favourite when there was one? | $K/(A+B)$ | $4/6 \approx 67\%$ |
| Was the first item acceptable? | $(K+D)/(A+B+D+N)$ | $(4+2)/10=60\%$ |
| Was at least one item acceptable? | $(A+B+D)/(A+B+D+N)$ | $(6+2)/10=80\%$ |

Here six pairs have a favourite, two have both items accepted and two have both rejected. “Both” earns exactly one hit for the first item. Neither “both” nor “neither” establishes an order between the items. With no single choices, favourite accuracy is undefined.
