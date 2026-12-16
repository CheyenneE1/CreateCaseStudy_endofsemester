<!-- DRAFT prepared by Claude from ai-usage-log.md and the verification reports. Shy: every statement in the Reflection section must be yours. Edit or rewrite anything that does not match your experience before submitting. Fill in [YOUR NAME]. -->

# ITEC-617 Individual Assignment: AI-Developed Digital Transformation Case Study

**Name:** [YOUR NAME]
**Date:** December 15, 2026
**Company:** Walmart Inc.
**Digital transformation initiative:** Automating Walmart's distribution network with Symbotic robotics
**Public GitHub repository:** https://github.com/CheyenneE1/CreateCaseStudy_endofsemester

---

## 1. Case Study Quality

The case, *Walmart: The $6 Billion Bet on Robots*, is centered on David Guggina, who became CEO of Walmart U.S. in February 2026 after overseeing automation and robotics investments across 270 Walmart supply chain facilities. It opens on October 29, 2026. That day Walmart committed about $6 billion to new Symbotic automation, about three weeks after a Supermarket News summary (October 9) of a Wall Street Journal report that the problems in Walmart's warehouse automation had "multiplied."

The case gives concrete numbers from filings and company statements:

- Walmart is about 87% of Symbotic's revenue.
- Walmart's capital expenditure guidance is about 3.5% of sales, with automation spending at its peak.
- About 60% of U.S. stores receive automated freight.
- Electricity at one automated facility reportedly rose from $250,000 to $800,000 a month.

It sets out five tensions: peak spending against public criticism, mutual dependence, partnering versus building (Amazon), retrofitting old buildings, and the workforce. A perspectives table covers executives, Symbotic, critics, analysts, a competitor and associates. The ending is open, followed by six discussion questions.

The package has three documents:

| Document | Words | Required range |
|---|---|---|
| Additional Sources | about 4,800 | 3,000–5,000 |
| Main Case | about 2,900 | 1,500–3,000 |
| Technical Supplement | about 1,470 | 500–1,500 |

**Sources.** The package draws on 13 substantive sources, including two Symbotic SEC filings (8-K and 10-K), the Walmart–Symbotic press release, Walmart's 2021 announcement, Walmart's February 2026 earnings call, two Talk Business articles on Guggina, independent trade press, two trade-press summaries of Interact Analysis market reports, and Amazon's robotics announcement.

**Weaknesses I am aware of:**

- The critical view rests on one secondhand source (Supermarket News summarizing the paywalled WSJ article).
- No warehouse worker speaks in the case.
- No source shows Guggina discussing Symbotic by name.

## 2. Quality Verification

**Who verified.** Verification was run by a separate AI agent that had not written the documents, as the starter kit recommends. A second, third and fourth fresh agent each checked one round of corrections. The last small round of fixes (wording only) was checked only by the authoring session.

**First pass:**

- It traced 99 quoted spans to the source files; 94 matched exactly, 2 were real misquotes, and 3 were not quotations.
- It checked about 160 claim-to-citation pairs, recomputed 9 derived figures (none wrong) and compared about 40 facts across documents.
- It found 0 critical, 5 major and about 29 minor issues.

**Major issues found and fixed:**

1. A phrase ("at the peak") was in quotation marks but was not the CFO's exact words.
2. The opening overstated Guggina's role. It said he ran "the very program now under criticism," but sources only show that he oversaw automation investments.
3. The Supplement implied that the Stockton fulfillment center is part of the Symbotic program.
4. The Supplement cited the wrong source for the date of the Alert Innovation sale. The sources disagree (2023 vs. January 2025).
5. The market-size range ($27B to $46B) had no source. It was replaced with a figure derived from a new Interact Analysis source (robotic picking at $1.7B is 5% of the market, which implies about $34B).

**Conflicts between sources caught earlier in the process:**

- Supply Chain Digital's subtitle says the deal covers 42 distribution centers, while its body says 25.
- The press release says 25 U.S. distribution centers, the 2022 deal covered all 42, and the 8-K never states 25. The 8-K resolved this: the 2026 commitment is in addition to the earlier agreements.
- "North America" (trade press) vs. "U.S." (press release). The filing says U.S. plus select markets in the Americas.
- Supermarket News dates the Alert Innovation sale to 2023; Symbotic's 10-K says January 2025.
- Retail TouchPoints is a near-copy of the press release, so it was not counted as an independent source.

**What could not be verified:**

- Earnings-call quotes come from an uncorrected machine transcript; Walmart's official transcript returned "Access Denied." This is disclosed in the documents.
- The WSJ figures are used "as reported."
- Reuters and the Fast Company video could not be read and are not cited.

Open items are listed in `verification-debt.yaml` and in the open-items table of `VERIFICATION_PLEDGE.md`.

## 3. Reflection & Learning

*(Draft from my usage log. Edit to reflect your own view.)*

**Choosing sources is the first quality decision.** The first two sources I chose, a DigitalDefynd listicle and a Forbes contributor post, turned out to be off-topic and not citable. The source assessment rated my base RED twice before it reached YELLOW, the level at which the kit allows writing to start.

**Primary documents settle what news coverage cannot.** Three news articles disagreed about how many distribution centers the deal covered. The Symbotic 8-K settled the question in one read.

**AI is fast at finding and organizing evidence, but it is also confidently wrong in small ways.** Claude's own check of its first draft caught some errors: it had split one quote into two and added a detail ("Dallas") that no source contained. The independent checks caught errors Claude's own check had missed, such as describing Guggina's role more strongly than the sources allowed. They also showed that each round of fixes introduced new problems. The second check found 11 new defects created by the first round of corrections, and the third found overstatements in the new methodology note.

The lesson I take into my work is that verification has to be a separate step done by someone, or something, other than the author, and that corrections need checking too.

**AI also has hard limits.** It could not watch a video, it was blocked by a bot check, and it could not open a paywalled article. In each case the right move was to record the gap honestly rather than fill it from memory.

## 4. AI Tool Usage & Process

**Tools.**

- Claude Code (Claude desktop app), using the Agentic AI Case Study Development Starter Kit v4.5.0, with its skills for adding sources, assessing sources, writing, verification, disclaimers and export.
- Claude's built-in browser for reading web sources.
- GitHub Desktop and git for version control.

**Process.**

1. **Setup.** I chose Walmart and the Symbotic initiative (different from my group project company, Dominion Energy) and approved David Guggina as protagonist.
2. **Sources.** I supplied 10 links (9 became registered sources; the tenth, Walmart's SEC filings index, led to the 8-K); Claude found 9 more to fill gaps (filings, the earnings call, critical coverage, industry and competitor data). Three source assessments were logged, moving from RED to YELLOW.
3. **Writing.** Claude drafted the Additional Sources, Main Case and Technical Supplement in the order the assignment requires. I am responsible for reviewing them.
4. **Checking.** Independent agents verified the drafts and then the corrections.
5. **Finishing.** AI methodology disclaimers were added and PDFs were exported to `exports/`.

**Records.** Every session is recorded in `ai-usage-log.md`, with prompts used, where AI helped and where it was corrected. The repository has multiple commits showing the progression.
