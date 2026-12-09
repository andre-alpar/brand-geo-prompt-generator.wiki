# FAQ

## Costs and data

**Is it free?**
Yes. The web tool, the skill and the plugin are free. The skill runs on your own AI plan (Claude, ChatGPT or your agent), so its research counts against your own usage there.

**Does the web tool use an AI model or tokens?**
No. It is a single HTML file with JavaScript. The generator runs in your browser and makes no network calls.

**Is my brand data sent anywhere?**
Not by the web tool. Pasted research stays in your browser. The hand-over link carries the research after `#p=`, and browsers never send that part of a link to the server. The skill works inside your AI assistant, under that assistant's terms.

## The prompts

**Why are the prompts in English?**
The templates are English. Ask the skill to translate the prompt column if your buyers ask in another language. A German brand's customers ask ChatGPT in German. The path columns stay unchanged, so the analysis still works. Translations of the templates are welcome as a pull request.

**Some prompts sound odd for my category.**
The templates are deliberately plain, and some are worded for durable products ("better specs", "the comparable … model"). For food, consumables or services, ask the skill to reword the prompts naturally without changing their path. You can also edit single prompts yourself. Keep the path columns as they are.

**Why do I get prompts that assume things that are not true?**
Those are premise prompts. They test whether an AI system corrects a false assumption or repeats it. See [[Working with the prompt set|Working-with-the-prompt-set]].

**Why does it say 92 / 92 and not 96?**
When your partners are retailers, partner × attribute → benefit drops out. A retailer does not change how good the product is. In the web tool you can switch this off if your partners are ecosystem or integration partners instead.

**I have no competitors or partners. Does it still work?**
Yes. The generator leaves out the competitor, both-brand or partner prompts and tells you so. Occasions, personas, product lines, variants and misconceptions are optional as well.

**Why 200 prompts and not 500?**
200 cover every meaningful core cell about twice. More prompts add little precision. Running the same 200 prompts on three days in a row and in several AI systems adds more. Details: [[Weighting and set size|Weighting-and-set-size]].

**Will I get the same set next time?**
Yes, with the same input. That keeps results comparable over time. **Shuffle** in the web tool or `--seed` in the skill gives you a different set with the same balance.

**What about generic prompts like "best running shoes"?**
Those are the conquer side of GEO, where the question is whether the brand shows up at all. This tool covers the defend side: what AI systems say when the brand is already in the question.

## Tools and installation

**Which AI systems can I test with the set?**
Any. The set is a CSV. Run it in ChatGPT, Gemini, Perplexity, Claude or Google's AI answers on three days in a row, then work with the result.

**Should I put the set into a prompt tracking tool?**
The set is not made for months of monitoring. Most prompts name your brand, so it shows up in nearly every answer and a mention rate tells you little. Counting is only worth it for the competitor prompts, where your brand is not in the question. Run the set on three days in a row, so that a single odd answer does not carry too much weight, then work with what the answers say. See [[Working with the prompt set|Working-with-the-prompt-set]].

**Which assistants can run the skill?**
Claude (claude.ai, Claude Desktop, Claude Code), ChatGPT with Skills, and agents with Agent Skills support such as Codex, Cursor or GitHub Copilot. Every other assistant, including ChatGPT on a free plan, Gemini and Perplexity, can use the [research prompt](https://github.com/andre-alpar/brand-geo-prompt-generator/blob/main/prompts/research-prompt.md) and hand its result to the web tool. See [[Getting started|Getting-started]].

**Does the skill need web search?**
No, but the research gets better with it. Without web search, the assistant uses its own knowledge and marks the proposals as unverified.

**Is it in the ChatGPT plugin directory?**
Not yet. OpenAI is not accepting skills-only plugins at the moment. Until then, upload the zip at [chatgpt.com/skills](https://chatgpt.com/skills), or use the [research prompt](https://github.com/andre-alpar/brand-geo-prompt-generator/blob/main/prompts/research-prompt.md), which works in every ChatGPT.

## Framework and study

**Where can I read about the study?**
In the article on Search Engine Journal, which is coming soon. The link follows in the [README](https://github.com/andre-alpar/brand-geo-prompt-generator) and here. The 115 articles the study is based on are listed under [[Study sources|Study-sources]].

**Can I use the framework in my own work, tools or client projects?**
Yes. The framework and the texts are under [CC BY 4.0](https://github.com/andre-alpar/brand-geo-prompt-generator/blob/main/LICENSE-CC-BY-4.0.md), the code under [MIT](https://github.com/andre-alpar/brand-geo-prompt-generator/blob/main/LICENSE). Please credit: **Branded GEO Prompt Framework by Andre Alpar** ([andrealpar.com](https://andrealpar.com)).

**How can I contribute?**
Better templates, translations, bug reports and ideas are welcome as [issues](https://github.com/andre-alpar/brand-geo-prompt-generator/issues) or pull requests.
