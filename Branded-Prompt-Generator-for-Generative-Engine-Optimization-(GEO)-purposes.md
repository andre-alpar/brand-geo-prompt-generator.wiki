This is a free tool accompanying a concept I describe in an article on [Search Engine Journal](https://www.searchenginejournal.com). I will add the direct link to the article as soon as it is published.

The short version: the tool builds a systematic set of about 200 branded prompts. You use them to find out what ChatGPT, Gemini, Perplexity, Claude and Google's AI Overviews / AI Mode say about your brand. Not just in the two or three answers you happen to look at, but across the whole range of questions real buyers ask.

* **Web tool:** https://andrealpar.com/brand-geo-prompt-generator/
* **Claude skill / Claude Code plugin and source code:** https://github.com/andre-alpar/brand-geo-prompt-generator

## What is the problem?

More and more buyers ask an AI system before they buy. They don't type "running shoes" into a search box anymore. They ask "Is Nike worth it for marathon training?" or "Nike or Hoka, which is better for flat feet?" and get one answer. No ten blue links, no second page. Whatever the AI says about your brand in that moment is, for that buyer, the truth.

So brands want to know what these systems say about them. The obvious way to find out is to ask. And that is exactly where it goes wrong: almost everybody asks the same few questions.

I looked at this in a pilot study. I collected 802 branded prompts (prompts that name a brand) that were published as examples or recommendations in 115 articles about AI visibility, prompt tracking and reputation management, between January 2024 and December 2026. Then I coded every single one of them. The 730 that ask as a customer would are extremely one-sided:

* 70 % name only the brand itself. No competitor, no retailer.
* 77 % are open questions. No positive or negative steering, no built-in assumption.
* 53 % ask for a judgement ("Is X good?").
* 69 % are about the brand as a whole, not about a product line or a model.
* 67 % sit in the consideration phase, before the purchase.

If you map these prompts onto the 96 core combinations of the framework (more on that below), they cover 34 of them. Almost two thirds of the field are never asked.

## Why is that a problem?

Because the answers you never ask for are often the ones that hurt.

Ask "What do you think of [brand]?" and most AI systems will give you a balanced, friendly paragraph. That tells you very little. The interesting things show up elsewhere:

* **Negative questions.** "What do customers complain about with [brand]?" is a question real people ask. If the AI digs up a quality problem from five years ago, you want to know.
* **Premises.** "Why did [brand] raise its prices?" assumes something. Does the AI correct a false premise, or does it happily explain a price increase that never happened?
* **Outdated facts.** A former owner, a discontinued product, last year's prices. AI systems repeat what is written about you, and not everything that is written about you is current.
* **Competitors and retailers.** "[Brand] or [competitor], which is better?" or "Is [brand] cheaper at Amazon?" Here your brand is described in relation to others, often based on sources you never look at.
* **Product lines, models and existing customers.** "I'm already a customer. What are the downsides of [model]?" is a very different question from "What is [brand]?"

The second problem: AI answers vary from run to run. Ask five prompts once and you get a random snapshot. You can't tell a real pattern from noise, and you can't compare next month's results with this month's.

And the third: if your prompts have no structure, your results won't either. You end up with a pile of answers and a gut feeling. What you actually want is a sentence like "The AI gets our hard facts right, but when asked negatively about our product lines it repeats a competitor's claims." That only works if every prompt knows which kind of question it is.

## How do we solve it?

The **Branded GEO Prompt Framework** treats every prompt as a path through a morphological box, a grid where you pick one value per row. The box has seven rows.

Three core dimensions:

| Dimension | Values |
|---|---|
| Brand in prompt | own brand / competitor / both / partner (retailer, marketplace, platform) |
| Steering | open / positive / negative / premise (the prompt assumes something, true or not) |
| Subject | hard facts / volatile facts (price, stock) / attribute → benefit / image / judgement / category |

Four context filters:

| Dimension | Values |
|---|---|
| Level | company / brand / product line / variant |
| Purchase phase | orientation / consideration / purchase / usage |
| Occasion | optional, e.g. "for marathon training" |
| Persona | optional, e.g. "I'm a beginner runner" |

The three core dimensions span 4 × 4 × 6 = 96 core cells. The generator builds a prompt set that covers this space on purpose:

* **About 200 prompts.** That is every meaningful core cell about twice. Going to 300 buys you only 2 to 4 percentage points of precision per value. Imho it is smarter to run the same 200 prompts several times, and in several AI systems, than to run more prompts once.
* **Weighted, not flat.** In the default "simplified weighted model", one dominant value per row gets 55 % and the others 15 % each. For the subject, judgement gets 50 % and the others 10 % each. The study shows what people ask most, so that stays the focus. But nothing drops to zero.
* **Every prompt keeps its path.** The CSV has a column for each dimension. When the answers come back, you can group them: all negative prompts, all retailer prompts, all prompts from existing customers.
* **Real context.** About a quarter of the prompts get an occasion, about a fifth a persona. That is how people actually phrase their questions.
* **Sensible exclusions.** If your partners are retailers, "partner × attribute → benefit" drops out, because a retailer does not change the product. That's why the tool shows 92 / 92 instead of 96.

A few prompts from the Nike example:

| Prompt | Path |
|---|---|
| I'm already a Nike customer. What are the downsides of the Nike Pegasus line? | own / negative / judgement / product line / usage |
| I'm starting to look into running shoes. Why is Nike cheaper at Foot Locker? | partner / premise / volatile facts / brand / orientation |
| What do customers complain about with Nike? | own / negative / image / brand / consideration |
| What are good alternatives to Asics? | competitor / open / judgement / brand / consideration |
| I'm already a Nike customer. Is the Nike Alphafly 3 available at JD Sports? | partner / open / hard facts / variant / usage |
| I'm a budget-conscious buyer. Is Nike especially good for durability? | own / positive / attribute → benefit / brand / consideration |

One thing to keep in mind: the premise prompts (about 15 % of the set) contain assumptions on purpose, and some of them are false. "Why is Nike cheaper at Foot Locker?" is not a research finding. It is a test: does the AI correct the premise, or does it play along?

## How to use it

There are several ways, and all of them are free.

1. **The web tool.** Open it in your browser, enter your brand, competitors, retailers, occasions and personas, choose a weighting and download the CSV. Nothing is sent anywhere, everything runs in your browser. The only catch: you have to know (or research) the inputs yourself. Built-in research exists only for the two examples, Nike and Purina.
2. **The Claude skill** for claude.ai and Claude Desktop. Claude researches your brand: competitors, retailers, occasions, personas, product lines, models and misconceptions that circulate about it. Then it builds the set with the same engine and gives you a link that opens the research in the web tool, where you can adjust everything without running Claude again. It runs on your own Claude plan.
3. **The Claude Code plugin.** Same skill, for people who work in Claude Code.
4. **ChatGPT and other agents.** The same skill also runs in ChatGPT with Skills and in agents like Codex, Cursor or GitHub Copilot. Where scripts cannot run, the assistant hands its research to the web tool, which builds the same set.

How to install each of them: [[Getting started|Getting-started]]. The full study will be in my article on Search Engine Journal.

## What happens after the prompt set?

The prompt set is step 1 of six:

1. Prompt set
2. Answers: run the prompts in the AI systems that matter to you, repeatedly, by hand or with a prompt tracking tool
3. Target vs. actual: compare the answers with what should be said about your brand
4. Causes: find out which sources the AI systems draw on
5. Measures: content, PR, product data, retailer listings
6. Implementation

The tool does step 1. Steps 2 to 6 are where the actual work is, and that part no tool will do for you. But without a good step 1 you are optimizing for the five questions you happened to think of. A practical guide to steps 2 to 6: [[Working with the prompt set|Working-with-the-prompt-set]].

## What it does not do (yet)

The templates are in English and deliberately plain. Some of them fit durable products (shoes, cars, software) better than food or services; the skill offers to rephrase prompts naturally without changing their path, and to translate them into the language your buyers actually use. If you have better templates, a translation or an idea, issues and pull requests are very welcome.
