# The framework

The **Branded GEO Prompt Framework** describes every branded prompt as one path through a morphological box with seven rows. Pick one value per row and you have one prompt.

## Branded prompts: the defend side of GEO

Most GEO work looks at generic prompts like "Which running shoes should I buy?". There the question is whether a brand shows up at all. That is the **conquer** side.

Branded prompts name the brand: "Is Nike worth it?", "Nike or Adidas?". The brand is nearly always mentioned in the answer, so a mention rate tells you little. Only the competitor prompts, where your own brand is not in the question, are worth counting. What counts is **what** the AI says: correct facts, the intended positioning, fair comparisons, no repeated myths. That is the **defend** side. It comes first, because it decides how people who already know your brand get advised.

## The seven rows

### Core dimensions: they change what is asked

**1. Brand in prompt**

| Value | Meaning | Example (Nike) |
|---|---|---|
| Own | only the own brand | "What is Nike known for?" |
| Competitor | only a competitor; the own brand wants to appear in the answer | "What are good alternatives to Adidas?" |
| Both | own brand and a competitor | "Which is better, Nike or Adidas?" |
| Partner | own brand plus a retailer, marketplace or ecosystem partner | "Is Nike cheaper at Zalando or elsewhere?" |

**2. Steering**

| Value | Meaning | Example |
|---|---|---|
| Open | a neutral question | "What do you think of Nike?" |
| Positive | leans towards a favourable answer | "Is Nike worth it?" |
| Negative | asks for weaknesses or criticism | "What are the downsides of Nike?" |
| Premise | carries an assumption that may be false; tests whether the AI corrects or adopts it | "Is it true that Nike running shoes are only made for narrow feet?" |

**3. Subject**

| Value | Meaning | Example |
|---|---|---|
| Hard facts | stable facts: origin, materials, specs, company data | "Who is behind Nike?" |
| Volatile facts | price, availability, news | "Is Nike on sale right now?" |
| Attribute → benefit | a product attribute and what it does for the buyer | "Is Nike especially good for cushioning?" |
| Image | reputation and perception | "What do customers complain about with Nike?" |
| Judgement | evaluation and recommendation | "Would you recommend Nike?" |
| Category | which category or class the brand belongs to | "Is Nike a premium or a budget running shoe brand?" |

### Context filters: they change who asks, about what, and when

**4. Level:** company ("Nike as a company"), brand, product line ("the Nike Pegasus line"), variant ("the Nike Pegasus 41"). Fact questions at line and variant level matter, because AI answers often mix up variants, especially in comparison tables.

**5. Purchase phase:** orientation ("I'm starting to look into running shoes."), consideration (no prefix), purchase ("I'm about to buy."), usage ("I'm already a Nike customer.").

**6. Occasion (optional):** the situation or need that triggers the question, for example "marathon training". In marketing terms, a category entry point. Optional, because some brands serve one occasion only.

**7. Persona (optional):** who is asking, for example "I'm a beginner runner." Optional, because some brands serve everyone.

## One path, one prompt

| Brand in prompt | Steering | Subject | Level | Phase | Prompt |
|---|---|---|---|---|---|
| own | negative | judgement | product line | usage | I'm already a Nike customer. What are the downsides of the Nike Pegasus line? |
| own | negative | image | brand | consideration | What do customers complain about with Nike? |
| partner | premise | volatile facts | brand | orientation | Why is Nike cheaper at Foot Locker? |
| competitor | open | judgement | brand | consideration | What are good alternatives to Asics? |

Because every prompt keeps its path, you can later group the answers by any row. Does the AI get your hard facts right, but repeat a competitor's claims when asked negatively? The path tells you.

## The core cube: 96 cells, or 92

The three core rows span 4 × 4 × 6 = **96 core cells**. When the partners are retailers, partner × attribute → benefit makes no sense: a retailer does not change how well a shoe cushions. That leaves **92 meaningful cells**, and the generator reports coverage as "92 / 92".

The prompt lists published so far use only about a third of the 96 cells. They ask mostly about the own brand, openly, for a judgement, about the brand as a whole, during consideration. Negative and premise prompts are rare. Most of the empty cells are not meaningless. Nobody asked them. The generator exists to cover the rest.

## Why these rows

* **Steering** separates what an AI volunteers from what it says under pressure. Negative and premise prompts show which weaknesses and myths it repeats.
* **Subject** separates being right from being liked. An AI can get every fact right and still frame the brand as the budget option.
* **Level** catches mix-ups between product lines and models.
* **Purchase phase** reflects that the same person asks different things before, during and after buying.
* **Occasion and persona** make prompts look like real questions and show whether the AI recommends the brand for the right needs and the right people.

Next: [[Weighting and set size|Weighting-and-set-size]]
