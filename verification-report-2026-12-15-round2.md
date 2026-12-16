Verifier: independent re-verification agent (fresh context; did not author the documents or make the corrections).

# Re-verification Report, Round 2: correction commit 25626c2 (2026-12-15)

## Frozen-tree word counts (whitespace-split)

| Document | Start | End | Changed during run? | Required range | In range? |
|---|---|---|---|---|---|
| case-study/Walmart_Additional_Sources.md | 4,171 | 4,171 | No | 3,000-5,000 | Yes |
| case-study/Walmart_Case.md | 2,747 | 2,747 | No | 1,500-3,000 | Yes (253 words of headroom) |
| case-study/Walmart_Supplement.md | 1,413 | 1,413 | No | 500-1,500 | Yes (87 words of headroom) |

Nothing changed during the run, so this report is valid for the tree at commit 25626c2. I edited no file other than this report.

**What I examined.**
- The full diff `git diff 25626c2~1 25626c2`: 6 files, 77 insertions, 34 deletions; 37 added lines in case-study/.
- All 33 numbered findings in verification-report-2026-12-15.md (Q1-Q7, F1-F17, A3-1, C1-C5, B1-B3), plus 2 unnumbered findings (missing bibliography URLs; uncited backlog-conversion sentence).
- Source files read against the fixes: P1, P3, P4, N4 (excerpt search), N5, N8, F1 (excerpt search), F2, R1, R3, Source_Registry.md, verification-debt.yaml.
- Quotation check on changed lines. I extracted every double-quoted span from the 37 added case-study lines (23 spans) and searched for each as an exact substring in the whitespace-normalized text of sources/ (registry excluded). 22 of 23 matched. The one that did not is the Reuters article title (N7), which is a title taken from the URL and not a quotation. It is labeled that way.

**Limits.** "Supported" means supported by the file in the repository. I did not read the original publications, including the MMH robotic-picking article behind R3. See "Checks not run".

---

## Part 1: Status of each earlier finding

Totals: **27 FIXED, 3 PARTLY FIXED, 3 NOT FIXED** of 33 numbered findings. Both unnumbered findings are FIXED. Several FIXED items leave a small residual issue. Those residuals are listed as new defects in Part 2.

### Quotations

| ID | Status | Evidence (new text) |
|---|---|---|
| Q1 | FIXED | Additional Sources P4 annotation: `with the CFO saying Walmart was "hitting the peak of annual spending levels"`. The span is an exact substring of P4 (Rainey). |
| Q2 | FIXED | Case Perspectives, Associates row: `Their work is being reshaped (Guggina in 2022: "reshaping work for our associates")`. The quoted span matches P1. |
| Q3 | FIXED | DQ4: `when a technology rollout is good enough to scale`. The quotation marks were removed. |
| Q4 | FIXED | The ASR note now comes right after the first P4 quotation in the opening (Case line 15): *(Quotations from that February 2026 earnings call come from an uncorrected machine transcript; corrections would appear in square brackets.)* The old note at the former line 48 was removed. |
| Q5 | FIXED | Case line 58: `*(The bracketed word was inserted by the reporter.)*`. This is consistent with the P1 processing note. |
| Q6 | FIXED | Additional Sources: `Guggina, same call:`. |
| Q7 | FIXED | Case line 64: `Talk Business also quoted Jason Goldberg, chief commerce strategy officer at Publicis: "Walmart has such a deep bench." [P3]`. The title matches P3, and the author's "leadership pipeline" framing is gone. |

### Facts, numbers and citations

| ID | Status | Evidence |
|---|---|---|
| F1 | FIXED (residual N-9) | Case line 15: `as Senior Vice President of Innovation and Automation for Walmart U.S. [P1], he had overseen automation and robotics investments across 270 Walmart supply chain facilities [P3], the broader effort of which the Symbotic program is a part.` The overstatement is removed, and the title matches P1. |
| F2 | FIXED | Supplement: `Walmart's Symbotic program is being installed in its 42 existing regional distribution centers [F2]. Separately, Walmart is opening next-generation fulfillment centers such as Stockton [N8].` |
| F3 | FIXED (residual N-10) | Supplement line 70: `...developed through Alert Innovation [N8], which Symbotic acquired as part of Walmart's Advanced Systems and Robotics business in January 2025 [F2]. Supermarket News dates the Alert Innovation sale to 2023, which conflicts with the 10-K.` N8 is no longer cited for the 2025 date, and the conflict is disclosed. |
| F4 | PARTLY FIXED | The unsourced $27B-$46B range is gone, and the market size now rests on R3, a file in the repository: $1.7B is 5% of the market, so roughly $34B, disclosed as "our arithmetic" and "an order of magnitude". The arithmetic is correct: 1.7 / 0.05 = 34.0. Not fully met: the earlier fix asked for a primary market-size report. R3 is a T2 trade-press summary, the underlying Interact Analysis report was not read, and the total is derived rather than stated. Whether this meets the ITEC market-size requirement is the author's call. |
| F5 | FIXED | Case line 9: `on top of earlier agreements, including a 2022 agreement that already covered all 42`. This matches F1 (May 23, 2022 A&R MAA) and F2. |
| F6 | FIXED | Case line 11: `About three weeks earlier, according to a Supermarket News summary published October 9,`. DQ1: `roughly three weeks after`. |
| F7 | FIXED | Case line 112: `In early October 2026, Walmart opened its fifth next-generation fulfillment center, in Stockton`. "New-build" was removed. N8 says it was published the day after the opening. |
| F8 | FIXED | Case table: `agrees, subject to conditions, to build 400 micro-fulfillment systems`. |
| F9 | FIXED | Case line 104: `roughly $2.4 billion of Symbotic's fiscal 2026 revenue came from Walmart (our arithmetic)`. Check: 0.87 x 2,804.9 = $2,440M. |
| F10 | FIXED (residual N-3) | Case line 127: `(2025 orders forecast at +7%); grocery was the strongest segment in 2024; big greenfield projects drive orders`. |
| F11 | FIXED (residual N-11) | Case line 108: `Guggina spent about a decade at Amazon, in operations roles, while it built that capability [P3].` |
| F12 | FIXED | Case line 46: `In effect, by selling ... (this is the case author's reading; neither company describes it that way).` |
| F13 | FIXED | Case line 96: `authorized a $30 billion share buyback [P4], figures students can set against the capital-spending guidance.` |
| F14 | FIXED | Additional Sources N2: `It is the original source of the "25 U.S. regional distribution centers" figure, which N3, N5 and N6 repeat; the 8-K (F1) does not use it.` |
| F15 | FIXED | Data table: `Company claim. The 3.5% is from P4 only; N5 corroborates the peak-timing comment`. This matches N5, which gives only the peak-timing comment. |
| F16 | FIXED | The sentence "A single new building can mean hundreds of millions..." was deleted. |
| F17 | FIXED | Supplement glossary: `Symbotic's version uses "high-speed mobile bots" and dense modular storage`. Exact substring of N4. "Travel on racks" was removed. |

### Arithmetic

| ID | Status | Evidence |
|---|---|---|
| A3-1 | FIXED (residual N-8) | Case lines 54 and 108 both say "about a decade". Additional Sources has no conflicting phrasing. |

### Cross-document consistency

| ID | Status | Evidence |
|---|---|---|
| C1 | FIXED | Same fix as F3. The Supplement now agrees with the Conflict row in Additional Sources (line 240). |
| C2 | FIXED | "head of supply chain innovation and automation" no longer appears in any document. All three documents use the P1 title. |
| C3 | PARTLY FIXED | Fixed in the Case (line 127), the Supplement table (line 22) and the Additional Sources data table (line 271: "+7% forecast (2025)"). **Still live:** the Additional Sources R1 bibliography annotation (line 105) says "order intake +7% in 2025" with no forecast label. The R1 row in Source_Registry.md also says "2025 orders +7%". Fix: "order intake +7% forecast for 2025". |
| C4 | NOT FIXED | The Case still says "about 25%" and the other two documents say "24.8%". The earlier report called this acceptable rounding and the fix optional. No action is needed. |
| C5 | FIXED | Same fix as F5. |

### Bias and balance

| ID | Status | Evidence |
|---|---|---|
| B1 | NOT FIXED | The critical view still rests only on N8, a secondhand summary of the WSJ. No new critical source was added. This is the author's call. |
| B2 | PARTLY FIXED | Two of the three examples are fixed: the "well within its means" sentence (F13) and the "moved the problem" sentence, now attributed (F12). The third was softened but not attributed. Line 104 now reads "a supplier this dependent has every reason to be attentive. It may also be a single point of failure". "Has every reason to be" is still the case's own judgment in its own voice. Fix: "Walmart can expect a supplier this dependent to be attentive" or turn it into a question. |
| B3 | NOT FIXED | There is still no associate or worker voice. The Case acknowledges the gap (line 116). This is the author's call. |

### Unnumbered findings from the earlier report

| Finding | Status | Evidence |
|---|---|---|
| Missing URLs for N6, N7, N1, O1 (Check 6) | FIXED | All four now have URLs, and they match Source_Registry.md. |
| Supplement line 43, uncited "Backlog is converted slowly because..." | FIXED | Now reads `A plausible reason for the slow conversion (our interpretation) is that each system takes time to install and commission.` |

---

## Part 2: New defects introduced by the correction round

Count: 1 major, 10 minor.

**N-1. MAJOR (registry integrity). sources/Source_Registry.md, Source Summary table (lines 13-18) is corrupted.**
The edit replaced the T1 row with a second T2 row and the T3 row with a second Total row. The table now has no T1 or T3 rows. It has two T2 rows with conflicting counts (11 and 10) and two Total rows with conflicting counts (18 and 17, with different parentheticals).
*Fix:* restore four rows. Counts below are computed from the registry's own per-source tier column:
| T1 — Primary | 4 | (F1, F2, N2, N4) |
| T2 — Partial | 11 | (P1, P3, P4, N1, N3, N5, N6, N8, R1, R2, R3) |
| T3 — Referenced | 3 | (P2, N7, O1) |
| **Total** | **18** | (16 on the Symbotic topic or its industry, of which 13 are substantive and readable; ...) |
The "16 / 13" figures in the new Total row are correct: 18 minus N1 and O1 is 16, and 16 minus N6, P2 and N7 is 13. Delete the old "17 / 15 / 12" row.

**N-2. MINOR (markdown). Additional Sources lines 115-116: no blank line between the new R3 entry and the heading "### 2.6 Background sources not cited in the case".**
CommonMark still renders the heading, but every other section has a blank line before its heading, and some renderers or PDF exporters handle this differently.
*Fix:* insert a blank line after the R3 annotation.

**N-3. MINOR (claim exceeds source). Case line 127: "grocery was the strongest segment in 2024".**
R1 compares only two sectors: grocery grew about 20% and parcel fell about 15%. It does not rank grocery against all segments. The earlier report's suggested fix introduced this wording. The same claim already appeared in Supplement line 26 before this round, so the documents are consistent, but both overstate R1.
*Fix:* "grocery automation grew about 20% in 2024 while parcel fell" in both places.

**N-4. MINOR (arithmetic assumption not stated). Case line 104: "Walmart's share of the backlog (about $10.5 billion) plus the $11.5 billion tied to GreenBox ... accounts for about $22 billion of the $22.3 billion total (our arithmetic)".**
The arithmetic is correct: 0.47 x 22.3 = 10.48, and 10.48 + 11.5 = 21.98. But it assumes the Walmart and Exol portions do not overlap, and F2 does not say so. The description "Symbotic's joint venture with SoftBank affiliates" comes from the source file's own bracketed note, not from 10-K text.
*Fix:* add "(assuming the two do not overlap)".

**N-5. MINOR (unsupported claim and repetition). Supplement line 13: "The market is large but hard to size, because research firms define it differently."**
The only basis for "firms define it differently" was the web-search range that this round removed. No file in sources/ now supports it. Separately, line 15 introduces "Interact Analysis, a market research firm," after the firm is already named twice on line 13.
*Fix:* drop the "because..." clause or mark it "(general)". Move "a market research firm" to the first mention on line 13.

**N-6. MINOR (R3 source file). sources/reports/2026-09-08_MMH_Interact-Analysis-robotic-picking-market.md, "Usefulness" bullet: "Each-picking (Symbotic's BreakPack) is the hard, fast-growing part of the market."**
Nothing in the recorded data or excerpts supports this. The file gives only palletizing's share: 83% falling to about 58%. It does not mention each-picking growth or BreakPack. No case document uses the claim.
*Fix:* delete the bullet or label it as the note-taker's inference.

**N-7. MINOR (classification inconsistency). R3 independence label.**
The source file and the Additional Sources annotation say "INDEPENDENT". The registry row says "INDEPENDENT publication; analyst firm is INTERESTED".
*Fix:* use the registry wording in all three places. The R1 file already uses that framing.

**N-8. MINOR (stale tracking). verification-debt.yaml, Amazon tenure item: source_needed says "Case says 'nearly a decade'".**
The Case now says "about a decade". Also, the R1 source notes still say "the case should avoid a single market-size number unless a primary report is added", which no longer describes what the case does.
*Fix:* update both notes.

**N-9. MINOR (F1 residual). Case line 15: "Before that, as Senior Vice President of Innovation and Automation for Walmart U.S. [P1], he had overseen ... 270 ... facilities [P3]".**
- His role immediately before CEO was chief e-commerce officer (2025, per P3; stated at Case line 64), so "Before that" skips a step.
- P3 does not tie the 270-facility responsibility to the SVP title. It gives it as his supply chain role generally. Linking the P1 title to the P3 responsibility is an inference.

*Fix:* "Earlier, in supply chain roles that included Senior Vice President of Innovation and Automation for Walmart U.S. [P1], he had overseen...".

**N-10. MINOR (F3 residual). Supplement line 70: "...Alert Innovation [N8], which Symbotic acquired as part of Walmart's Advanced Systems and Robotics business in January 2025 [F2]."**
F2 does not name Alert Innovation. That the Alert Innovation system was part of the ASR business is an inference connecting N8 and F2, but the sentence cites F2 as if F2 stated it.
*Fix:* add "(F2 does not name Alert Innovation; the link is inferred)", or write "which appears to have been part of...".

**N-11. MINOR (citation). Case line 108: "Guggina spent about a decade at Amazon, in operations roles, while it built that capability [P3]."**
P3 supports the tenure and the roles (inbound freight quality control, returns, customer service). The timing of Amazon's robotics build ("since 2012") comes from R2.
*Fix:* cite [P3, R2].

### R3 claim check (Task 3)

Claims citing R3 examined: 6 in total (3 in the Supplement; 2 in the Additional Sources bibliography; 1 in the Additional Sources data table), plus the registry row.

| Claim | Supported by the R3 file? |
|---|---|
| Robotic picking $1.7B in 2025 | Yes (excerpt 1) |
| 5% of total warehouse automation market in 2025 | Yes (excerpt 2) |
| $4.6B by 2030 | Yes (excerpt 1) |
| 10% of the market by 2030 | Yes (excerpt 2) |
| Total of roughly $34B (derived) | Arithmetic correct (1.7 / 0.05 = 34.0). Rounding is disclosed. If the 5% was rounded from anywhere between 4.5% and 5.5%, the total is $31B-$38B. This is consistent with the $27B-$46B (2026) web range noted in the R1 file. |
| Report name "Robotic Picking 2026" | Yes (stated in the file header) |

**Registry row R3:** the URL, date (2026-09-08), publisher and local file path match the file, and the file exists. Key Data matches the file. The independence wording differs from the file (N-7). The Source Summary table was not updated correctly (N-1).

### Other changed lines checked with no new defect
- N2, P4, N6, N7, N1 and O1 bibliography edits.
- The capex data-table row, the order-intake row and the new market-size row.
- Case lines 9, 11, 15 (ASR note), 43, 46, 48, 58, 64, 96, 112 and 129; DQ1 and DQ4.
- Supplement lines 30, 43 and 64.
- The verification-debt market-size item (status "removed", with a resolution note).

All markdown tables in the changed regions of the three case documents keep their column counts. Only the registry summary table (N-1) is broken.

---

## Checks not run

- **R3 against the original MMH article and the Interact Analysis report:** NOT RUN. No web access was used, and the repository holds only notes and two excerpts.
- **All other quotations against the original publications:** NOT RUN, for the same reason as in round 1. Quotation checks are against the source files only.
- **URL liveness for the four newly added URLs (N6, N7, N1, O1) and R3:** NOT RUN. Not requested, and no web access was used. I checked only that they match the registry.
- **Full re-verification of unchanged text:** NOT RUN. This pass covered the diff and the earlier findings, not a fresh read of every unchanged line.

---

## Suggested priority

1. Repair the registry summary table (N-1).
2. Label the +7% as a forecast in the R1 annotation (C3), and fix N-3 and N-5 in the Supplement. Watch the Supplement word count: 87 words of headroom.
3. Fix the citation and wording residuals: N-4, N-9, N-10, N-11 and B2.
4. Clean up the tracking and source notes: N-2, N-6, N-7, N-8.
5. Make the judgment calls: F4 (whether R3 meets the market-size requirement), B1 and B3.

After the next round, re-verify the changes again with an agent that did not make them.
