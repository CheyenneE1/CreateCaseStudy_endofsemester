Verifier: independent verification agent (fresh context; did not author the documents). The authoring session was a different Claude session.

# Verification Report: Walmart / Symbotic case package (2026-12-15)

## Frozen-tree word counts (whitespace-split)

| Document | Start | End | Changed? |
|---|---|---|---|
| case-study/Walmart_Additional_Sources.md | 4,033 | 4,033 | No |
| case-study/Walmart_Case.md | 2,640 | 2,640 | No |
| case-study/Walmart_Supplement.md | 1,401 | 1,401 | No |

The counts did not change during the run, so the report is valid for this version of the tree. File hashes at the end (SHA-256, first 12 characters): Additional Sources 7C74C8D20284, Case F96087545F08, Supplement 4422116817DB.

**What I read:** all three documents in full; every file under sources/ that the registry maps to a cited code (F1, F2, N2, N3, N4, N5, N6, N8, P1, P2-pending, P3, P4, R1, R2); Source_Registry.md; verification-debt.yaml; AGENTS.md. **Limit:** many source files are notes plus short verbatim excerpts. "Supported" below means *supported by the file in the repository*, not by the original article. Underlying originals (WSJ, full 10-K, official Walmart transcript) were not read. No web access was used.

**Summary:** 0 critical, 5 distinct major findings (Q1, F1, F2, F3, F4; C1 restates F3 as a consistency issue), and about 29 minor findings.

---

## Check 1: Quotations

**Method.** I extracted every span in double quotation marks (straight or curly) from all three documents with a script and searched for each one as an exact substring in the combined, whitespace-normalized text of sources/. I then read each blockquote (8 in the Main Case, 25 in Additional Sources) by hand against its cited file to check speaker, context, splicing and ASR disclosure.

| Document | Quoted spans examined | Exact match in a source file | Not exact / not found |
|---|---|---|---|
| Additional Sources | 58 | 56 | 2 (1 is the case title, not a quotation) |
| Main Case | 33 | 31 | 2 (1 is scare quotes in a discussion question) |
| Supplement | 8 | 7 | 1 (the label "(general)", not a quotation) |
| **Total** | **99** | **94** | **5, of which 2 are real defects** |

A limitation: single-word and short-fragment matches ("multiplied", "on track", "next-generation") pass a substring test trivially. I read each of those in context. All were used in the same sense and attributed to the right speaker.

### Findings

**Q1. MAJOR. Additional Sources line 69 (P4 bibliography annotation): "at the peak".**
The quoted phrase does not appear in P4. Closest source text (Rainey, ASR): "We're hitting the peak of annual spending levels on supply chain automation and store remodels." The document says elsewhere (line 22) that quotations are "reproduced exactly as they appear in the source files", so this breaks its own claim.
*Fix:* remove the quotation marks ("with automation spending at its peak"), or quote the exact words "hitting the peak of annual spending levels".

**Q2. MINOR. Main Case line 129 (Perspectives table, Associates row): "reshaped".**
P1 says "reshaping". The word in quotation marks is not the speaker's word.
*Fix:* write: Their work is being reshaped (Guggina: "reshaping work for our associates"). Or drop the quotation marks.

**Q3. MINOR. Main Case line 146 (Discussion Question 4): "good enough".**
These are scare quotes with no speaker. Next to a real quotation in the same sentence, they read as a quotation.
*Fix:* remove the quotation marks or italicize the phrase.

**Q4. MINOR. ASR disclosure is placed after the first ASR quotation (Main Case).**
The first P4 (machine-transcript) quotation is at line 15 ("investing with confidence in automation"). The disclosure note does not appear until line 48. AGENTS.md asks for the convention to be stated near the first ASR quotation. Additional Sources handles this correctly: the bibliography (line 68) and the Theme C header (line 158) both disclose it.
*Fix:* move the italic note to line 15, or add a short footnote there.

**Q5. MINOR. Main Case line 48: the bracket convention note could mislead.**
The note says "bracketed text marks corrections". The only bracket in the case's quotations, "[employees]" at line 58, is a reporter's insertion in P1, not an ASR correction. Additional Sources line 134 explains this. The Main Case does not.
*Fix:* add "(the bracketed word was inserted by the reporter)" after the line 58 quotation.

**Q6. MINOR. Additional Sources line 172: "Guggina, same answer:".**
P4 lists the Guggina excerpts separately. Nothing in the file says the "investing with confidence" sentence and the "120 stores" sentence came from the same answer.
*Fix:* change it to "Guggina, same call:".

**Q7. MINOR. Main Case line 64: "Jason Goldberg of Publicis told Talk Business, 'Walmart has such a deep bench.'"**
P3 records the quotation but does not say whether Goldberg said it to Talk Business or elsewhere. The framing "Commenting on Walmart's leadership pipeline" also comes from the author, not from the file.
*Fix:* write "Jason Goldberg of Publicis was quoted by Talk Business as saying...".

**Speaker attribution.** Checked for all 33 blockquotes and attributed fragments. All match the speaker labels in the source files. One caution, already disclosed: P4's speaker labels come from an ASR transcript that "mislabels some speakers." The Guggina, Rainey and Furner attributions rest on the author's reading of the surrounding text (verification-debt item 3).

**Splicing.** No spliced quotations found. The F1 governance quotation (Additional Sources line 151) uses leading and trailing ellipses inside one continuous passage, which is acceptable. The Furner fragment "on track, We're gaining market share" is reproduced as it appears in the P4 file. Whether the original audio is one sentence cannot be checked (NOT RUN: no audio or official transcript available).

**ASR disclosure in Additional Sources.** Present and correct (lines 18, 68, 158, 169, plus status "(ASR)" in the data table).

---

## Check 2: Facts, numbers and citations

**Method.** I read every bracketed citation in the Main Case (about 60 citations) and the Supplement (about 35), and every source column in the Additional Sources data tables (46 rows) and timeline (21 rows), against the cited file. About 160 claim-citation pairs were examined in total. Most are supported. Exceptions follow.

### Unsupported, mis-cited or overstated

**F1. MAJOR. Main Case line 15: "Before that, he had spent years running the very program now under criticism."**
P3 supports that Guggina "managed flow automation and robotics technology investments across 270 supply chain facilities." No source says he ran the Symbotic program, or the program the WSJ criticized. The case's own Additional Sources says (line 19): "There is no source in which Guggina discusses the Symbotic program by name... his view of this specific partnership is inferred from his role." The opening paragraph states this inference as fact, and it frames the protagonist's stake. The title "head of supply chain innovation and automation" is also looser than P1's "senior vice president of innovation and automation, Walmart U.S."
*Fix:* "Before that, he had overseen automation and robotics investments across 270 Walmart supply chain facilities [P3], the broader effort of which the Symbotic program is a part." Use the P1 title.

**F2. MAJOR. Supplement line 30: "Walmart's Symbotic program is mostly brownfield, across 42 existing regional distribution centers [F2], with a smaller set of new-build fulfillment centers such as Stockton [N8]."**
The sentence implies that Stockton is part of the Symbotic program. N8 does not say which vendor's systems Stockton uses. "New-build" is also not stated in N8. "Mostly brownfield" is a reasonable inference, but F2 does not state it.
*Fix:* "Walmart's Symbotic program is being installed in its 42 existing regional distribution centers [F2]. Separately, Walmart is opening next-generation fulfillment centers such as Stockton [N8]."

**F3. MAJOR. Supplement line 70: "...the store-based system Walmart developed through Alert Innovation and sold to Symbotic in January 2025 [F2, N8]."**
F2 dates the sale of Walmart's "Advanced Systems and Robotics" business to January 2025 but does not mention Alert Innovation. N8 mentions Alert Innovation but dates the sale to 2023. The sentence merges the two and cites N8 for a date that N8 contradicts. Additional Sources line 234 correctly flags this as a **Conflict**, so the two documents disagree.
*Fix:* "...the store-based system Walmart developed (originally through Alert Innovation, per N8), which Symbotic acquired as part of Walmart's Advanced Systems and Robotics business in January 2025 [F2]. N8 dates the Alert Innovation sale to 2023, which conflicts with the 10-K."

**F4. MAJOR. Supplement line 13: global market size "$27 billion to $46 billion" has no source.**
The figure is disclosed in the text and logged in verification-debt.yaml (status: flagged), which is honest. But the only market-size figure in the Supplement (an ITEC requirement) rests on web-search snippets that are not in the repository.
*Fix:* add a primary market-size report to sources/ and cite it, or drop the dollar range and state that no sourced market-size figure is available. The author should decide whether the requirement is met as written.

**F5. MINOR. Main Case line 9: "two earlier agreements that already covered all 42 of Walmart's regional distribution centers."**
Per F1, the two earlier agreements are the May 23, 2022 A&R MAA (all 42 RDCs) and the January 27, 2025 MAA. Per F2, the 2025 MAA covers 400 store micro-fulfillment systems, not RDCs.
*Fix:* "on top of earlier agreements, including a 2022 agreement that already covered all 42..."

**F6. MINOR. Main Case line 11 and Discussion Question 1: "Three weeks earlier, the Wall Street Journal had reported..."**
The WSJ publication date is not in the corpus. Only the Supermarket News summary (Oct 9) is dated, and Additional Sources line 294 says "exact WSJ date not confirmed." The interval is at least 20 days and could be longer.
*Fix:* "About three weeks earlier, according to a Supermarket News summary published October 9..."

**F7. MINOR. Main Case line 112: "The same month as the Journal's report, Walmart opened its fifth new-build 'next-generation' fulfillment center in Stockton."**
The WSJ date is unknown (see F6), and N8 does not call Stockton "new-build". The timeline itself infers the opening date (October 8).
*Fix:* "In early October 2026, Walmart opened its fifth next-generation fulfillment center..."

**F8. MINOR. Main Case line 43 (table): "Symbotic ... agrees to build 400 micro-fulfillment systems" [F2].**
F2 says "if we satisfy certa[in conditions]". The condition is dropped here, although Additional Sources line 235 keeps it.
*Fix:* add "subject to conditions".

**F9. MINOR. Main Case line 104: "Walmart paid Symbotic roughly $2.4 billion in fiscal 2026."**
The figure is derived from revenue recognized (87% of $2.80B), not from payments made, and the period is Symbotic's fiscal year.
*Fix:* "On those figures, roughly $2.4 billion of Symbotic's fiscal 2026 revenue came from Walmart (our arithmetic)."

**F10. MINOR. Main Case line 127 (Perspectives table): "orders +7% in 2025, led by grocery and greenfield projects".**
R1 gives +7% as a forecast (published January 2026). The grocery figure (~+20%) is 2024 revenue, not 2025 orders. The row conflates the two.
*Fix:* "Automation demand is growing again (2025 orders forecast +7%); grocery was the strongest segment in 2024; greenfield projects drive orders."

**F11. MINOR. Main Case line 108: "Guggina spent nearly a decade at Amazon and saw that approach from the inside."**
P3 lists his Amazon roles as inbound freight quality control, returns and remote customer service. No source connects him to Amazon robotics.
*Fix:* "Guggina spent nearly a decade at Amazon, in operations roles, while it built that capability."

**F12. MINOR. Main Case line 46: "By selling that robotics business to Symbotic, Walmart moved the store-automation problem onto its supplier, and became an even larger customer in the process."**
This is the author's interpretation with no source. It is plausible and teachable, but it is not attributed.
*Fix:* mark it as interpretation ("In effect, ...") or attribute it.

**F13. MINOR. Main Case line 96: "so the spending was well within its means".**
An evaluative conclusion drawn by the author (see also Check 5).
*Fix:* delete it, or rephrase as "a scale of cash flow that students can compare with the capex guidance."

**F14. MINOR. Additional Sources line 47: N2 "is the only source that ties the deal to '25 U.S. regional distribution centers'."**
N5 (25 U.S. RDCs), N3 (25, "North America") and N6 repeat the figure. They are derivative, but the sentence as written is false.
*Fix:* "N2 is the original source of the '25 U.S. regional distribution centers' figure (repeated by N3, N5, N6); the 8-K does not use it."

**F15. MINOR. Additional Sources line 248: capex row "corroborated by N5".**
N5 corroborates Furner's comment that spending would peak within about two years. It does not corroborate the 3.5%-of-sales figure.
*Fix:* "3.5% from P4 only; N5 corroborates the peak-timing comment."

**F16. MINOR. Supplement line 30: "A single new building can mean hundreds of millions of dollars of equipment."**
Uncited, not in any source, and not general knowledge at that level of specificity.
*Fix:* source it or remove it.

**F17. MINOR. Supplement line 64: Symbotic robots "travel on racks".**
N4 says "high-speed mobile bots" and "dense modular storage" and says nothing about racks. The detail is probably accurate but is unsourced.
*Fix:* mark it "(general)" or cut it to the N4 wording.

### Uncited claims that are not general knowledge (beyond F12, F13, F16, F17)
- Main Case line 64, "In 2025 he became ... chief e-commerce officer": P3 is cited at the end of the paragraph and supports it.
- Supplement line 43, "Backlog is converted slowly because each system takes time to install and commission": reasonable inference, uncited. MINOR; mark it as interpretation.

### Confirmed with no issue (selected)
All of the following match their cited sources: the $6B Initial Commitment and its non-reducibility; the $125M DPA; the $6.92B backlog addition; ambient scope and "select international markets in the Americas"; the >5% recommendation right and the >50% observer right; the "specified company" clause; 87% / 47% / $22.3B; 16% of backlog in FY2027; $11.5B Exol; FY26 and FY25 revenue and operating income; 84 vs. 50 systems; 2015 / 2017 / April 2021 / 2022 / January 2025 dates; Brooksville from 2017; P3 biography (age 40, Purdue, GM, Anheuser-Busch, Amazon 2007, early 2018, 270 facilities, 69%, Jan 16 / Feb 1); P4 figures (3.5%, 60%, 50%, $42B, $30B, 1.5M associates, >120 stores); N8 figures ($800K vs. $250K, 140,000, ~$1B since 2016, 20 stores, Stockton 900,000 sq ft, 1,000+ jobs, 5 vs. 12 steps, Carnesville); R1 rates; R2 claims (1M robots, 300+ facilities, 2012, 10%, 700,000, Shreveport 30%).

---

## Check 3: Arithmetic

Derived figures recomputed: 9.

| Figure | Document(s) | Recomputed | Verdict |
|---|---|---|---|
| Symbotic revenue growth FY25 to FY26 | Case "about 25%"; Supplement and Additional Sources "24.8%" | 2,804,909 / 2,246,922 = 1.2483, so +24.8% | Correct (the Case rounds) |
| Walmart dollar share of Symbotic revenue | Case "$2.4B"; Additional Sources "roughly $2.4 billion" | 0.87 × $2,804.9M = $2,440M | Correct (see F9 on "paid") |
| Electricity multiple | Not stated in any document | $800K / $250K = 3.2x; +$550K/month ≈ +$6.6M/year at one facility | No error; a possible teaching data point |
| $6B commitment vs. Symbotic revenue | Case line 78 sets them side by side | $6.0B / $2.805B = 2.14x FY26 revenue; $6.92B / $22.3B = 31% of current backlog | No error; nothing derived is stated |
| Backlog composition | Supplement line 43; Additional Sources line 256 | 47% × $22.3B = $10.5B Walmart; + $11.5B Exol = $22.0B, leaving about $0.3B for all other customers (assuming no overlap) | No error. Worth noting: the backlog is about 98% Walmart plus GreenBox, a stronger concentration point than the documents make. The author's call |
| "Nine months earlier" (promotion to Oct 29, 2026) | Case line 15 | Jan 16 to Oct 29 = 9.4 months; Feb 1 to Oct 29 = 8.9 months | Correct |
| "Three weeks earlier" | Case line 11, DQ1 | Oct 9 to Oct 29 = 20 days | Correct only as a lower bound on the WSJ date (see F6) |
| "A few weeks into the job" at the Feb 19 call | Case line 66 | Feb 1 to Feb 19 = 18 days | Correct |
| "More than a decade" / "since 2015" | Case line 35; Additional Sources line 229 | 2015 to Oct 2026 = 11 years | Consistent |

**A3-1. MINOR (inherited from the source). Amazon tenure.**
2007 to early 2018 is about 10.5 to 11 years, but P3 says "just under a decade". The Case uses "roughly a decade" (line 54) and "nearly a decade" (line 108). Already logged in verification-debt (flagged).
*Fix:* use "about a decade" in both places, pending the official bio.

---

## Check 4: Cross-document consistency

Facts compared across documents: about 40 (dates, dollar figures, percentages, titles, names, counts).

**C1. MAJOR. Alert Innovation / ASR sale date.** The Supplement (line 70) states January 2025 for Alert Innovation, citing N8. Additional Sources (line 234) records a conflict (N8: 2023). This is the same defect as F3; fix it as described there.

**C2. MINOR. Guggina's 2022 title.** The Case (line 15) says "head of supply chain innovation and automation". Additional Sources (lines 59, 131, 284) says "Senior Vice President of Innovation and Automation, Walmart U.S." Use the P1 title everywhere.

**C3. MINOR. 2025 order intake.** The Case Perspectives table states "+7% in 2025" as a fact. The Supplement table says "(forecast)". Additional Sources says "+7% (2025)" with status Reported. Label it a forecast everywhere.

**C4. MINOR. Revenue growth.** The Case says "about 25%" and the other two documents say "24.8%". Acceptable rounding. Optionally align to "about 25% (24.8%)".

**C5. MINOR. Earlier agreements.** The Case line 9 implies both earlier agreements covered all 42 RDCs. Additional Sources (lines 220, 286) correctly separates the 2022 RDC agreement from the January 2025 micro-fulfillment agreement. See F5.

**Consistent across documents:** Oct 29, 2026 agreement date; $6B / $125M / $6.92B; 87% / 47% / $22.3B; $2.80B revenue; $100.2M operating income; 84 / 50 systems; the 25-vs-42 explanation; Jan 16 / Feb 1, 2026; age 40; 69%; 270 facilities; $800K / $250K; 140,000; 1.5M; Stockton details; names and titles of Metzger, Montgomery, Cohen, Rainey, Furner, Scriven and Goldberg; GreenBox/Exol naming (compatible).

---

## Check 5: Bias and balance

Sources were tallied by independence (from the registry) for the codes cited in the Case:
- **Company:** F1, F2, N2, N4, P4 (Walmart or Symbotic), plus R2 (Amazon).
- **Independent:** P1, P3, N5, N8, R1. N3 and N6 are derivative of N2.

**Assessment.** Both sides are represented. The critical view (N8/WSJ) appears in the opening, in Tension 4 and in the Perspectives table, alongside Walmart's response. The Symbotic-dependence angle is drawn from Symbotic's own risk factors, which is good. The ending is open, and the discussion questions do not presuppose an answer.

**B1. MINOR. The critical view rests on one secondhand source.** N8 summarizes a WSJ article that was not read. The Case discloses this ("as summarized by Supermarket News"). The author should decide whether one secondhand critical source is enough for an MBA discussion. Candidate additions: the WSJ article itself, Symbotic analyst or short-seller commentary, or labor/union commentary.

**B2. MINOR. Some sentences lean toward a conclusion.** Three examples:
- "so the spending was well within its means" (line 96)
- "For Walmart, a supplier this dependent is attentive" (line 104)
- "moved the store-automation problem onto its supplier" (line 46)

None decides the case, but each is the author's judgment presented in the case's voice.
*Fix:* attribute each, or rephrase it as a question.

**B3. MINOR. No associate or worker voice.** The workforce tension relies on executive framing (P1) and WSJ figures. The Case acknowledges the gap (line 116).

**Verdict:** the case does not advocate overall. B1 to B3 are judgment calls for the author.

---

## Check 6: ITEC requirements

| Requirement | Status | Notes |
|---|---|---|
| **Main Case:** named protagonist with background | Met | Guggina; lines 52-68 |
| Opening at a moment of tension | Met | Oct 29 commitment against the WSJ report |
| Concrete numbers | Met | |
| Tensions | Met | Five numbered tensions |
| Multiple perspectives | Met | Perspectives table, six stakeholder groups |
| Open ending | Met | |
| 4-6 discussion questions | Met | 6 |
| Word range 1,500-3,000 | Met | 2,640 |
| **Supplement:** industry economics | Met | |
| Market size | Partially met | Unsourced range only (F4) |
| Trends | Met | R1 table |
| Competitive landscape | Met | Four-model table |
| Technology concepts | Met | Nine concepts |
| Glossary | Met | 18 terms |
| Word range 500-1,500 | Met | 1,401 (99 words of headroom; fixes that add text could push it over) |
| **Additional Sources:** bibliography with URLs, dates, descriptions | Mostly met | **MINOR:** N6 and N7 have no URLs, although the registry has both. N1 and O1 (background, uncited) also lack URLs. Add them from Source_Registry.md |
| Quotes by theme with attribution | Met | Six themes |
| Data table with source refs | Met | 46 rows with a status key |
| Timeline | Met | 21 entries |
| Word range 3,000-5,000 | Met | 4,033 |

---

## Checks not run

- **Quotation fidelity against original publications:** NOT RUN. Only the repository's source files were checked. T2 files (P1, P3, P4, N3, N5, N8, R1, R2) contain excerpts recorded by the authoring session, so a quotation that matches the file is only as good as that file's excerpt.
- **P4 against the official Walmart transcript or audio:** NOT RUN. Unavailable (403 per the source file).
- **URL liveness:** NOT RUN. Not requested, and no web access was used.

---

## Suggested priority

1. Fix the five major findings: Q1 ("at the peak"), F1 (protagonist overstatement), F2 (Stockton and Symbotic), F3/C1 (Alert Innovation date), F4 (market size).
2. Then the minor quotation issues (Q2-Q7).
3. Re-verify after the correction round, ideally with a verifier that did not make the fixes. Check the Supplement word count again after edits.
