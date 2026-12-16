<!-- DRAFT prepared by Claude from ai-usage-log.md and the verification reports. Cheyenne: every statement in the Reflection section must be yours. Rewrite anything that does not match your experience before submitting. -->

# ITEC-617 Individual Assignment: AI-Developed Digital Transformation Case Study

**Name:** Cheyenne Etemadi · **Date:** December 16, 2026 · **Company:** Walmart Inc.
**Digital transformation initiative:** Automating Walmart's distribution network with Symbotic robotics
**Public GitHub repository:** https://github.com/CheyenneE1/CreateCaseStudy_endofsemester

## 1. Case Study Quality

*Walmart: The $6 Billion Bet on Robots* is centered on David Guggina, who became CEO of Walmart U.S. in February 2026 after overseeing automation and robotics investments across 270 Walmart supply chain facilities. It opens on October 29, 2026. That day Walmart committed about $6 billion to new Symbotic automation, about three weeks after a Supermarket News summary of a Wall Street Journal report that the problems in Walmart's warehouse automation had "multiplied."

**Numbers.** The case uses concrete figures from filings and company statements:

- Walmart is about 87% of Symbotic's revenue.
- Capital spending guidance is about 3.5% of sales, with automation spending at its peak.
- About 60% of U.S. stores receive automated freight.
- Electricity at one automated facility reportedly rose from $250,000 to $800,000 a month.

**Structure.** Five tensions:

1. Peak spending against public criticism.
2. Mutual dependence between Walmart and Symbotic.
3. Partnering versus building in-house, as Amazon does.
4. Retrofitting old buildings.
5. The workforce.

A perspectives table covers six stakeholder groups, the ending is open, and there are six discussion questions.

**Length and sources.** The documents are within the required ranges: Additional Sources about 4,800 words, Main Case about 2,900 and Technical Supplement about 1,470. They draw on 13 substantive sources, including Symbotic's 8-K and 10-K, the joint press release, Walmart's 2021 announcement and February 2026 earnings call, two Talk Business articles on Guggina, independent trade press, and Amazon's robotics announcement.

**Known weaknesses.**

- The critical view rests on one secondhand source.
- No warehouse worker speaks in the case.
- No source shows Guggina discussing Symbotic by name.

## 2. Quality Verification

**Independent checking.** A separate AI agent that had not written the documents verified them, as the starter kit recommends. In its first pass it:

- traced 99 quoted spans to the source files, of which 94 matched exactly and 2 were real misquotes;
- checked about 160 claim-to-citation pairs;
- recomputed 9 derived figures, all of them correct;
- found 0 critical, 5 major and about 29 minor issues.

**Major issues fixed.**

1. A phrase in quotation marks was not the CFO's exact words.
2. The opening overstated Guggina's role, saying he ran "the very program now under criticism."
3. The Supplement implied that a new fulfillment center was part of the Symbotic program.
4. A sale date was cited to a source that contradicts it.
5. A market-size range had no source. It was replaced with a sourced figure: robotic picking was $1.7B, or 5% of the market, which implies about $34B.

**Checking the fixes.** A fresh agent checked each later round of corrections, three rounds in all. The final small wording fixes were checked only by the authoring session.

**Source conflicts caught.**

- Supply Chain Digital's subtitle says the deal covers 42 distribution centers, while its body says 25. The 8-K showed that the 2026 commitment comes on top of the 2022 deal for all 42.
- "North America" vs. "U.S." The filing says U.S. plus select markets in the Americas.
- Supermarket News dates the Alert Innovation sale to 2023; the 10-K says January 2025.
- One article was a near-copy of the press release and was not counted as independent.

**Not verified.** These are disclosed in the documents and in the pledge:

- Earnings-call quotes come from an uncorrected machine transcript; Walmart's official copy was blocked.
- The Wall Street Journal figures are used "as reported."
- Reuters and a Fast Company video could not be read.

## 3. Reflection & Learning

*(Claude's draft from the usage log. Rewrite in your own words.)*

**Choosing sources is the first quality decision.** My first two sources, a DigitalDefynd listicle and a Forbes contributor post, were off-topic and not citable. The source assessment rated my base RED twice before it reached YELLOW.

**Primary documents settle what news cannot.** Three articles disagreed about how many distribution centers the deal covered. The SEC filing settled the question in one read.

**AI is fast, but confidently wrong in small ways.** Claude's self-check caught some errors, such as a split quote and an invented detail. The independent checks caught others it had missed, such as overstating the protagonist's role. Every round of fixes also introduced new problems: the second check found 11 defects created by the first round of corrections. The lesson I take into my work is that verification must be a separate step done by someone other than the author, and that corrections need checking too.

**AI has hard limits.** It could not watch a video, pass a bot check or open a paywalled article. The right response was to record each gap rather than fill it from memory.

## 4. AI Tool Usage & Process

**Tools.**

- Claude Code (Claude desktop app) with the Agentic AI Case Study Development Starter Kit v4.5.0, using its skills for sources, assessment, writing, verification, disclaimers and export.
- Claude's built-in browser for reading sources.
- GitHub Desktop and git for version control.

**Process.**

1. **Setup.** I chose Walmart and the Symbotic initiative, which differs from my group project company, Dominion Energy. I approved David Guggina as protagonist.
2. **Sources.** I supplied 10 links, and Claude found 9 more to fill gaps: filings, the earnings call, critical coverage, and industry and competitor data.
3. **Writing.** Claude drafted the three documents in the required order. I am responsible for reviewing them.
4. **Checking and finishing.** Independent agents verified the drafts and each round of corrections. Claude then added the disclaimers and exported PDFs to `exports/`.

**Records.** Every step, prompt and correction is recorded in `ai-usage-log.md`, and the repository's commit history shows the progression.
