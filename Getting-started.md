# Getting started

There are several ways to build a prompt set. All of them are free and use the same generator, so the sets are equally balanced.

| Way | Good for | Research | Runs on |
|---|---|---|---|
| [Web tool](#web-tool) | trying it out, adjusting a set | you fill in the lists, or paste research | your browser, nothing is sent anywhere |
| [Claude skill](#claude-claudeai-and-claude-desktop) | the full run with research | Claude researches the brand | your own Claude plan |
| [Claude Code plugin](#claude-code) | the same in Claude Code | Claude researches the brand | your own Claude plan |
| [ChatGPT](#chatgpt) | ChatGPT users | ChatGPT researches the brand | your own ChatGPT plan |
| [Other agents](#other-agents) | Codex, Cursor, GitHub Copilot and more | the agent researches the brand | your own agent |

## Web tool

[andrealpar.com/brand-geo-prompt-generator](https://andrealpar.com/brand-geo-prompt-generator/) works in four steps:

1. **Brand:** enter the brand and what it makes, for example "running shoes". Two examples are built in: **Nike** and **Purina**.
2. **Pick what fits:** competitors, partners and retailers, occasions, personas, target attributes, product lines, variants and known misconceptions. Tick what fits and add your own. Only the brand is required, but the category makes many prompts read more naturally. Without competitors or partners the tool leaves those prompts out and tells you so.
3. **Choose a weighting:** see [[Weighting and set size|Weighting-and-set-size]]. 200 prompts is the default.
4. **Build prompt set:** then **Download CSV**, **Copy prompts** or **Shuffle** for a different, equally balanced set.

The web tool has no research of its own for other brands. That is what the skill is for. Its research can be pasted in with **Paste research**.

## Claude (claude.ai and Claude Desktop)

1. Download [`brand-geo-prompt-generator.zip`](https://github.com/andre-alpar/brand-geo-prompt-generator/releases/latest/download/brand-geo-prompt-generator.zip) from the latest release.
2. In Claude's settings, open the **Skills** section, upload the zip and switch the skill on. Code execution must be enabled. Custom skills are available on the paid plans.
3. Ask, for example: *"Build a branded GEO prompt set for Fred & Felia dog food in Germany."*

## Claude Code

```
/plugin marketplace add andre-alpar/brand-geo-prompt-generator
/plugin install brand-geo-prompt-generator@andrealpar
```

Then ask for a branded prompt set for any brand.

## ChatGPT

If your ChatGPT has Skills, open [chatgpt.com/skills](https://chatgpt.com/skills) and upload `brand-geo-prompt-generator.zip` from the [latest release](https://github.com/andre-alpar/brand-geo-prompt-generator/releases/latest). A listing in the ChatGPT plugin directory follows as soon as OpenAI accepts skills-only plugins again.

The normal ChatGPT chat does not run scripts that come with a skill. In that case the skill gives you its research as a JSON block. Open the web tool, choose **Paste research**, paste the block and click **Build prompt set**. The result is the same set the script would have built.

## Other agents

Codex, Cursor, GitHub Copilot and other tools with [Agent Skills](https://agentskills.io) support can install the skill with the [skills](https://skills.sh) CLI:

```
npx skills add andre-alpar/brand-geo-prompt-generator
```

## Any other AI assistant

Gemini, Perplexity, Copilot and others cannot install the skill. Once the article on Search Engine Journal is live, you can give it to your assistant, ask it to research your brand along the framework, and paste the research into the web tool. You can also adapt the framework your own way.

## What the skill does

1. **Research:** competitors, partners and retailers, occasions, personas, target attributes, product lines, variants and misconceptions that actually circulate. With web search the research is better. Without it, the assistant uses its own knowledge and says that the proposals are unverified.
2. **Short overview** of the research and its assumptions, for example the market.
3. **Generate** the set with the bundled generator: 200 prompts, simplified weighted model, every meaningful core cell covered.
4. **Deliver:** the CSV, a short summary with coverage and shares, about ten sample prompts, and a link to the web tool.

## The hand-over link

The link at the end opens the same research in the web tool. There you can change the weighting, the size or single entries without running the assistant again.

The research sits in the link after `#p=`. Browsers never send the part after `#` to the server, so the research stays on your computer.

Next: [[Working with the prompt set|Working-with-the-prompt-set]]
