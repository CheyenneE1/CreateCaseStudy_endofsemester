# AI Usage Log

Running record of AI tool usage for the ITEC-617 individual assignment, "Use Agentic AI to Research, Create, Review, and Share a Digital Transformation Case Study."

---

## Session 1: 2026-12-15, 6:23 PM ET (Claude Code)

**Where we left off:** First session. The repository was created from the starter kit template (v4.5.0) and cloned to `C:\Github Repositories\CreateCaseStudy_endofsemester`, which is outside OneDrive, iCloud and Dropbox.

**Plan for today:** Review the assignment instructions (updated 12/12/2026), pull the current starter kit docs, start this log, and choose the company and DT initiative.

### Actions

- **Read the assignment instructions PDF** (updated 12/12/2026). Key requirements noted: three required documents (Additional Sources 3,000 to 5,000 words, Main Case 1,500 to 3,000, Technical Supplement 500 to 1,500), written in that order; the Teaching Note is optional and not graded; the PDF governs where the starter kit conflicts.
- **Compared local starter kit docs with the current GitHub versions** (RSilverAU/Agentic-AI-Case-Study-Development-Starter-Kit-Fall2026). README, CLAUDE.md, READING_A_CASE.md, VERIFICATION_PLEDGE.md, WORKFLOW.md and case-config.yaml match. QUICKSTART-CLAUDE-CODE.md, QUICKSTART-CLAUDE-COWORK.md and STARTER_PROMPT.md differ (the local copies predate the 12/12 corrections), so the GitHub versions are used for this project.
- **Chose the Claude Code path** and its quickstart (QUICKSTART-CLAUDE-CODE.md). Quickstart Steps 1 to 3 are complete.
- **Started this log** (Quickstart Step 4).
- **Chose the company: Walmart.** The group project covers Dominion Energy, so there is no overlap.
- **Scouted Walmart initiatives** with Claude web search: (1) supply chain automation with Symbotic, (2) agentic AI shopping (Sparky), (3) CEO John Furner's "tech-first" platform reorganization. Claude recommended (1) because it has the most verifiable figures. Caveat Claude flagged: some search summaries carried inconsistent dates, so every figure still needs checking against a primary source.
- **Chose the initiative:** Walmart's supply chain automation with Symbotic (I agreed with Claude's recommendation).
- **Scouted protagonist and source depth.** Candidates: David Guggina (led supply chain automation, then Chief eCommerce Officer, named Walmart U.S. CEO in 2026; several long interviews and podcasts) and Rob Montgomery (EVP, Walmart U.S. supply chain operations, quoted on the October 2026 Symbotic expansion). Source types found: Symbotic SEC 8-K filings, Walmart press releases from 2021 onward, trade press, the Be Epic podcast (2024), Talk Business interviews, and Fortune (January 2026). Claude has not yet found an interview focused only on the Symbotic program, which is a gap to fill.
- **Confirmed David Guggina as protagonist.**
- **Ran setup-case (Quickstart Step 5).** Claude wrote case-config.yaml, PROJECT_CONTEXT.md and the date in verification-debt.yaml. Per the assignment PDF, documents.required is set to additional_sources, main_case and supplement only (Teaching Note optional), and word-count targets follow the assignment ranges: Main Case 2,500 (range 1,500 to 3,000), Supplement 1,200 (500 to 1,500), Additional Sources 4,000 (3,000 to 5,000). These override the starter kit defaults. Course: ITEC-617, Kogod, Fall 2026. Session length: 80 minutes (default).

- **Committed and pushed** the setup as commit f80fdd0 ("Configure Walmart/Symbotic case and start AI usage log"). Claude made the local commit; I pushed it with GitHub Desktop. Claude confirmed GitHub's main branch matched the local commit.

### Where AI helped / where I intervened

- **Helped:** Claude compared my local starter kit files with the current GitHub versions and found that the two quickstarts and STARTER_PROMPT.md in my repo were outdated. I would not have noticed this on my own.
- **Helped:** Claude scouted three Walmart initiatives and two candidate protagonists with links, which made the choice quick.
- **Verified / intervened:** Claude's search summaries mixed up some dates, and it flagged this itself. The $6B and 25-distribution-center figures and the WSJ report are not yet confirmed from primary sources.
- **Decisions:** I made the final calls on company, initiative and protagonist. For the initiative and protagonist I went with Claude's recommendations after reviewing the alternatives.

### Closing entry (Session 1)

**Completed:** Read the assignment instructions, chose company (Walmart), initiative (Symbotic supply chain automation) and protagonist (David Guggina), configured the case (Quickstart Step 5), and pushed the first commit.
**Next:** Read READING_A_CASE.md (Step 2.1), then gather and register sources (Step 2.2, Quickstart Step 6).

---

## Session 2: 2026-12-15, 6:43 PM ET (Claude Code)

**Where we left off:** The case is configured as Walmart's supply chain automation with Symbotic, with David Guggina as protagonist, and the setup commit (f80fdd0) is pushed to GitHub.

**Plan for today:** Read READING_A_CASE.md (Step 2.1), then gather sources into sources/ (executive interviews, financial data, news, industry reports), register them in the Source Registry, and get a green/yellow/red readiness assessment (Step 2.2, Quickstart Step 6).

**Key prompt used:** the running-log prompt from the assignment (Quickstart Step 4), pasted at the start of this session.

### Actions

- Opened this session entry.
- **Gave Claude my first two sources** (prompt: "help me create my case study using the sources I have chosen below"): a DigitalDefynd article on five ways Walmart uses AI and a Forbes contributor piece on Walmart's OpenAI partnership. Claude read both, saved notes to sources/, and registered them. Claude pointed out that neither is about the Symbotic initiative we chose. It also flagged that the DigitalDefynd page has no author, date, citations or specific figures, so it is not citable for facts, and that the Forbes piece is a contributor opinion post with several unsourced figures and one speculative claim (that Walmart will share customer data with OpenAI).
- **Gave Claude two Symbotic sources instead:** the Symbotic press release on the expanded agreement (Oct 29, 2026) and a Supply Chain Digital article (Nov 6, 2026). Claude saved the press release in full (T1, company source) and notes on the article (T2), and registered both.
- **Verification catch:** the Supply Chain Digital article's subtitle says the deal covers 42 distribution centers, but its body and the press release say 25. It also says "North America" where the press release says "U.S.", and adds figures not in the press release ($125M development commitment, board observer rights) that need checking in Symbotic's SEC filings.
- **Ran the source assessment** (Quickstart Step 6). Result: **RED**. Only 2 on-topic sources; no interview with the protagonist, no financial filing, and only one independent publication. The PDF requires at least 6 substantive sources, so at least 4 more are needed. Report saved as assess-sources-2026-12-15.log.
- **Gave Claude four more sources:** Retail TouchPoints (Nov 16, 2026), Walmart's 2021 "Chain Reaction" post by Joe Metzger, Reuters (Oct 29, 2026) and Supply Chain Dive (Nov 2, 2026). Claude read three of them and saved the Walmart post in full (T1).
- **AI limitation:** Claude could not open the Reuters article because Reuters showed a bot check. It registered it as T3 (unread) instead of guessing at the contents.
- **Verification catches:**
  - The Retail TouchPoints article is a near-word-for-word rewrite of the Symbotic press release, so it doesn't count as an independent source.
  - Supply Chain Dive cites a securities filing for the $125M R&D commitment, which corroborates the Supply Chain Digital figure.
  - The 2021 Walmart post says the plan was 25 of 42 RDCs (expanded to all 42 in 2022), but the 2026 deal again names 25. None of the sources explain why, so this is an open question.
- **Re-ran the source assessment.** Result: still **RED**, but improved (2/5 from 1.25/5). 4 substantive on-topic sources. Still missing: a David Guggina interview and a financial filing. At least 2 more needed. Report saved as assess-sources-2026-12-15-v2.log.
- **Gave Claude two more links:** a Fast Company video of David Guggina (Sept 16, 2026) and Walmart's SEC filings index page.
- **AI limitations:**
  - Claude can't watch video and the Fast Company page has no transcript, so it registered the video as "pending transcript." I need to supply a transcript or timestamped quotes.
  - Walmart's filings page is a list of filings, not one filing. Claude instead found the specific filing on the deal: Symbotic's Form 8-K of Oct 29, 2026, on SEC EDGAR. It saved the full Item 1.01 text (T1).
  - The Be Epic podcast page Claude had recommended no longer exists (redirect and 404), so Claude substituted a Talk Business article (May 2022) quoting Guggina's April 2022 talk on automation.
- **Verification payoff from the 8-K:**
  - It confirmed the $125M R&D commitment and the board observer rights reported by the trade press.
  - It explained "North America": the deal covers the U.S. and select markets in the Americas.
  - It resolved the 25 vs. 42 question: the 2026 commitment is in addition to the 2022 (all 42 RDCs) and 2025 agreements.
  - It showed that the "25 distribution centers" figure appears only in the press release, not the filing.
- **Re-ran the source assessment.** Result: **YELLOW** (3.25/5). Six substantive sources, the PDF minimum. OK to start the Additional Sources document. A recent Guggina transcript, an independent critical view and an industry report are still needed before the Main Case and Technical Supplement. Report saved as assess-sources-2026-12-15-v3.log.
- **Started the Additional Sources document** (Step 2.3, first in the PDF's writing order) after I said yes. Claude proposed a six-part outline mapped to the PDF's four requirements: overview, annotated bibliography, key quotes by theme, data points table, timeline, and gaps. The target is about 3,600 words, within the 3,000 to 5,000 range. Waiting for my approval before drafting.

- **Asked Claude to "complete the assignment."** I asked for the required steps only (Additional Sources, Main Case, Technical Supplement, verification, PDF exports), treating the outline as approved, and said I would review the drafts.
- **Claude filled the remaining source gaps** with six more sources: Symbotic's FY2026 10-K (filing, T1 excerpts), Walmart's Q4 FY2026 earnings call (machine transcript via The Motley Fool), Supermarket News's summary of the Wall Street Journal report on Walmart's automation problems, a Modern Materials Handling article on Interact Analysis's market forecast, Amazon's million-robot announcement, and a January 2026 Talk Business profile of David Guggina.
- **AI limitations and catches in this round:**
  - Walmart's corrected earnings-call transcript returned "Access Denied," so Claude used the Motley Fool transcript and labelled it ASR. That transcript misspells Guggina as "Dave Gagina" and mislabels some speakers.
  - The Wall Street Journal article is paywalled; its figures are used only "as reported" by Supermarket News.
  - Supermarket News dates the Alert Innovation sale to 2023, but Symbotic's 10-K says January 2025. Claude used the filing date.
  - Web-search market-size estimates ranged from about $27B to $46B, so Claude did not pick one number and flagged the range for verification.
  - Claude noted that the Amazon source does not mention Kiva, so it did not state Kiva in the case even though it is general knowledge.
- **Claude drafted the Additional Sources document** (about 4,000 words) from the approved outline.
- **Self-check catch on the Additional Sources draft:** before going on, Claude traced every quotation back to the source files. It found that it had split one LinkedIn quote into two pieces and had added a detail ("Dallas") to a timeline row that no source supports. It also found that the Stockton opening date and the WSJ date were inferred, not stated. It fixed all four.
- **Claude drafted the Main Case** (about 2,600 words) and the **Technical Supplement** (about 1,400 words). Self-check catches on the Main Case: the description of Walmart's old distribution process went beyond what the 2021 Walmart post says, and Rob Montgomery's title was loosely described. Both were corrected against the sources. Claude also found that the Talk Business profile is internally inconsistent about how long Guggina was at Amazon, and logged it as verification debt.
- **Verification debt logged:** 6 items (market size range, general-knowledge definitions, earnings-call quotes from an ASR transcript, WSJ figures via a secondary source, the Stockton date, and Guggina's Amazon tenure).
- **Independent verification, first pass.** A separate AI agent that had not written the documents checked them against the sources. It traced 99 quoted spans (94 exact; 2 real misquotes), about 160 claim-citation pairs, 9 derived figures (all correct) and about 40 cross-document facts. It found 0 critical, 5 major and about 29 minor issues. The major ones were:
  - a phrase in quotation marks that was not the CFO's exact words;
  - an opening sentence overstating Guggina's role ("running the very program now under criticism");
  - the Supplement implying Stockton is a Symbotic site;
  - a misattributed Alert Innovation sale date;
  - an unsourced market-size range ($27B to $46B).
  Report: verification-report-2026-12-15.md.
- **Correction round 1.** Claude fixed the findings and found a sourced replacement for the market size: an MMH/Interact Analysis article (Sept 8, 2026) saying robotic picking was $1.7B, or 5% of the market, in 2025, which implies about $34B. This was registered as R3.
- **Second independent check.** A second fresh agent checked the corrections. 27 of the 33 findings were fixed, 3 partly fixed and 3 left as author's calls. **The correction round itself introduced 11 new defects**, including a broken summary table in the Source Registry (Claude's edit had overwritten the wrong rows). This matches the kit's warning that fixing findings creates new ones. Report: verification-report-2026-12-15-round2.md.
- **Correction round 2 and disclaimers.** Claude fixed the new defects and added the classroom AI disclaimer, "About This Case" footers and the methodology note. Adding the disclaimers pushed the Supplement over 1,500 words, so Claude shortened the disclaimer and removed glossary terms that Section 3 already defines. A third independent check of this round found 12 of 13 findings fixed, but 15 new defects (3 major), mostly overclaims in the new methodology note (for example, saying I had reviewed the drafts before I had confirmed it) and stale figures in the draft report. Claude fixed most of these; a fourth independent check reviewed that round and found 8 smaller issues (1 major: a line in the draft report saying I had reviewed the drafts), which Claude then fixed. That last small round was checked only by Claude itself. Reports: verification-report-2026-12-15-round3.md and -round4.md.

- **PDFs exported** to exports/ (Additional Sources, Main Case, Technical Supplement) with headless Microsoft Edge, because pandoc and Python were not installed.
- **Drafted for my confirmation:** VERIFICATION_PLEDGE.md (factual fields and open items filled in; checkboxes and signature left for me) and the two-page report (submission/ITEC617_Case_Study_Report_DRAFT.md). The Reflection section must be in my own words before I submit.

### Where AI helped / where I intervened

*(Drafted by Claude from this log; edit to reflect your own view.)*

- **Helped:**
  - found and read SEC filings and transcripts quickly;
  - caught contradictions between news sources (42 vs. 25 DCs, North America vs. U.S., the 2023 vs. 2025 sale date);
  - kept every quote tied to a saved source file.
- **Where I intervened:**
  - I chose the company, initiative and protagonist and supplied the first ten source links;
  - I replaced my two off-topic first sources with Symbotic-specific ones.
- **Where AI needed correcting:**
  - an independent agent caught 5 major issues in Claude's drafts, including an overstated description of the protagonist and an unsourced market-size range;
  - each correction round created new defects that only the next independent check found.

### Closing entry (Session 2)

- **Completed:**
  - the three required documents (Additional Sources about 4,850 words, Main Case about 2,900, Technical Supplement about 1,470);
  - four independent verification passes and correction rounds;
  - AI disclaimers;
  - PDF exports;
  - drafts of the verification pledge and the two-page report.
- **Next (for me):**
  - review the three documents;
  - finalize the report's Reflection in my own words and add my name;
  - tick and sign the pledge;
  - push the remaining local commits;
  - make the repository public;
  - export the report to PDF and submit on Canvas.
- **Saved for tomorrow (Dec 15, 2026, about 11:20 PM ET):** at my request, Claude committed and pushed all work to GitHub so I can pick up from the "Next (for me)" list above. The repository is still private, and nothing has been submitted.

## Session 3: 2026-12-16 (Claude Code)

- I decided to keep the Main Case opening as is; the Main Case is final, and its PDF in exports/ matches the current text.
- Claude tightened the draft two-page report to about 1,000 words, added my name, and rendered it as a two-page PDF (submission/ITEC617_Case_Study_Report_DRAFT.pdf) for me to rewrite the Reflection section in my own words.
