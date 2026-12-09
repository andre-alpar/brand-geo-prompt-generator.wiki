# Weighting and set size

The framework says which kinds of prompts exist. The weighting decides how many prompts each kind gets.

## The four modes

| Mode | What it does | Use it when |
|---|---|---|
| **Simplified weighted model** (default) | per row one dominant value gets 55 %, the others 15 % each. In the subject row judgement gets 50 %, the other five 10 % each. Every row adds up to 100 %. | almost always |
| **Super simple** | one path only (own · open · judgement · brand · consideration), no occasion, no persona, about 20 prompts | you want a quick first look |
| **Individual** | your own weight per value (web tool) | you know what matters for your brand, for example more premise prompts because a myth circulates |
| **All equal** | every value of a row gets the same share | you want no assumptions at all |

## The simplified weighted model in numbers

| Row | Dominant value | Share | Every other value |
|---|---|---|---|
| Brand in prompt | own | 55 % | 15 % (competitor, both, partner) |
| Steering | open | 55 % | 15 % (positive, negative, premise) |
| Subject | judgement | 50 % | 10 % (hard facts, volatile facts, attribute → benefit, image, category) |
| Level | brand | 55 % | 15 % (company, product line, variant) |
| Purchase phase | consideration | 55 % | 15 % (orientation, purchase, usage) |

In a set of 200 prompts that means a target of about 110 prompts on the own brand and about 30 each on competitor, both and partner. About 30 prompts carry a premise.

By default 25 % of the prompts get an occasion and 20 % a persona, if you entered any. You can change both shares or set them to 0.

## Why this weighting

The dominant values follow what people actually ask most: the own brand, an open question, a judgement, the brand as a whole, the consideration phase. Published prompt lists show that clearly. But they show just as clearly what nobody checks: negative questions, false premises, product lines, retailers, the time after the purchase.

So the study is inspiration, not the target. The simplified weighted model keeps the focus where most questions are and still gives every other value enough room to show problems.

It is called simplified on purpose. It is one sensible starting point, not a proven optimum for every brand. If you know your brand's weak spots, use **Individual** and shift the weights.

**Rule of thumb:** give every value at least 10 %. Below that, whole areas stay unseen.

## Why 200 prompts

* 200 prompts cover every meaningful core cell about twice. The generator makes sure every cell gets at least one prompt.
* 300 instead of 200 buys only 2 to 4 percentage points of precision per value.
* AI answers vary from run to run. Running the same 200 prompts on three days in a row and in several AI systems tells you more than a bigger set run once.
* Go to 300 or more only if you want to split results, for example by product line, market or target attribute, and still have enough prompts per group.

## Same balance, different prompts

The generator is deterministic: the same input gives the same set, so results stay comparable over time. For a second, equally balanced set use **Shuffle** in the web tool or `--seed 2` in the skill, for example as a second panel next to your core set.

Next: [[Getting started|Getting-started]]
