# How Moe ranks a purchase for an outfit

[Русская версия](ALGORITHM.md) · [One-page summary (PDF)](Moe-Vienna-Ranking.pdf) · [About the demo](README.md)

> “I have charcoal trousers and black loafers. Which sweater should I buy to wear with them?”

**The short answer.** In this example navy is the familiar choice and scores 64 points. Burgundy scores 70. Navy fits the shopper’s usual taste more closely. Burgundy works better with these particular trousers and shoes. Below you can check each contribution and see what would change the result.

This Grok Build Vienna walkthrough describes how the product makes decisions. All products, vectors, feature values, coefficients and votes in the worked example are fictional. Production parameters and customer data remain private.

## 1. Which decision is Moe making?

| What the shopper does | What Moe compares | What the shopper sees |
|---|---|---|
| Plans an outfit in Style Studio | Combinations of available wardrobe pieces, taking the day’s plans and weather into account | An outfit and possible swaps |
| Asks for a sweater in chat | Products that satisfy the request and its constraints | A shortlist ordered for relevance, taste and variety |
| Browses a category | Visible products paired with clothes the shopper owns | A hint on one card, or the usual grid without a hint |

We will first find suitable sweaters and then compare their usefulness for one outfit. When a category is already open, Moe can start from the products on screen. A hint leaves the catalogue order intact.

### How the data moves

~~~mermaid
flowchart TD
    C["Catalogue · listing, photo, price, stock"] --> X["Garment features and search vector"]
    Q["Request and constraints"] --> R["Retrieval and filters"]
    X --> R
    H["Saves, wears, choices and stated preferences"] --> T["Personal profile"]
    T --> A["Taste affinity A"]
    X --> A
    R --> L["Chat ranking"]
    A --> L
    L --> M["Product shortlist"]
    V["Visible category cards"] --> D["Evaluate combinations"]
    A --> D
    W["Wardrobe"] --> D
    D --> G["One hint or none"]
    W --> S["Style Studio · outfits and swaps"]
    T --> S
    P["Plans and weather"] --> S
~~~

Garment attributes such as colour and cut are shared. Each shopper has a separate history. Two people can see the same card and get different taste scores and outfit suggestions. A new piece in the wardrobe can make a previously overlooked combination possible.

## 2. Which products enter the shortlist?

First identify the request and its hard constraints. Here the shopper wants an in-stock sweater up to €120. Category, price and stock determine eligibility. “I usually like blue” expresses a preference. “Only blue” changes which products qualify.

Semantic search represents a query and a product description as vectors in the same space. The description can include reliable visual evidence about the target garment. If a listing shows a sweater and trousers, the colour of the trousers should stay out of the sweater’s description.

For nonzero vectors, cosine similarity is

$$
r(q,x)=\frac{q\cdot x}{\lVert q\rVert_2\,\lVert x\rVert_2}
$$

The example uses $q=(1,0)$ and just two dimensions so you can check the calculation by hand.

| Product | Price and stock | Vector $x$ | Similarity | Eligible? |
|---|---|---|---:|---|
| A · Navy sweater | €95, available | (24, 7) | 24/25 = 0.96 | Yes |
| B · Burgundy sweater | €89, available | (4, 3) | 4/5 = 0.80 | Yes |
| C · Grey sweater | €140, available | (1, 0) | 1.00 | Over budget |
| D · Black sweater | €99, sold out | (1, 0) | 1.00 | Out of stock |

Scores for C and D are included to illustrate why even a perfect semantic match cannot override a constraint. A leads among the eligible products on similarity. The 0.96 measures how closely the descriptions match. It cannot tell us the probability of purchase.

## 3. Where does personal taste come from?

Moe uses shared garment features across the catalogue and wardrobe. Explicit requests, saves, confirmed wears and comparisons offer different evidence. A view can be curiosity. Choosing one sweater for an outfit gives little reason to rule out the other sweater forever.

For signals that lose influence over time, count later sessions relevant to the category.

$$
w(s)=w_0\,2^{-s/H}
$$

- $w_0$ is the initial weight of an action.
- $s$ counts subsequent relevant sessions. Browsing shoes alone does not age a preference for knitwear.
- $H$ is the number of such sessions that halves the initial weight.

A signal worth eight illustrative units starts at eight, drops to four after $H$ sessions and to two after $2H$. Time away from the app leaves it unchanged. With little history, the request and the outfit provide useful context. Missing history alone says nothing about dislike.

### How a history becomes a personal score A

Imagine little labels on your clothes that say “navy”, “straight cut” and “knitwear”. When you wear a piece, Moe gets a clue about those labels. If you choose between two navy sweaters, their shared colour tells us little about the choice. Differences such as cut are more informative.

For shopper $u$ and eligible item $i$, the general form of personal affinity is below. Here $A$ means affinity. The letters on the two product cards simply identify alternatives.

$$
A_u(i)=\alpha_S S+\alpha_F F+\alpha_C C+\alpha_K K+\alpha_B B+E+P_{\mathrm{price}}
$$

| Signal | What it captures |
|---|---|
| $S$ · style | Style tags shared with pieces the shopper has chosen before |
| $F$ · shape | Familiar silhouette, cut or neckline. A match cannot guarantee physical fit |
| $C$ · colour | Evidence for choosing this colour |
| $K$ · category | Interest in this type of garment |
| $B$ · brand | Previous interest in the label. Pieces in an outfit can come from different brands |
| $E$ · explicit preferences | A separate contribution for colours, styles and brands the shopper named |
| $P_{\mathrm{price}}$ · price | Closeness to the typical price of saved products in the same currency. Zero if comparable prices are missing |

For the first five groups Moe sums accumulated weights for matching traits, scales each group to the range from −1 to 1 and applies its coefficient $\alpha$. Missing traits contribute zero. Explicit preferences and price already include their weights. The resulting affinity is a ranking signal with no probability interpretation.

**How a product moves up in chat.** In an ordinary search without a reference item, Moe picks the next product by $A_u(i)-\lambda n_i$, omitting terms common to all candidates. Here $n_i$ counts already selected products of the same brand and $\lambda$ controls variety. A tie preserves retrieval order. Affordability requests, stated preferences and recent recommendations can change the order again.

**What the shopper sees.** Navy may appear first in chat. In the catalogue, burgundy may get a “Goes with your trousers” hint. In Style Studio, the same profile helps select owned pieces for the weather and the day’s plans.

## 4. How are the points assigned?

For a hint on product $i$, Moe considers compatible pairs $W$ from the wardrobe. A sweater might work with trousers and shoes. Each product gets the score of its best eligible outfit among the combinations considered.

$$
\mathrm{Score}_u(i)=\max_{W\in\mathcal W_i}\big[T_u(i)+U_u(W)+O(i,W)+P(i,W)\big]
$$

$T$ expresses $A_u(i)$ in points, $U$ preference for the owned pieces, $O$ overall composition and $P$ compatibility between pieces. These are weighted contributions. A product with no eligible combination drops out of hint selection.

**Hold the trousers and loafers fixed.** Both candidates now have the same $U(W)$, so we can omit it from the comparison. The following teaching scale explains the remaining contributions. The inputs are fictional ratings for this case. A colour name alone cannot determine them.

| Input | Meaning | A · Navy | B · Burgundy |
|---|---|---:|---:|
| $s_i$ | Match to the shopper’s preferred style | 0.95 | 0.95 |
| $c_i$ | Match to their usual colours | 0.90 | 0.70 |
| $h_i$ | Colour harmony across the whole look | 0.52 | 1.00 |
| $a_i$ | Suitability for the occasion | 1.00 | 1.00 |
| $b_i$ | Pairing with trousers, out of 30 | 18 | 27 |
| $l_i$ | Pairing with loafers, out of 30 | 14 | 21 |

On this teaching scale, taste contributes up to 40 points, the overall look up to 25 and the two pairings up to 15. The first four ratings range from 0 to 1. The last two can total 60, so we divide their sum by 60.

For the hand calculation, keep just style and colour in $A$ and weight them equally. This gives 0.925 for navy and 0.825 for burgundy. Multiply by 40 to convert to points. Taste enters the total once.

$$
A_{\mathrm{demo}}(i)=\frac{s_i+c_i}{2},\qquad T_i=40A_{\mathrm{demo}}(i)
$$

$$
O_i=25\frac{h_i+a_i}{2},\qquad P_i=15\frac{b_i+l_i}{60}
$$

| Contribution | A · Navy | B · Burgundy |
|---|---:|---:|
| Taste $T_i$ | 40 × (0.95 + 0.90) / 2 = **37** | 40 × (0.95 + 0.70) / 2 = **33** |
| Outfit $O_i$ | 25 × (0.52 + 1) / 2 = **19** | 25 × (1 + 1) / 2 = **25** |
| Pairs $P_i$ | 15 × (18 + 14) / 60 = **8** | 15 × (27 + 21) / 60 = **12** |
| Total excluding the shared term | **64** | **70** |

**Why B wins.** Navy leads on taste by four points. Burgundy gains six on the overall look and four on pairings. Its margin is $-4+6+4=6$. The similarity in step 2 already helped find the candidates. We do not add it again to this outfit comparison.

[Try the interactive example](Moe-ranking-lab.en.html) · [Inputs and four test cases in JSON](worked-example.json)

Use **Download raw file** and open the HTML locally. The slider adds illustrative points to navy after scoring so you can test how much one change matters.

## 5. What would change the result?

- **The shopper says “only blue”.** Burgundy drops out before scoring. Navy can receive the hint if it passes the remaining checks.
- **The shopper expresses a stronger preference for navy.** Adding six extra points to A’s final score would give a 70–70 tie. The first eligible option retains its place in a tie. Seven extra points give A an outright 71–70 win.
- **Jeans replace the trousers.** Reassess the full outfit and the affected pairing. The six-point advantage belonged to the original outfit.
- **The shopper wants a blazer over a sweater.** A bulky sleeve under a close-fitting armhole can reduce the score. A fine knit under the same blazer deserves a fresh assessment. Warmth alone and the companion garment in a retailer photo cannot establish tightness. Uncertain fit stays unknown.

The shopper gets a concrete reason such as “Goes with your trousers.” If the evidence is weak, Moe can skip the hint. Being first in a weak set of options is insufficient.

## 6. How does a vote turn into a test result?

Freeze the profile, both items, their display order and each version’s prediction before collecting the vote. Change only the rule being tested. Keep evaluation products out of training. Match the response to the exact items the shopper saw.

### How the paired prediction is made

In the evaluation the two candidates are fixed in advance. We compare two complete outfits. For each version we compute a margin

$$
\Delta = G(W,A)-G(W,B)+\Delta_{\mathrm{taste}}
$$

$G$ is an outfit score on a common scale, including compatibility between the pieces. The personal adjustment measures a relative preference between the two alternatives. Set it to zero for the baseline without personalisation. A positive margin predicts A, a negative margin predicts B, and zero means no favourite. A model tie earns no hit against an unambiguous vote. A display tie-break by itself does not count as predicting a favourite.

For example, A leads by 0.03 points before personalisation. The profile adds 0.05 in favour of B. The margin becomes $0.03-0.05=-0.02$, so the prediction switches to B. If the shopper chooses A, the personalised version earns zero and the baseline earns one.

### How votes are counted


Suppose **Moe put B first**. Here is how a single response counts.

| Response | Favourite correct | First item acceptable | At least one acceptable |
|---|---:|---:|---:|
| A | 0 | 0 | 1 |
| B | 1 | 1 | 1 |
| Both | Excluded | 1 | 1 |
| Neither | Excluded | 0 | 0 |

“Both” means two acceptable choices in this context. It contributes one hit for one first item. “Neither” suggests looking for new options. Both responses leave the relative order unknown.

Assume one first item per comparison. Let $D$ count single choices, $K$ correct predictions among those choices, $J$ “both” responses and $N$ “neither” responses. The total is $M=D+J+N$.

Take ten fictional pairs. Four of six clear preferences were predicted correctly. The shopper accepted both items twice and rejected both twice.

| Metric | Formula | Example with 10 pairs |
|---|---|---:|
| Favourite accuracy | $K/D$ | 4/6 ≈ **66.7%** |
| First-item acceptability | $(K+J)/M$ | (4+2)/10 = **60%** |
| At least one acceptable item | $(D+J)/M$ | (6+2)/10 = **80%** |

When $D=0$, favourite accuracy is undefined. In the example the shopper accepted at least one choice in eight pairs. In two of those pairs, Moe put the preferred item second. Those cases call for a better order. The two rejected pairs call for better candidates.

**What the test measures.** Fixed pairs evaluate the order within a shortlist. Evaluating retrieval across the full catalogue requires separate queries and relevance judgements. Evaluating purchases requires observed purchases.
