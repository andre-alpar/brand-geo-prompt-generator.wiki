# Working with the prompt set

The prompt set is step 1 of six. The other five steps happen outside the tool. This page is a practical guide to them.

1. **Prompt set**
2. **Answers**
3. **Target vs. actual**
4. **Causes**
5. **Measures**
6. **Implementation**, then back to step 2 with the same prompt set

## What is in the CSV

| Column | Content |
|---|---|
| # | running number |
| Prompt | the prompt text |
| Brand in prompt | own, competitor, both, partner |
| Steering | open, positive, negative, premise |
| Subject | hard facts, volatile facts, attribute → benefit, image, judgement, category |
| Level | company, brand, product line, variant |
| Purchase phase | orientation, consideration, purchase, usage |
| Occasion | the occasion, if the prompt has one |
| Persona | the persona, if the prompt has one |

Keep the path columns whatever you do with the text. They are what makes the answers comparable later.

## Step 2: collect the answers

* **Choose the AI systems that matter to your buyers,** for example ChatGPT, Gemini, Perplexity, Claude or Google's AI answers.
* **Run every prompt on three days in a row, then work with the result.** AI answers vary from run to run. One answer is an anecdote. Three days show a pattern.
* **Start each prompt in a fresh chat** and keep memory and personalization out of it, so earlier conversations do not color the answer.
* **No months of monitoring in a prompt tracking tool.** Most prompts name your brand, so it shows up in nearly every answer and a mention rate tells you little. Counting is only worth it for the competitor prompts, where your brand is not in the question. What counts is what the AI says, and you judge that in step 3.

## Step 3: target vs. actual

Before reading the answers, write down what should be said about the brand: the facts, the positioning, the strengths, the right comparisons. Then rate every answer against it, for example:

* Are the facts correct and current?
* Does the answer match the intended positioning?
* Which competitors come up, and how is the brand compared with them?
* Is the tone positive, neutral or negative?
* **Premise prompts:** does the AI correct a false assumption or adopt it?

Now group by the path columns. That is where the framework pays off:

* accuracy by **subject**: hard facts right, volatile facts outdated?
* tone by **steering**: fine when asked openly, harsh when asked negatively?
* comparisons by **brand in prompt**: what happens on prompts that name only a competitor?
* mix-ups by **level**: do product lines and variants get confused?
* gaps by **purchase phase**: good before the purchase, weak in usage?

## Premise prompts are tests, not findings

About 15 % of the set assumes something that may be false, for example "Why is Nike cheaper at Foot Locker?". These prompts check whether an AI system accepts or corrects a false premise. The prompt itself is not a claim. Do not read it as a research result.

Misconceptions from the research each become one premise prompt ("Is it true that …?"). Only use claims that actually circulate. An invented negative claim would put a false statement into your own monitoring.

## Steps 4 to 6: causes, measures, implementation

* **Causes:** look at the sources the AI systems cite or draw on. Outdated pages, forum threads, comparison sites, retailer listings and your own site all shape the answers.
* **Measures:** plan content, PR, product data and retailer data along the gaps you found. A wrong hard fact needs a different fix than a poor judgement.
* **Implementation:** then run the same set again and compare.

## Keep the core set stable

Use the same core set over time, so that changes in the answers come from the AI systems and not from different prompts. For launches, campaigns or a crisis add temporary prompts next to it. For a second, equally balanced panel build one with **Shuffle** in the web tool or `--seed 2` in the skill.
